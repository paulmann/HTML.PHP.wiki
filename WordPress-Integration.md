# WordPress Integration

WordPress is a **first-class but optional** host: the core library contains
zero WordPress knowledge, everything WP-specific lives in
`HtmlPhp\WordPress\*` behind existence guards, and the render engine,
caching, logging and i18n all plug into WP's own subsystems.

> [!NOTE]
> Canonical spec: [`docs/WORDPRESS.md`](https://github.com/paulmann/HTML.PHP/blob/main/docs/WORDPRESS.md).

## Two ways in

### The bundled plugin

[`wordpress/html-php/`](https://github.com/paulmann/HTML.PHP/tree/main/wordpress/html-php) —
loader with edition auto-select (Composer `vendor/`, else `lib/php85/html.php`
on PHP 8.5+, else `lib/php83/html.php`), activation hardening (uploads cache
dir + deny-all `.htaccess`), `uninstall.php` cleanup, `[htmlphp]` shortcode,
`htmlphp_render()` / `htmlphp_t()` helpers, Tools → HTML.PHP admin screen.
Missing library = one admin notice, never a fatal.

```php
// anywhere in a theme / mu-plugin once the plugin is active:
echo htmlphp_render('cards/author.html', ['author' => get_user_by('id', $id)]);
```

### Boot the bridge yourself (plugin/theme authors)

```php
add_action('plugins_loaded', static function (): void {
    require_once __DIR__ . '/lib/php85/html.php';

    HtmlPhp\WordPress\Bridge::boot([
        'templates' => ['paths' => [__DIR__ . '/templates']],
        'i18n'      => ['domain' => 'my-plugin'],
        'cache'     => ['ttl' => 300],
    ], setup: null, options: [
        'shortcode'     => 'mycard',  // [mycard template="…" k="v"]
        'content_ssi'   => false,     // SSI over the_content — opt-in!
        'admin_page'    => true,
        'admin_bar'     => null,      // default: WP_DEBUG
        'cli'           => true,      // wp htmlphp …
        'mirror_events' => true,      // engine events → WP hooks
    ]);
});
```

`boot()` merges WP-flavoured defaults **under** your config: theme
`htmlphp/` dirs (child first) prepended to `templates.paths`,
`ssi.document_root = ABSPATH`, cache = WP object cache (+transients) or files
in `{uploads}/htmlphp-cache`, rotating log driver, WP i18n delegation.
`Bridge::engine()` returns the instance; the bridge singleton is the **one
documented exception** to explicit-state rules — plugin lifecycles need it.

## Template discovery

```php
$loader = new HtmlPhp\WordPress\TemplateLoader(Bridge::engine());

$loader->render(['card', 'cards/card'], ['post' => get_post()]);
// suffixes tried for bare slugs: .ssi.htm .ssi.html .ssi .htm .html .tpl
// order: child theme → parent theme (locate_template) → your extra dirs

$loader->renderPart('content', 'single', ['post' => get_post()]);
// get_template_part()-style, returns string; missing part = diagnostic, not fatal
```

Every render auto-provides: `%{wp_blogname}` `%{wp_description}`
`%{wp_home_url}` `%{wp_locale}` `%{wp_year}` `%{wp_version}` `%{wp_charset}`
`%{wp_language}`.

> [!WARNING]
> `.php` files are **never** located as templates (v3 allowed it). A template
> is data; rendering PHP source as text is a disclosure bug, not a feature.

## Shortcodes

```php
(new HtmlPhp\WordPress\Shortcodes(Bridge::engine()))
    ->register('author_card', 'cards/author.html', ['role' => 'guest']);
// [author_card name="Ada"]bio here[/author_card]
// → name + role defaults + %{content} = "bio here"
```

The generic `[htmlphp template="…"]` shortcode (bridge option) needs no code.
Attribute names are validated; render failures return `''` + a `wp-bridge`
diagnostic — a broken template can never white-screen a page.

## Subsystem adapters

| WP subsystem | Adapter | Behaviour |
|---|---|---|
| Object cache | `WpCache` (`cache.driver: wordpress`) | `wp_cache_*` group `htmlphp_{blogId}` **plus** transients tier; key registry option makes `clear()` enumerable; multisite-safe |
| Logging | `WpLogger` (`log.driver: wordpress`) | rotating daily files in `{uploads}/html-php-logs/` + `debug.log` mirror under `WP_DEBUG_LOG` |
| i18n | built into `Translator` | `__/_n/_x/_nx` delegation with your domain, `determine_locale()`; misses fall through to engine catalogues |
| Hooks | event mirroring | `htmlphp.render` → `apply_filters('htmlphp_render')`, `htmlphp.error` → `do_action('htmlphp_error')`, `htmlphp.translate` → `apply_filters('htmlphp_translate')` |
| Content | `content_ssi` option | `the_content` through the SSI processor (`#exec` still policy-denied) — **trusted-author sites only** |
| Admin bar | `admin_bar` option | `RenderStats` summary node (ms/templates) when debugging |

## Admin screen (Tools → HTML.PHP)

Tabs: **Health** (PHP support window, debug display, memory, disk, uploads
writability, DB, cron, pending updates, engine diagnostics backlog) ·
**Templates** (lint report across every configured root) · **Cache** (driver,
clear) · **i18n** (locale, catalogue stats, audit pointer) · **Logs** (tail,
rotate) · **Info** (SystemInfo snapshot).

> [!TIP]
> Any tab can be overridden with a template at
> `htmlphp/admin/htmlphp/{tab}.html` in your theme/plugin roots — the screen
> is rendered **by the engine itself** with `tab/tabs/data/nonce_field/
> page_url` variables (the bundled plugin ships one as an example). All POST
> actions are nonce + `manage_options` protected.

## Maintenance toolkit (`HtmlPhp\WordPress\Maintenance\*`)

`Nonces` (create/verify/field) · `Options` (prefixed, typed) · `Transients`
(+`remember($key,$ttl,$factory)`) · `Notices` (one-shot queue) · `Db`
(always-`prepare`d queries, `tableSizes()`, `countTable()`) · `Cron`
(idempotent schedule/unschedule/next) · `Logs` (rotate/tail) · `SystemInfo`
(WP/PHP/server/engine snapshot — pass the engine) · `Updates` (pending
core/plugin/theme) · `Health` (actionable findings — pass the engine) ·
`Assets` (register with **filemtime cache busting**) · `Rest` (routes that
**always** carry a permission callback, `ok()/fail()` envelopes).

## Mailer

```php
HtmlPhp\WordPress\Mailer::send(
    Bridge::engine(),
    $user->user_email,
    'emails/welcome-subject.txt',   // template | path | inline '@{key}'
    'emails/welcome.html',
    ['name' => $user->display_name]
);
// subject renders unescaped (plain text), body per escape policy,
// Content-Type: text/html added unless you provide headers
```

## WP-CLI

```text
wp htmlphp info [--json]
wp htmlphp render <template> [--var=k:v]…
wp htmlphp lint [<path>]                 # exit 1 on errors → deploy gate
wp htmlphp cache clear
wp htmlphp i18n extract <dir> [--out=messages.pot]
wp htmlphp i18n audit <dir> [--locale=de]
wp htmlphp health
```

## Testing without WordPress

The repo's [`tests/wp-stubs.php`](https://github.com/paulmann/HTML.PHP/blob/main/tests/wp-stubs.php)
(+ `wp-stubs-extra.php`) stubs the entire WP surface the bridge touches —
hooks, shortcodes, options, transients, nonces, `$wpdb`, cron, uploads,
`WP_CLI`, object cache, `wp_mail` capture. The v4 suite runs all WordPress
tests under plain CLI PHP; reuse the stubs in your own CI.

➡️ Related: [CLI](CLI) · [ROADMAP → Gutenberg block, FSE, multisite, warm cron](ROADMAP#wordpress-depth)
