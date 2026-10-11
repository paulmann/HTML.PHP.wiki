# 🗺️ ROADMAP

> [!NOTE]
> Living document — last reviewed **2026-10-11** against v4.0.0.
> Priorities follow the project's constitution: *zero dependencies, templates
> are data, explicit state, two editions, boring operations.* Anything that
> breaks one of those needs an RFC, not a PR.

**How to read this:** `Now` = committed for the next minor releases ·
`Next` = funded by interest, sequenced · `Later` = 5.x-shaped ideas ·
`Considered & declined` = already decided, with reasons (so we don't relitigate).
Effort: 🟢 ≤ 1 week · 🟡 1–4 weeks · 🔴 > 1 month. Each item links its
tracking label.

---

## Vision

By 2028 HTML.PHP should be the **default rescue-and-modernize path** for
legacy PHP template estates: the thing you drop onto shared hosting *or* wire
into a FrankenPHP worker, that lints in CI, translates with tooling instead of
folklore, and keeps WordPress sites maintainable — without ever growing a
dependency, a daemon, or a global.

```mermaid
timeline
    title Release train
    4.0 (done) : Clean-break rewrite : Config+DI, parser, linter, i18n tooling, WP layer
    4.1 (Q4 2026) : PHP 8.6 ready : CI matrix +8.6, edition policy, editor DX
    4.2 (Q1 2027) : Performance & adapters : AST cache tier, Redis/Memcached, streaming render
    4.3 (Q2 2027) : i18n depth : ICU-subset, XLIFF, in-context mode
    4.x : WordPress depth : Gutenberg block, FSE, network admin
    5.0 (2028?) : Contextual auto-escape, macros, sandbox policy : (breaking, RFC-gated)
```

---

## 🔜 Now — 4.1 / 4.2

### Platform currency

- [ ] 🟢 **PHP 8.6 support** *(label: `platform`)* — 8.6.0 ships 2026-11-19.
  Add to the CI matrix and `run-matrix.sh`; review new deprecations
  (`E_STRICT` cleanup aftermath, locale behaviour); confirm the 8.5 bundle
  parses unchanged. *Done when:* matrix 6/6 green on 8.6.
- [ ] 🟢 **Edition policy automation** — the 8.5 overlay mechanism generalizes:
  teach `tools/build.php` an `--edition=8.6` overlay dir so future language
  features land without forking files. Document the overlay contribution rule
  (behaviour-identical, whole-file, matrix-tested).
- [ ] 🟡 **PHP support window**: track upstream; announce EOL-driven minor
  bumps (8.3 security ends Dec 2030 — the portable edition lives *at least*
  that long).

### Developer experience (highest leverage per hour)

- [ ] 🟡 **VS Code extension `htmlphp`** *(label: `dx`)* — TextMate grammar for
  `%{…}`/`@{…}`/`<!--@Tag-->`/`<!--#ssi-->` inside `.html`, snippets for every
  tag & filter, and **live lint** by shelling to `bin/htmlphp lint --format=json`
  (annotations in-editor). No language server needed for v1; LSP later if demand.
- [ ] 🟢 **JetBrains/PHPStorm file-template + inspections recipe** (docs page;
  the grammar is 80 % Twig-shaped — document the mapping for existing plugins).
- [ ] 🟢 **GitHub Action `htmlphp/lint@v1`** — wraps the CLI, emits
  `::error file=…,line=…` annotations so PR diffs show template errors inline.
- [ ] 🟢 **Linter autofix (safe subset)** *(label: `linter`)* — `--fix` for:
  mismatched end-tag names (`<!--@EndLoop rows-->` completion), filter typos
  against the registry (`uppr`→`upper` when unique), `%[NAME]` legacy form
  rewrite. Never touches semantics it can't prove.
- [ ] 🟡 **`config.schema.json` + editor validation** — export the Config
  tree as JSON Schema from the readonly classes (reflection over defaults +
  enums + bounds); lets any editor validate `htmlphp.config.json` files and
  gives the `--config` CLI flag a schema-checked JSON sibling.

### Performance (measured, not vibes)

- [ ] 🟡 **Serialized AST cache tier** *(label: `performance`)* — persist
  `TagParser` trees (memo is per-process today) into the configured cache
  backend keyed by source hash + engine version; skips parsing on cold
  workers. Guarded benchmark first: only ship if p95 render improves ≥ 15 %
  on the bench suite.
- [ ] 🟢 **CI perf gate** — run `tools/bench.php` on a pinned runner, store
  JSON, fail PRs regressing > 10 % vs `main` median. Numbers live in the
  build, not in READMEs.
- [ ] 🔴 **Compile-to-PHP backend (opt-in)** *(label: `performance`)* —
  `Renderer` already walks a node tree; add a backend that emits closure-per-
  template PHP files into the cache dir (opcache-friendly). Off by default
  (an executable cache dir is an attack surface on shared hosting — the exact
  thing v4 avoided); behind `Config` + a hard "never for untrusted templates"
  doc wall. Only if the AST tier isn't enough.

### Cache & integrations

- [ ] 🟢 **Redis & Memcached cache drivers** *(label: `cache`)* — thin
  `CacheInterface` impls guarded by extension existence, factory-wired via
  `cache.driver: redis|memcached` + DSN in config. (PSR-16 hosts can already
  plug in via `Psr16Adapter`; native drivers remove the dependency argument.)
- [ ] 🟢 **First-party PSR bridge packages** — `htmlphp/psr-bridges`
  (composer-suggested): typed wrappers implementing *real* `Psr\Log`,
  `Psr\SimpleCache`, `Psr\Container`, `Psr\EventDispatcher` around our
  contracts, so framework DI can autowire both ways. Keeps the core
  dependency-free while making interop official.
- [ ] 🟡 **Streaming render (`yield`)** *(label: `performance`)* — generator
  variant `Engine::stream()` flushing per top-level node; target: MB-sized
  SSI-heavy documents and CLI exports without holding the whole string.
  Output cache disabled in streaming mode (documented).

## 🔭 Next — 4.3+

### i18n depth

- [ ] 🟡 **ICU MessageFormat subset** *(label: `i18n`)* — `plural{}`,
  `select{}`, `selectordinal{}` inside catalogue strings (parser + renderer,
  no `ext-intl` requirement), because gendered/ordinal languages hit the
  wall of `{0}` placeholders. Falls back to gettext forms when absent.
- [ ] 🟢 **XLIFF 2.0 import/export** in `Extractor`/`Catalog` — agency
  translation workflows (Loco, Crowdin, Phrase) all speak XLIFF; today they
  round-trip through POT.
- [ ] 🟡 **In-context translation mode** — `?htmlphp_i18n=edit` (capability-
  gated under WP, config-gated elsewhere): renders each message wrapped in a
  marker span with its msgid, plus a JS-free form endpoint to submit
  translations straight into a JSON catalogue. The "translator sees the
  button size" problem, solved without a SaaS.
- [ ] 🟢 **CLDR sync tool** — `tools/sync-plurals.php` diffs
  `PluralForms::LANGUAGE_RULES` against the CLDR JSON release and opens an
  issue on drift (the v3 French bug becomes structurally impossible).

### WordPress depth

- [ ] 🟡 **Gutenberg block `htmlphp/template`** *(label: `wordpress`)* —
  server-rendered block, attributes `template` + JSON `data`, template picker
  built from the locator roots. Needs a small JS build (`@wordpress/scripts`)
  — the first and only JS in the project, shipped prebuilt in the plugin.
- [ ] 🟢 **FSE compatibility pass** — verify `renderPart()` inside block
  themes, document `template-parts/` conventions; no code expected beyond
  locator roots.
- [ ] 🟢 **Multisite network admin tab** — per-site cache sizes, per-site
  audit summaries, bulk `cache:clear` (`wp htmlphp cache clear --network`).
- [ ] 🟡 **Cache warm cron** — `Maintenance\Cron` job that re-renders a
  declared template list (option `htmlphp_warm_list`) after `autoptimize`-
  style cache flushes; warms the output cache so first-hit latency dies.
- [ ] 🟢 **translate.wordpress.org sync** — `wp htmlphp i18n push/pull`
  mapping our domains onto GlotPress projects for plugin authors.

### Engine & language

- [ ] 🟢 **Whitespace control** *(label: `template-language`)* — `<!--@Loop- …-->`
  style trim markers (`-` left/right) for tag lines; the #1 cosmetic complaint
  with comment-tag syntax (blank lines in source). Linter-visible, config-off-able.
- [ ] 🟡 **`@Macro`/`@Import`** — parameterized reusable fragments beyond
  partials (named args, defaults). Gated on an RFC: macros blur the
  "small surface" line; the design must stay declarative (no closures).
- [ ] 🟢 **`RenderOptions` ergonomics** — `fromArray()` already exists;
  add named constructors (`RenderOptions::cached(ttl:)`, `::raw()`), because
  positional booleans at call sites are a readability tax.
- [ ] 🟡 **Sandbox policy object** *(label: `security`)* — one `SecurityPolicy`
  value object bundling today's scattered switches (raw filter, exec,
  printenv, echo allow-list, include roots) into a single "trust level"
  (`host | tenant | untrusted`) with a documented matrix — for hosts that
  render user-supplied templates (page builders!). Prep work for 5.0.

