# Diagnostics & Troubleshooting

Nothing fails silently — but you do need to know where to look. Three
layers: **exceptions** (structural), **diagnostics** (data/policy),
**events/logs** (observability).

## Where errors surface

```mermaid
flowchart LR
    A[problem] --> B{structural?}
    B -- "unbalanced tag,\nmissing template,\nbad expression syntax" --> X["throws\nTemplateSyntaxException /\nTemplateNotFoundException"]
    B -- "missing var, denied exec,\nfailed include, unknown filter" --> D["Diagnostics\n(capped, coded)"]
    D --> L["Logger\n(log.forward_diagnostics)"]
    D --> E["event htmlphp.error\n(WP: do_action('htmlphp_error'))"]
    D --> A2["admin screen / wp htmlphp health / CLI"]
```

```php
// Inspect after a render:
foreach ($engine->diagnostics()->all() as $entry) {
    // ['code' => 'missing-var', 'message' => …, 'context' => […], 'where' => 'file:line', 'time' => …]
}
$engine->diagnostics()->count('ssi-include-failed');   // by code
$engine->diagnostics()->clean();                        // bool — handy in tests

// React live:
$engine->events()->on('htmlphp.error', function (string $code, string $msg, array $ctx) {
    error_log("[htmlphp] {$code}: {$msg} " . json_encode($ctx));
});
```

## Diagnostics code table

