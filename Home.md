# HTML.PHP 🧩⚡

[![Version](https://img.shields.io/badge/version-6.0.0-blue.svg)](https://github.com/paulmann/HTML.PHP/releases)
[![PHP](https://img.shields.io/badge/php-8.3%20%7C%208.5-777bb3.svg)](https://www.php.net/supported-versions.php)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](https://github.com/paulmann/HTML.PHP)
[![Tests](https://img.shields.io/badge/tests-391%20passing-success.svg)](https://github.com/paulmann/HTML.PHP/actions)
[![PHPStan](https://img.shields.io/badge/PHPStan-level%206%20%C2%B7%20full%20src-success.svg)](https://phpstan.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/paulmann/HTML.PHP/blob/main/LICENSE)

<img src="https://github.com/paulmann/HTML.PHP/raw/main/assets/social-preview.png"
     alt="HTML.PHP — a single-file PHP 8.3+/8.5 template engine: templates, Apache SSI and gettext i18n, escape-first, zero dependencies"
     width="100%">

> The production template engine for PHP that fits on a single file: **template
> processing + full Apache SSI + gettext i18n + WordPress maintenance toolkit** —
> with zero dependencies, zero globals and escaping on by default.

```php
$engine = HtmlPhp\Engine::create(['templates' => ['paths' => [__DIR__ . '/tpl']]]);
echo $engine->render('page.html', ['title' => 'Hello <World>']);   // auto-escaped ✨
```

---

## Why HTML.PHP exists

Shared hosting without Composer. Apache SSI directives that must keep working
behind PHP. Legacy `html4.pl` template trees. WordPress sites that need
translation audits and cache tooling. Tenants in one process that must not
share state. Most template engines solve one of these; HTML.PHP solves all of
them with one immutable `Config`, one DI `Container` and **no `$GLOBALS`
anywhere in the core** — enforced by a token-level test in CI.

📖 **New here?** Start with the [Problem Domain](Problem-Domain) analysis, then
[Getting Started](Getting-Started). The full story: [Architecture](Architecture).

## Feature matrix

| Area | What you get |
|---|---|
| 🧩 **Templates** | `%{var\|filters}` (57 built-ins), **inline expressions `%{= a / b * 100}`** with nested/dynamic keys (`rows[0].name`, `prices[currency]`, `get(fieldName)`), loops ×4 forms, expression `@If/@Elif/@Unless`, `@Set`, layout inheritance (`@Extends/@Section/@SectionParent`), scoped partials (`@Include … with/only/ignore-missing`), `@Raw`, `@Comment`, `@Break/@Continue` |
| 🌐 **Apache SSI** | `#config #set #include(stub,wait) #echo(encoding) #if/#elif/#else #exec(policy-gated) #fsize #flastmod #printenv #block/#endblock` + custom directive registry |
| 🗣️ **i18n** | PO/MO/**JSON/PHP** catalogues, plural rules for 60+ languages, contexts, domains, fallback chains, `Accept-Language` negotiation, `@Trans` blocks, **POT extraction + audit CLI**, locale-aware number/date formats |
| 🔒 **Security** | auto-escape ON, path containment + extension deny-lists, `#exec` deny-by-default, whitelisted expressions (no `eval`), `syntax.expressions` kill switch, dynamic keys that can never reach object properties, resource budgets on every recursion *and* on memos/iterators |
| 🔌 **WordPress** *(optional)* | bridge + plugin, shortcodes, theme template loader, object-cache/transient backend, rotating logs, admin screen, `wp htmlphp` CLI, maintenance toolkit ×12 |
| 🛠️ **Operations** | template **linter** (25 codes, CI exit codes, JSON), render cache (file/APCu/array/null/WP/PSR-16), `RenderStats` profiling, diagnostics collector, PSR-3-shaped logging, events |
| 📦 **Distribution** | single-file bundles `php83/html.php` & `php85/html.php` (no Composer needed) **and** PSR-4 source; PHPStan-clean; 391-test matrix across PHP 8.3/8.4/8.5 (with and without ext-intl) |

## Two editions

| Edition | File | PHP | Extras |
|---|---|---|---|
| **8.3 portable** | `php83/html.php` | 8.3 – 8.5+ | typed constants, readonly, enums |
| **8.5 modern** | `php85/html.php` | 8.5+ | pipe operator `\|>`, `array_find()`, property hooks, asymmetric visibility, `#[\NoDiscard]` |

Identical API & behaviour — both pass the same test matrix. Built from one
source tree by [`tools/build.php`](https://github.com/paulmann/HTML.PHP/blob/main/tools/build.php) with a CI drift gate.

## By the numbers

| | |
|---|---|
| Tests / assertions | **391 / 1331** — CI matrix: PHP 8.3·8.4·8.5 × src·php83·php85 × intl on/off (14 jobs) |
| Static analysis | PHPStan level 6, `[OK] No errors` — `phpstan-baseline.neon` is **empty by policy** (findings are fixed in code, never ignored) |
| Throughput (bench, PHP 8.3) | ~1 400 full renders/s (50-row loop + SSI + i18n) · 69 k simple renders/s · 626 k `t()`/s |
| Runtime dependencies | **none** (mbstring/intl/apcu enhance when present) |
| Bundle size | ~510 KB single file |

## Navigate this wiki

<table>
<tr>
<td width="50%" valign="top">

**🚀 Start here**
- [Problem Domain](Problem-Domain) — what's broken & why v4 exists
- [Getting Started](Getting-Started) — install → first render in 5 minutes
- [Template Syntax](Template-Syntax) — the full language
- [Expressions & Math](Expressions-And-Math) — inline `%{= …}`, nested variables
- [SSI Guide](SSI-Guide) — Apache mod_include under PHP

</td>
<td width="50%" valign="top">

**📚 Deep dives**
- [I18n Guide](I18n-Guide) — catalogues, plurals, extraction, audit
- [WordPress Integration](WordPress-Integration) — bridge, plugin, toolkit
- [Architecture](Architecture) — layers, pipeline, editions
- [Security Model](Security) — threat model & hardening

</td>
</tr>
<tr>
<td valign="top">

**📖 Reference**
- [Configuration](Configuration-Reference) — every key, bound & default
- [API Cheatsheet](API-Reference) — classes & methods
- [CLI](CLI) — `bin/htmlphp` / `wp htmlphp`
- [Diagnostics & Troubleshooting](Diagnostics-and-Troubleshooting)

</td>
<td valign="top">

**🧭 Project**
- [**ROADMAP**](ROADMAP) — where HTML.PHP is going
- [Migration 4.x → 5.0](Migration-4.x-to-5.0)
- [Migration 3.x → 4.0](Migration-3.x-to-4.0)
- [Testing & CI](Testing-and-CI)
- [Contributing](Contributing)

</td>
</tr>
</table>

---

> [!TIP]
> Every wiki page pairs with a canonical doc in the repository
> ([`docs/`](https://github.com/paulmann/HTML.PHP/tree/main/docs)) — the wiki is the
> tutorial & reference layer, the repo docs are the versioned contract.