### Operations

- [ ] 🟢 **`bench.php --profile`** — per-stage timings (parse/tree/SSI/cache)
  from `RenderStats`, so "which stage regressed" is a command, not a debugger
  session.
- [ ] 🟡 **OpenTelemetry-friendly events** — a suggested (not required)
  bridge package mapping `htmlphp.rendered` stats onto OTel span attributes.
  Core stays dependency-free; the bridge lives in `htmlphp/psr-bridges`.
- [ ] 🟢 **`security.txt` + private reporting via GitHub** — formalize the
  disclosure path already documented in SECURITY.md.

## 🌅 Later — 5.0 candidates (breaking, RFC-gated)

- [ ] 🔴 **Contextual auto-escaping** — lexer detects attribute/JS/URL/CSS
  positions and picks the escaper per context (Twig-class behaviour). Big
  correctness win; big parser change; only with a deprecation runway
  (`syntax.escaping: flat|contextual`).
- [ ] 🔴 **Macros + typed template contracts** (if the 4.x `@Macro` RFC
  proves demand): declared input schemas per template, lint-checked at call
  sites — "props for HTML templates".
- [ ] 🟡 **Drop the 8.3 edition?** — *default: NO.* The portable edition is
  the product for our hosting reality. Revisit only when PHP 8.3 leaves
  security support (Dec 2030).