| Code | Typical cause | First move |
|---|---|---|
| `missing-var` | `%{name}` absent from every scope frame | check the data contract; policy in `syntax.missing_var` |
| `ssi-include-failed` | `#include` unresolved / outside root / denied extension / too big | verify path, root, deny-list; `stub=` for graceful fallback |
| `ssi-include-cycle` | A includes B includes A | break the cycle; the guard already stopped it |
| `ssi-limit-reached` | depth (>16) or tag budget (>256) exhausted | raise `limits.max_ssi_*` deliberately, or restructure |
| `ssi-exec-denied` | `#exec` under `deny`/failed allow-list/delegate said no | intended — see [SSI → exec](SSI-Guide#exec-policies) |
| `ssi-exec-failed` | spawn error, timeout, non-zero exit, truncated output | check binary/limits; prefer custom directives |
| `ssi-expr-error` | unparseable `#if` expr, over-long, `-A/-U` used | fix expression; it evaluated **false** |
| `ssi-unknown-directive` | `<!--#frobnicate-->` left verbatim | typo? register a custom directive |
| `filter-unknown` | `%{x\|uppr}` | typo; `lint` catches it pre-deploy |
| `expr-invalid` *(v5)* | malformed inline `%{= …}` (also over-long / too deep) | the tag stayed **visible** in the output — fix the expression; `lint` finds it pre-deploy |
| `expr-disabled` *(v5)* | `%{= …}` met `syntax.expressions: false` | intended when the gate is closed; nothing was evaluated |
| `regex-failed` | PCRE error on hostile input | patterns are hardened; inspect the logged pattern |
| `catalog-parse` | unreadable/malformed PO/MO/JSON catalogue | validate the file; loader returned null |
| `cache-io` | cache dir unwritable / driver unavailable | permissions; fallback was applied |
| `loop-guard` | row limit / nesting / huge range | data size vs `limits.max_loop_rows` |
| `template-lint` | lenient-mode expression problems at render | run `lint` for the full picture |
| `wp-bridge` | shortcode/part render failure, missing part | check template locator roots |

## Lint issue codes

`unknown-tag` · `unclosed-tag` · `unbalanced-tag` · `orphan-mid` ·
`unknown-filter` · `filter-disabled` · `filter-arg-not-numeric` *(warning,
v5)* · `bad-expression` · `expressions-disabled` *(v5)* ·
`unresolved-include` · `unresolved-extends` · `missing-reference` ·
`loop-range-too-large` · `loop-signal-outside-loop` ·
`trans-count-without-plural` · `trans-plural-without-count` ·
`trans-nested-tag` · `untranslated-message` · `unknown-ssi-directive` ·
`ssi-missing-expr` · `ssi-include-target` · `ssi-echo-var` · `ssi-set-var` ·
`ssi-bad-expr` · `ssi-exec-denied` *(info)* · `template-unreadable`

## FAQ

<details>
<summary><b>My HTML shows as <code>&amp;lt;b&amp;gt;</code> — double escaping?</b></summary>

Auto-escape is ON by default in v4 (v3: off). You're passing **pre-escaped**
or **intentionally raw HTML** data. Fix at the source: pass raw strings and
let the engine escape, or mark the trusted spot `%{html|raw}`. Blanket
`auto_escape: false` works but re-opens the v3 XSS model — last resort.
</details>

<details>
<summary><b><code>TemplateNotFoundException</code> but the file exists</b></summary>

The locator only searches `templates.paths` (+ `@namespace` roots, + the
including document's dir for partials) and **refuses absolute paths and
`..` in template data**. Check: path in `paths`? extension matches
`templates.extension` or is written out? file inside a root (not symlinked
out)? For host-provided absolute paths use `renderFile()` directly.
</details>

<details>
<summary><b>SSI includes render nothing</b></summary>

Walk the deny chain: (1) `ssi.enabled`? (2) resolved inside
`document_root`/`RequestContext`? (3) extension not denied (`.php`, `.inc`,
dotfiles…)? (4) under `max_include_bytes`? (5) cycle/depth/budget? Every
refusal recorded a diagnostic — read
`$engine->diagnostics()->byCode('ssi-include-failed')` first, guess second.
</details>

<details>
<summary><b><code>#exec</code> does nothing</b></summary>

By design: `ssi.exec_mode` defaults to `deny`. See
[SSI → exec policies](SSI-Guide#exec-policies). If you enabled `allow-list`:
binaries must realpath/basename-match `exec_cmd_allow` *and* be executable;
`cgi=` must be root-contained with an allowed extension.
</details>

<details>
<summary><b>Cache never hits</b></summary>

Keys include locale, escape policy, anchor file/root and a hash of the
**variables** — a timestamp or nonce in `$vars` means every render is unique
(by design). Move volatile values out of cached renders, or render cached
shell + dynamic islands separately. Also check `cache.enabled` /
`RenderOptions(cache: true)` and `diagnostics()->byCode('cache-io')`.
</details>

<details>
<summary><b>Translations show the key/source text</b></summary>

In order: catalogue actually loaded? (`$engine->translator()->stats()`,
`hasCatalogue('de')`) → naming convention matches
(`messages-de.po`, `de.po`, `de/LC_MESSAGES/messages.po`, `.json`, `.php`)?
→ locale normalized the way you think (`de_DE` ≠ `de`; check `fallback`)? →
WP delegation returning the source string (that's a *miss*, falls through)?
→ fuzzy entries are ignored on purpose. `wp htmlphp i18n audit` answers all
of this in one command.
</details>

<details>
<summary><b>French plurals were wrong before v4</b></summary>

Known upstream bug: v3 shipped **no French rule**, defaulting to `n != 1`
(so `0 élément`→plural form). v4 added `fr`/`pt`/`kab` = `n > 1`. If you
hard-corrected around it, remove the workaround.
</details>

<details>
<summary><b>Blank page / white screen under WordPress</b></summary>

The bridge never fatals on template errors (shortcodes return `''` +
diagnostic). A WSOD usually means the **library didn't load**: check the
admin notice ("library not found"), confirm `lib/php83|php85/html.php` or
Composer autoload is present, and that PHP ≥ 8.3 (the 8.5 bundle parse-errors
on 8.3 by design — use the 8.3 bundle there). `wp htmlphp info` when CLI
works.
</details>

<details>
<summary><b>Long-running worker serves stale dates/templates</b></summary>

Flush per job/deploy: `$engine->clearCache()` (parse memo + locator +
output cache) and `Template\Expression::reset()`; inject a `ClockInterface`
so time is never accidental. Catalogues: `Translator::reset()` after
reloading PO/JSON files.
</details>

<details>
<summary><b>Performance: what's slow?</b></summary>

`$engine->stats()` after a render: `durationMs`, per-stage counters,
`templates[]` touched, cache hit. Then `php tools/bench.php` for reference
numbers on your box (~1.4 k full renders/s incl. SSI+i18n on 50-row
templates is the baseline shape). Big documents: enable the output cache,
keep loops under the row cap, avoid per-row `#exec`.
</details>

## Getting help

1. Reproduce with `Engine::create(['debug' => true, 'log' => ['driver' => 'array']])`
   and dump `diagnostics()->all()`.
2. `bin/htmlphp lint` the template; `config:dump` the effective config.
3. Search [issues](https://github.com/paulmann/HTML.PHP/issues) → open one
   with the diagnostic output, template snippet, and `version()` banner.
4. Security? **Private** report — see [Security → Reporting](Security#reporting).
