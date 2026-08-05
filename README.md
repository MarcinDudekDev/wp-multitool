# WP Multitool

**Find out why your WP admin is slow. Scan, EXPLAIN, Fix.**

[wpmultitool.com](https://wpmultitool.com) · [Pricing](https://wpmultitool.com/pricing/) · [Docs](https://wpmultitool.com/docs/) · [Changelog](https://wpmultitool.com/changelog/) · [Compare](https://wpmultitool.com/compare/)

---

Most "optimization" plugins make pages arrive faster. WP Multitool answers the question underneath that: **why was the server slow to send them?** Slow queries, autoload bloat, plugin callbacks eating the request, an object cache that reports healthy while doing nothing useful, a debug log quietly filling the disk.

It ships **19 modules** (11 in Lite, 8 more in Pro). Enable only what you need — disabled modules never load and add zero overhead.

It is not a cache, and it is not trying to be. If your problem is render-blocking CSS or unoptimized images, use a caching or asset plugin. [The comparisons](https://wpmultitool.com/compare/) say so plainly, one competitor at a time.

## Latest release — 1.8.0 (23 July 2026)

- **Duplicate-optimization detector.** Reads your WP Rocket, Perfmatters, Autoptimize, Easy Optimizer and ASE settings and flags where they overlap with WP Multitool's own toggles, so two plugins stop fighting over the same setting.
- **Security fix in Config Manager.** `wp-config.php` backups were web-reachable; they are now protected and auto-deleted.
- **Plugins-screen Performance column** shows each plugin's own overhead rather than absolute figures.
- **Find Slow Callbacks** attributes self-time instead of blaming the parent hook.
- **Translations** for de, es, fr, it, pl, pt_BR.

Earlier: **1.7.0** added the 21-check Redis object-cache diagnosis (reads `INFO`/`CONFIG GET`, never `KEYS`) plus `wp multitool redis`, taking the CLI to 15 subcommands. **1.6.0** added the External Call Optimizer, which stops runaway `api.wordpress.org` update checks firing on every admin page load. Full history on the [changelog](https://wpmultitool.com/changelog/).

## Modules

### Performance

| Module | Edition | What it does |
|--------|---------|-------------|
| **Slow Query Analyzer** | Pro | Captures slow queries, runs MySQL `EXPLAIN` locally, and writes the actual `CREATE INDEX` statement — with one-click apply and one-click revert. No AI, no external service |
| **Autoloader Optimizer** | Pro | Classifies every autoloaded option (safe / active / inactive plugin / oversized / bloat) and fixes what it finds |
| **Find Slow Callbacks** | Pro | Per-callback profiling with exclusive self-time, attributed to the plugin or theme that defined the callback |
| **Site Doctor** | Lite | One whole-site scan, ranked worst-first — including 21 Redis object-cache checks that read the running server config, and a duplicate-optimization detector that flags settings you have switched on twice |
| **Frontend Optimizer** | Lite | Defer scripts, clean `<head>`, remove emoji/dashicons/jQuery Migrate, disable XML-RPC, security headers, login-attempt limiting |
| **Database Optimizer** | Lite | Transients, revisions, cron, orphaned data — with a SQL backup written before every delete |
| **Action Scheduler Optimizer** | Lite | Tame WooCommerce's Action Scheduler queue |
| **Plugin Performance Score** | Lite | Each plugin's own measured overhead, shown right on the Plugins screen |
| **Phone Home Guard** (External Call Optimizer) | Pro | Trim repeated outbound HTTP — including runaway `api.wordpress.org` update checks — without breaking the update gate |

### Diagnostics & development

| Module | Edition | What it does |
|--------|---------|-------------|
| **Debug Log Guard** | Pro | Stream, group and safely compact `debug.log` so it never eats the disk |
| **Config Manager** | Pro | GUI editor for `wp-config.php` constants, with a backup before every change and a syntax check before every write |
| **Shortcode Inspector** | Pro | Find and test every registered shortcode |
| **Image Manager** | Pro | Manage image sizes, find duplicate and unused ones, regenerate thumbnails |
| **System Info** | Lite | PHP, WordPress, MySQL, server and caching details |

### Admin & utilities

| Module | Edition | What it does |
|--------|---------|-------------|
| **Dashboard Widget Manager** | Lite | Control dashboard widgets per user role |
| **Package Downloader** | Lite | Download any installed plugin or theme as a ZIP |
| **Quick Updater** | Lite | Drag-and-drop plugin updates from a ZIP |
| **Plugin Reactivator** | Lite | One-click deactivate and reactivate |
| **Auto Updater** | Lite | One-click updates from wpmultitool.com with your licence key |

## WP-CLI

Fifteen subcommands, so a whole site can be diagnosed over SSH without opening a browser:

```bash
wp multitool doctor          # Whole-site scan, ranked worst-first
wp multitool redis           # Redis object-cache diagnosis (21 checks)
wp multitool slow-queries    # Slow query log and EXPLAIN analysis
wp multitool autoload        # Analyse autoloaded options
wp multitool db-health       # Database health report
wp multitool clean           # Database cleanup
wp multitool debug-log       # Inspect, compact or clear debug.log
wp multitool frontend        # Frontend optimization report
wp multitool image           # Image size management
wp multitool health          # WordPress health check
wp multitool healthcheck     # Extended health check
wp multitool modules         # List and toggle modules
wp multitool license         # Licence status
wp multitool quickstart      # Guided first run
wp multitool status          # Plugin status overview
```

## What it does not do

Being clear about this saves everyone time:

- **No page cache, no CSS/JS/image optimization.** Use WP Rocket, LiteSpeed, Perfmatters or a free all-in-one alongside it.
- **No field data or real-user monitoring.** For that, use PageSpeed Insights, WebPageTest or an APM.
- **Not free.** There is no free tier — Lite is $9 one-time.

## Privacy

Every diagnostic runs locally. Your slow queries, autoload contents, callback traces and config never leave your server, and the Slow Query Analyzer runs `EXPLAIN` against your own database rather than sending anything anywhere.

The one exception, stated plainly: **licence validation and update checks** contact `wpmultitool.com` and `api.polar.sh`. Nothing else in the plugin makes an outbound request to a third party.

## Pricing

| Plan | Price | Sites | Includes |
|------|-------|-------|----------|
| **Lite** | $9 one-time | Unlimited | 11 modules |
| **Pro** | $79/year | 1 site | All 19 modules |
| **Pro Annual** | $199/year | Unlimited | All 19 modules, updates while subscribed |
| **Pro Lifetime** | $499 one-time | Unlimited | All 19 modules, lifetime updates |

Money-back guarantee: 14 days on Pro ($79/yr), 30 days on everything else.

→ [Compare all editions](https://wpmultitool.com/pricing/)

## Requirements

- WordPress 5.0+
- PHP 7.4+
- MySQL 5.7+ / MariaDB 10.2+

## Support & issues

This repository is the public issue tracker. The plugin source is not hosted here.

- **Bug reports**: [Open an issue](https://github.com/MarcinDudekDev/wp-multitool/issues/new?template=bug_report.md)
- **Feature requests**: [Open an issue](https://github.com/MarcinDudekDev/wp-multitool/issues/new?template=feature_request.md)
- **Documentation & purchase**: [wpmultitool.com](https://wpmultitool.com)

## Author

Built by [Marcin Dudek](https://x.com/myththrazz) · [We Got This sp. z o.o.](https://we-got-this.biz/)
