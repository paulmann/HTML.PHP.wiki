# Architecture

How HTML.PHP is put together, why it's shaped this way, and what keeps it honest.

> [!NOTE]
> Canonical spec: [`docs/ARCHITECTURE.md`](https://github.com/paulmann/HTML.PHP/blob/main/docs/ARCHITECTURE.md).

## Layers

```mermaid
flowchart TB
    subgraph L4["Layer 4 · Facades"]
        Engine
        WP["WordPress\\* (optional)"]
    end
    subgraph L3["Layer 3 · Domain"]
        TPL["Template\\ Renderer·TreeRenderer·TagParser·Substitution·Filters·Expression·Locator·Linter"]
        SSI["Ssi\\ Processor·Scanner·Context·Expression·Exec·Registry"]
        I18N["I18n\\ Translator·Catalog·PluralForms·Locale·Formats·Extractor·Auditor"]
    end
    subgraph L2["Layer 2 · Infra"]
        IO["Io\\ Files·AtomicWriter·PathGuard"]
        HTML["Html\\ Escaper·Cleaner"]
        CACHE["Cache\\ File·Apcu·Array·Null·Psr16"]
        LOG["Log\\ File·ErrorLog·Syslog·Array·Null·Psr3"]
        EVT["Event\\ Dispatcher"]
    end
    subgraph L1["Layer 1 · Contracts"]
        CFG["Config tree + enums · Container · Scope · RequestContext · Diagnostics · interfaces · exceptions"]
    end
    subgraph L0["Layer 0 · Support"]
        SUP["Str · Pcre · Clock"]
    end
    L4 --> L3 --> L2 --> L1 --> L0
```

**Rule:** dependencies point down only; layers 0–3 never read superglobals or
statics. Host state enters once, at layer 4, through constructors. A
token-level test (`13_security.test.php`) scans every source file for
`eval`/`$GLOBALS`/`$_*` on each CI run — the rule is *enforced*, not
aspirational.

## Render pipeline

```mermaid
sequenceDiagram
    participant H as Host
    participant E as Engine
    participant R as Renderer
    participant P as TagParser
    participant TR as TreeRenderer
    participant S as Ssi\Processor
    participant C as CacheInterface

    H->>E: render(name, vars, options)
    E->>R: renderFile(located path)
    R->>C: get(key = version+locale+policies+vars hash)
    alt cache hit
        C-->>R: cached output
    else miss
        R->>P: parse(source) — memoized per sha1
        P-->>R: Node tree
        opt @Extends present
            R->>TR: collect child sections → render parent chain (≤ 8)
        end
        R->>TR: walk tree (loops·ifs·partials·set·trans)
        TR-->>R: assembled document
        R->>S: SSI pass (DocumentInfo anchored)
        S-->>R: directives resolved
        opt SSI reintroduced template syntax
            R->>TR: one guarded re-render
        end
        R->>C: set(key, output, ttl)
    end
    R-->>E: output + RenderStats ('htmlphp.rendered')
    E-->>H: string
```

## Design decisions (and the alternatives rejected)

<details>
<summary><b>Why a node tree instead of v3's regex recursion?</b></summary>

v3 matched balanced blocks with nesting-aware regex recursion — clever, but
unbalanced input degraded to "diagnose and skip", the linter had to
re-implement scanning, and every render re-derived structure. v4 parses once
into `Node` trees: unbalanced tags are *impossible to represent* (they throw
at parse), the linter reuses the exact same parser, and repeated renders reuse
the memoized tree. Cost: one more class. Worth it.
</details>

<details>
<summary><b>Why does substitution stay regex-based?</b></summary>

`%{…}`/`@{…}` replacement is the hot path; the v3 patterns are
ReDoS-hardened (bounded quantifiers, `Pcre` wrappers converting backtrack
limits into exceptions) and battle-tested by hundreds of assertions. Parsing
variables into the AST would duplicate that logic for no measurable win —
the parse memo already covers structure.
</details>

<details>
<summary><b>Why SSI runs last, once?</b></summary>

Apache semantics: the server sees the *final* document. Running SSI after the
template language means directives emitted by loops/partials work, budgets
apply to the assembled output, and behaviour matches what `.shtml` authors
expect. v3's `passes` loop (SSI → blocks → SSI → blocks) is replaced by one
guarded re-substitution pass that only fires when SSI output actually
reintroduced template syntax — deterministic instead of iterative.
</details>

<details>
<summary><b>Why two expression evaluators?</b></summary>

SSI `#if` must keep **mod_include string semantics** (`'2' > '10'` is *true* —
byte order; everything is a string). Template `@If` must feel like **PHP**
(`2 > 10` is false; arrays, booleans, nulls are first-class). One evaluator
satisfying both would break one of the two contracts, so there are two small,
purpose-built interpreters — both `eval`-free, both length/depth-capped.

The *template* evaluator, in turn, has exactly one implementation with
several entry points: `@If`, `@Set`, loop ranges, `@Trans count` and (since
v5) inline `%{= …}` substitutions all call `Template\Expression::evaluate()`.
Inline math is therefore not a second language and not a second trust
boundary — see [Expressions & Math → Security model](Expressions-And-Math#security-model).
Accessor primitives live in `Scope` (`step()` for author-written dotted
paths, `index()` for one dynamic key), so the "no objects via dynamic key"
rule exists in exactly one place.
</details>

<details>
<summary><b>Why no compile-to-PHP cache?</b></summary>

An executable cache directory is an attack surface on exactly the shared
hosting this library targets, and the output cache + parse memo already cover
the common wins. A closure-emitting backend is on the [ROADMAP](ROADMAP#performance-measured-not-vibes)
as opt-in, benchmark-gated, and hard-documented "never for untrusted
templates" — only if the serialized-AST tier proves insufficient.
</details>

## State & concurrency

Per-engine instance state only:

| Structure | Flush |
|---|---|
| Parse memo (LRU 512 per engine) | `Engine::clearCache()` |
| Locator memo | `Engine::clearCache()` |
| Expression AST memo (static, immutable trees) | `Template\Expression::reset()` |
| Translator catalogues | `Translator::reset()` |
| Diagnostics (capped 100) | `Diagnostics::clear()` |

Safe under FrankenPHP/Swoole workers and multi-tenant processes: two engines
share **nothing** mutable (test-enforced), time is injected (`ClockInterface`),
request data is injected (`RequestContext`).

## Editions & build

```mermaid
flowchart LR
    SRC["src/ (PHP 8.3 floor)\n119 files, PSR-4"] --> B[tools/build.php]
    OV["src-8.5/ overlays\nVersion · Diagnostics · RenderStats · Renderer"] --> B
    B --> P83["php83/html.php\n(namespace-blocked bundle + version guard)"]
    B --> P85["php85/html.php\n(overlays swapped in)"]
    P83 --> M{{"test matrix:\n8.3·8.4·8.5 × src·php83·php85\n× intl on/off = 14 CI jobs"}}
    P85 --> M
    SRC --> M
    B -. --check .-> D[CI drift gate]
```

The 8.5 overlays use pipe operator `|>` (render pipeline), `array_find()`,
asymmetric visibility, a property hook (`RenderStats::$summary`) and
`#[\NoDiscard]` — at genuine seams, whole-file, matrix-tested. The 8.5 bundle
intentionally fails to parse below 8.5; the 8.3 bundle carries a runtime
version guard.

## Testing architecture

- Dependency-free runner (`tests/TestRunner.php`): groups, filters, per-test
  `$GLOBALS`/superglobal snapshot-restore, assertion origins.
- 16 case files · **391 tests / 1331 assertions** · deterministic UTC +
  frozen clocks + in-test-built binary MO fixtures + 60-function WP stub set.
- The suite is also the **architecture guard**: no-eval/no-globals token
  scan, strict-types check, engine-independence assertions, security
  containment cases. → [Testing & CI](Testing-and-CI)

## Extension points

Filters · SSI directives · cache/log/translator/clock implementations ·
escaper subclass · event tags (↔ WP hooks) · container overrides ·
config `with*`/`merge`. One sentence rule: **if you need to fork the library,
we missed an extension point — file an issue.**
