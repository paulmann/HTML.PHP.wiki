# Template Syntax

HTML-first template language: every structural tag is an HTML comment, so
templates remain valid markup and degrade gracefully in editors.

> [!NOTE]
> Canonical spec: [`docs/TEMPLATE-SYNTAX.md`](https://github.com/paulmann/HTML.PHP/blob/main/docs/TEMPLATE-SYNTAX.md).
> This page is the working guide — recipes first, edge cases in callouts.

## Contents

1. [Processing order](#processing-order)
2. [Substitutions](#substitutions)
3. [Inline expressions & math](#inline-expressions--math)
4. [Filters](#filters)
5. [Loops](#loops)
6. [Conditionals & expressions](#conditionals--expressions)
7. [Set](#set)
8. [Layout inheritance](#layout-inheritance)
9. [Partials](#partials)
10. [Translation blocks](#translation-blocks)
11. [Raw & comments](#raw--comments)
12. [Strictness](#strictness)

## Processing order

```mermaid
flowchart LR
    A[source] --> B[parse → node tree]
    B --> C{extends?}
    C -- yes --> D[collect sections,\nrender parent chain ≤ 8]
    C -- no --> E[tree render\nloops·ifs·partials·set·trans\n+ %{} substitution]
    D --> E
    E --> F[SSI pass]
    F --> G{SSI emitted\ntemplate syntax?}
    G -- yes --> E2[one guarded re-render] --> H
    G -- no --> H[htmlphp.render filter → cache → out]
```

The parse tree is memoized per engine (LRU 512); identical sources parse once.

## Substitutions

| Form | Output |
|---|---|
| `%{name}` | variable, auto-escaped |
| `%{user.address.city}` | dot path: arrays → `ArrayAccess` → public props → `label()/getLabel()/isLabel()/hasLabel()` |
| `%{name\|upper\|truncate:20:…}` | filter chain |
| `%{html\|raw}` | unescaped (policy: `syntax.allow_raw_filter`) |
| `%{= done / total * 100 \| round:1 }` | **inline expression** (v5) — compute in place |
| `#{name}` · `#{= expr}` | identical alternate braces |
| `@{page.title}` | translation (catalogue → key itself as fallback) |
| `{name}` | only with `syntax.single_braces: true` |

Anything inside braces that is **not** a valid name (`[A-Za-z_][A-Za-z0-9_.-]*`)
and carries no `=` prefix is left untouched — CSS `body { color: red }` and
JS `if (x) { y() }` survive.

**Escaping rules** (auto-escape is ON by default):

- HTML-escaped (`ENT_QUOTES|ENT_HTML5|ENT_SUBSTITUTE`, `double_encode: false`)
  unless the chain contains `raw` **or** ends in an escaping filter
  (`escape/attr/url/json/js/css/nl2br`).
- Missing names follow `syntax.missing_var`:
  `empty` (default, + diagnostic) · `keep` · `placeholder` · `throw`.
  `null` values are **not** missing — they render `""` silently.

## Inline expressions & math

*(new in v5 — deep dive: [Expressions & Math](Expressions-And-Math))*

`%{= EXPR |filters}` computes **in the tag**: the payload after `=` runs
through the same sandboxed expression language as `@If`/`@Set` (closed
interpreter — no `eval`, no dynamic calls, no I/O), and the result passes
the normal filter + auto-escape pipeline.

```html
Progress: %{= done / total * 100 | round:1 }%          → Progress: 14.8%
Total:    %{= (price * qty) * (1 - discount / 100) | number:2 } €
Stock:    %{= stock - reserved > 0 ? 'in stock' : 'sold out' }

<!-- nested variables: hash element by key, key from data -->
%{= prices[currency] }        → 12.5        (currency = 'EUR')
%{= rows[i].name }            → Second      (i = 1)
%{= hash['x-1 y'] }           → keys a dot path cannot express

<!-- "variable inside a variable": the NAME comes from the data -->
%{= get(fieldName) }          → resolves the variable named by fieldName
%{= get('rows[1].name', '—') }
```

Rules that keep this safe and predictable:

- **The `=` prefix is mandatory.** `%{a-b}` stays a lookup of the variable
  literally named `a-b` — never a subtraction. Existing templates cannot be
  reinterpreted.
- Missing names inside an expression are `null` (→ `0` in arithmetic), like
  in `@If`/`@Set`; the `missing_var` policies apply to plain names only.
- Broken expression → tag stays **visible** in the output + one
  `expr-invalid` diagnostic (strict mode: exception). Nothing half-renders.
- `syntax.expressions: false` closes the gate completely (fail-closed,
  `expr-disabled` diagnostic) — recommended for user-editable templates
  together with `allow_raw_filter: false`.
- Division/modulo by zero → `0`; `INF`/`NAN` → `0`; budgets on length,
  nesting depth, AST memo and iterable walks.

## Filters

`%{v|filter:arg:'quoted:arg'}` — args split on `:`; quotes protect separators
(`|date:'H:i'`); `\` escapes inside quotes. Filters take & return `mixed`.

<details>
<summary><b>All 57 built-in filters</b> (click to expand)</summary>

| Group | Filters |
|---|---|
| Escaping | `escape`/`esc`/`e[:strategy]` · `attr` · `url` · `json` · `js` · `css` · `raw` |
| Text | `upper` · `lower` · `ucfirst` · `title` · `words` (count!) · `trim[:chars]` · `pad[:len[:str[:left]]]` · `repeat[:n]` · `replace:from:to` · `truncate[:len[:suffix]]` · `excerpt[:len[:suffix]]` · `nl2br` · `striptags` · `slug[:sep]` |
| Numbers | `number[:dec[:point[:thousands]]]` (locale-aware default) · `round[:n]` · `cleanround[:n]` · `int` · `float` · `div:by` (0 on zero divisor) · `abs` |
| Arithmetic (v5) | `add:n` · `sub:n` · `mul:n` · `mod:n` · `pow:n` · `sqrt` · `pct:total[:dec]` · `sum` · `avg` · `clamp:min:max` |
| Date/time | `date[:format]` · `ago` (clock-injected: "3 days ago") |
| Arrays/strings | `join[:sep]` · `split:sep` · `length` · `first` · `last` · `reverse` · `sort[:desc]` · `unique` · `slice:offset[:len]` · `keys` |
| Misc | `default:value` · `translate[:…]` · `base64` · `md5` · `sha1` |

</details>

```php
// custom filters are per-engine instances — no statics
$engine->filters()->add('money', fn(mixed $v): string => '€ ' . number_format((float) $v, 2));
```

Unknown filter → `filter-unknown` diagnostic + pass-through (or exception in
`syntax.strict`).

> [!WARNING]
> **Filter arguments are literals, never variables.** `%{done|pct:total}`
> divides by the *string* `total` → `0`. The linter warns
> (`filter-arg-not-numeric`); the data-driven form is `%{= done / total * 100}`.

## Loops

```html
<!--@Loop rows-->            row fields shadow outer scope; scalar = 1 row as %{value}
<!--@Loop item in rows-->    alias only
<!--@Loop k, v in map-->     key + value
<!--@Loop i in 1..10-->      inclusive range (either direction)
<!--@Else-->                 empty/missing iterable branch
<!--@EndLoop rows-->
```

Inside a row: `_index` (0-based) · `_position` (1-based) · `_key` · `_first` ·
`_last` · `_count` · `_odd` · `_even` · and the `loop` map
(`%{loop.index}`, `%{loop.length}`, …). `<!--@Break-->` / `<!--@Continue-->`
work anywhere inside (typically under an `@If`).

Iterables: arrays · `Traversable` · `ArrayAccess&Countable` · objects (public
props) · scalars. Guards: `limits.max_loop_rows` (truncate + diagnose),
`limits.max_loop_depth`.

```html
<table>
<!--@Loop k, v in config-->
    <tr class="<!--@If _odd-->alt<!--@EndIf-->"><th>%{k}</th><td>%{v|escape}</td></tr>
<!--@Else-->
    <tr><td colspan="2">@{config.empty}</td></tr>
<!--@EndLoop-->
</table>
```

## Conditionals & expressions

```html
<!--@If total > 100 && currency == "EUR"-->Free shipping
<!--@Elif total > 0-->%{ship|number:2}
<!--@Else-->Checkout empty
<!--@EndIf-->

<!--@Unless user.hidden-->…<!--@EndUnless-->   <!-- = If !EXPR -->
<!--@If flag-->…<!--@EndIf-->                  <!-- v3-style truthiness still works -->
```

The expression language is a **closed interpreter** (no `eval`, ever):

| Category | Available |
|---|---|
| Literals | numbers, `'strings'`, `true/false/null` |
| Names | scope vars, dot paths |
| Index (v5) | `rows[0]` · `prices[currency]` · `hash['x-1 y']` · `rows[0].name` · `name[-1]` (UTF-8 string offsets) |
| Compare | `== != === !== < <= > >=` (numeric-aware) |
| Logic | `&&`/`and` · `\|\|`/`or` · `!`/`not` |
| Math | `+ - * / %` (÷0 → 0) · `~` concat |
| Choose | `?:` ternary · `??` coalesce |
| Sets | `x in list` · `s matches '/re/'` (literal patterns only) · `a..b` ranges (capped) |
| Functions | `count length empty defined min max abs round floor ceil int float str lower upper number default` + v5: `pow sqrt sum avg clamp get` |

Truthiness = PHP (`''`, `'0'`, `[]`, `null`, `false` are false). Broken
expression → `template-lint` diagnostic + false branch (lenient) or
`TemplateSyntaxException` (strict). ASTs are memoized — 10 000-row loops parse
the condition once.

## Set

```html
<!--@Set total="price * qty + shipping"-->
<!--@Set label = 'Ready to ship'-->
<!--@Set share="clamp(done / total * 100, 0, 100)"-->
%{total|number:2} · %{share|round:1}%
```

Writes into the **current scope frame** — inside a loop it dies with the
iteration; the outer scope keeps its value. The value is the full expression
language, so v5 indexing/`get()`/math work here too. One-off computations
usually read better inline: `%{= done / total * 100 | round:1}`.

## Layout inheritance

```html
<!-- layouts/base.html -->
<!doctype html>
<title><!--@Section title-->My Site<!--@EndSection--></title>
<main><!--@Section content-->Nothing here.<!--@EndSection--></main>
```

```html
<!-- pages/checkout.html -->
<!--@Extends "layouts/base.html"-->
<!--@Section title-->%{shop} — Checkout<!--@EndSection-->
<!--@Section content-->
    <h1>@{checkout.heading}</h1>
    <!--@SectionParent-->            <!-- optional: keep parent default too -->
<!--@EndSection-->
```

- First `@Extends` wins; other top-level child output is dropped (Twig rule).
- Chains resolve deepest-override-first; `@SectionParent` steps one level down.
- Depth > 8 → `TemplateException` (cycle guard).

## Partials

```html
<!--@Include "parts/card.html"-->                    current scope inherited
<!--@Include "parts/card.html" with="title,url"-->   only listed vars (isolated)
<!--@Include "parts/card.html" only-->               empty scope
<!--@Include "parts/optional.html" ignore-missing--> silent when absent
```

Resolution: including document's directory → `templates.paths` →
`@namespace/` roots; default extension appended. Absolute paths, traversal
and denied extensions are refused ([Security](Security#2-filesystem-containment-traversal--source-disclosure)).
Missing without `ignore-missing` → `TemplateNotFoundException`.

## Translation blocks

```html
<!--@Trans-->Hello<!--@EndTrans-->                    static msgid "Hello"
<!--@Trans-->Hello %{name}<!--@EndTrans-->            msgid "Hello {0}" + arg
<!--@Trans count="%{n}" domain="shop" context="cart"-->
    %{n} item
<!--@Plural-->
    %{n} items
<!--@EndTrans-->
```

`%{…}` placeholders become positional `{0}`, `{1}`… — exactly what
`i18n:extract` writes to the POT, so catalogues and templates agree by
construction. `{count}` is available when `count=` is set. Args are escaped
per the render's policy. → [I18n Guide](I18n-Guide)

## Raw & comments

```html
<!--@Raw--> %{not_a_var} <!--@If ignored--> <!--@EndRaw-->
<!--@Comment--> design note, never rendered <!--@EndComment-->
```

## Strictness

| Situation | Lenient (default) | `syntax.strict: true` |
|---|---|---|
| Unbalanced/unknown tags | **always** `TemplateSyntaxException` | same |
| Unknown filter | diagnostic + pass-through | exception |
| Broken condition expression | diagnostic + false | exception |
| Broken inline `%{= …}` | `expr-invalid` + tag kept visible | exception |
| `%{= …}` with `syntax.expressions: false` | `expr-disabled` + tag kept | tag kept (never throws) |
| Missing variable | per `missing_var` policy | typically `throw` |

> [!TIP]
> Don't discover any of this at runtime: `bin/htmlphp lint templates/`
> catches all of it pre-deploy with file/line and CI exit codes. → [CLI](CLI)
