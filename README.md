# WP Multitool

**Find what's slowing your WordPress. Fix it.**

[wpmultitool.com](https://wpmultitool.com) · [Pricing](https://wpmultitool.com/pricing/) · [Docs](https://wpmultitool.com/docs/) · [Changelog](https://wpmultitool.com/changelog/)

---

WP Multitool is a 13-module WordPress performance and developer toolkit that replaces a stack of separate plugins with one modular, zero-overhead solution.

No external API calls. No data leaves your server. Every module runs independently — disabled modules add **zero overhead**.

## Modules

### Performance
| Module | What it does |
|--------|-------------|
| **Slow Query Analyzer** | MySQL EXPLAIN + rule-based analysis, health scores, CREATE INDEX suggestions — fully local, no AI |
| **Autoloader Optimizer** | Optimize wp_options autoload settings |
| **Find Slow Callbacks** | Profile action/filter callback performance |
| **Frontend Optimizer** | Defer scripts, remove emoji, clean `<head>`, disable XML-RPC |
| **Database Optimizer** | Clean transients, revisions, cron, orphaned data |
| **Database Health** | WP-CLI subcommand for database health reporting |

### Development
| Module | What it does |
|--------|-------------|
| **Config Manager** | GUI editor for `wp-config.php` constants with backups |
| **Shortcode Inspector** | Find and analyze all registered shortcodes |
| **System Info** | PHP, WP, MySQL, server, caching details |

### Media
| Module | What it does |
|--------|-------------|
| **Image Manager** | Manage image sizes, regenerate thumbnails |

### Admin
| Module | What it does |
|--------|-------------|
| **Dashboard Widget Manager** | Control dashboard widgets per user role |

### Utilities
| Module | What it does |
|--------|-------------|
| **Package Downloader** | Download plugins/themes as ZIP from admin |
| **Quick Updater** | Drag-drop plugin updates via ZIP upload |
| **Plugin Reactivator** | One-click deactivate + reactivate |

## WP-CLI Support

WP Multitool includes 7 WP-CLI subcommands:

```bash
wp multitool status          # Plugin status overview
wp multitool health          # WordPress health check
wp multitool db-health       # Database health report
wp multitool autoload        # Analyze autoloaded options
wp multitool slow-queries    # Run slow query analysis
wp multitool frontend        # Frontend optimization report
wp multitool clean           # Run database cleanup
```

## Key Differentiators

- **Modular**: Enable only what you need — disabled modules add zero overhead
- **Local-only**: No external API calls, no telemetry, no data leaves your server
- **Modern UI**: DataStar reactive interface, no page reloads
- **WP-CLI**: Full CLI support with 7 subcommands
- **One plugin**: Replaces Slow Log Analyzer, Query Monitor, WP-Sweep, and more

## Pricing

| Plan | Price | Modules |
|------|-------|---------|
| **Lite** | $9 one-time | 7 modules: Database Optimizer, Frontend Optimizer, Quick Updater, Dashboard Widget Manager, Package Downloader, Plugin Reactivator, System Info |
| **Pro Annual** | $199/year | All 13 modules, unlimited sites, updates while subscribed |
| **Pro Lifetime** | $499 one-time | All 13 modules, unlimited sites, lifetime updates |
| **Done For You** | $679 one-time | Lifetime license + full installation, configuration, and performance report delivered within 48h |

All plans cover unlimited sites. 30-day money-back guarantee, no questions asked.

→ [Compare all editions](https://wpmultitool.com/pricing/)

## Requirements

- WordPress 5.0+
- PHP 7.4+
- MySQL 5.7+ / MariaDB 10.2+

## Support & Issues

Use this repository to report bugs, request features, or ask questions.

- **Bug reports**: [Open an issue](https://github.com/MarcinDudekDev/wp-multitool/issues/new?template=bug_report.md)
- **Feature requests**: [Open an issue](https://github.com/MarcinDudekDev/wp-multitool/issues/new?template=feature_request.md)
- **Documentation & purchase**: [wpmultitool.com](https://wpmultitool.com)

## Author

Built by [Marcin Dudek](https://x.com/myththrazz) · [We Got This sp. z o.o.](https://we-got-this.biz/)