- [ ] 🟡 **`Template\Node` public stability promise** — freeze the node tree
  as public API (it's internal today) to let third parties write renderers,
  formatters, and a future HTML-minifier pass.

## 🧪 Considered & declined (with reasons)

| Idea | Verdict | Why |
|---|---|---|
| Depend on `psr/log` etc. directly | ❌ | Breaks the zero-dependency single-file promise; adapters give 95 % of the value |
| Twig-syntax compatibility layer | ❌ | Two grammars = two linters, two mental models; migration docs are cheaper forever |
| `eval`-based expression speedup | ❌🚫 | Violates principle #1 (templates are data). Non-negotiable |
| Auto-registering WP REST render endpoint | ❌ | Authenticated template rendering over HTTP is an information-disclosure magnet; CLI + shortcodes cover the need |
| Daemon/watch mode in CLI | ❌ | Ops surface without ops benefit; `lint` in CI + editor extension is the same DX |
| Bundling a markdown filter | ❌ (for now) | Pulls a parser family into scope; host hook (`filters()->add('markdown', …)`) is two lines |
| Reintroducing `%[NAME]` multi-pass | ❌ | The deterministic pipeline replaced it; see Migration §5.5 |

## Support & versioning policy

- **Semver**, with one honest caveat: 4.0 broke everything on purpose and
  said so in a migration guide; future majors will too, with ≥ 1 minor of
  deprecation runway.
- **PHP window:** each minor supports all PHP versions in *security support*
  at release time (today: 8.3 → 8.5, +8.6 from Nov 2026).
- **Editions:** identical behaviour is a test-enforced contract
  (`tests/run.php --lib=…` over the matrix), not a promise.
- **Security fixes** backport to the latest minor of each supported PHP line.

## Governance

- Propose: [GitHub Discussions → Ideas](https://github.com/paulmann/HTML.PHP/discussions)
  or an issue labelled `rfc`. Anything touching Security/Principles needs an
  RFC issue with the "constitution" quoted.
- This file is updated at every minor release; accepted RFCs move from
  Discussions into `Now/Next` with their tracking label.
- Want to pick something up? Items marked 🟢 with a label are intentionally
  small — see [Contributing → Good first contributions](Contributing#good-first-contributions).

---

*Roadmap items are intentions, not commitments — except the ones CI already
enforces. 🙂*
