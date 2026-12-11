# WARP.md

This file gives guidance to WARP (warp.dev) and other coding agents working in this repository.

## Project overview

- Drupal 11 multisite based on `drupal/recommended-project`, document root `web/`.
- Two sites:
  - **`the`**: thegallery.art (`web/sites/the`, theme `the`).
  - **`zeigen`**: zeigen.online (`web/sites/zeigen`, theme `zeigen`, a child of `the`).
- Split out of the older `ibase` multisite. Only code used by these two sites is kept.
- Local development runs in DDEV (`.ddev/config.yaml`, project name `thegallery`): PHP 8.3, nginx-fpm, MariaDB 10.6 (same as production).

## Local URLs

| Site   | URL                                    | Site dir             | Database |
|--------|----------------------------------------|----------------------|----------|
| the    | https://thegallery.ddev.site           | `web/sites/the`      | `the`    |
| zeigen | https://zeigen.thegallery.ddev.site    | `web/sites/zeigen`   | `zeigen` |

- Hostnames are set in `.ddev/config.multisite.yaml`, and mapped to site dirs in `web/sites/sites.local.php` (included from `sites.php`).
- Both databases live in the one DDEV db container. `settings.all.php` sets the DDEV connection with database `db`, and each site's `settings.local.php` overrides the database name.
- Always pass `-l` to drush:
  - `ddev drush -l thegallery.ddev.site <cmd>`
  - `ddev drush -l zeigen.thegallery.ddev.site <cmd>`

## Key commands

- Start/stop DDEV: `ddev start`, `ddev stop`.
- Install dependencies: `ddev composer install`.
- Import a DB dump: `ddev import-db --database=the --file=<dump>.sql` (and `--database=zeigen`).
- Clear caches: `ddev drush -l <host> cr`.
- Run DB updates: `ddev drush -l <host> updb -y`.
- Import config: `ddev drush -l <host> cim -y` (config lives in `config/<site>/sync`, e.g. `config/the/sync`).
- `ddev cmd <command>` (`.ddev/commands/host/cmd`) runs a command inside the web container, in the directory matching your current host directory. Example: `cd web/themes/the && ddev cmd npm install`.
- Helper shell scripts for DB sync and backups live in `scripts/`.

## Settings layout

- `web/sites/<site>/settings.php` sets `config_sync_directory`. It then includes `web/sites/all/settings.all.php` and the site's `settings.local.php`.
- `settings.all.php`:
  - Derives `$site_name` from `$site_path` and uses it as `hash_salt`.
  - Sets the private file path to `../private/$site_name` and the temp path to `../tmp/$site_name`.
  - When `IS_DDEV_PROJECT=true`, it enables dev settings: no CSS/JS aggregation, null render/page caches, verbose errors, and the DDEV DB credentials.
- `settings.php`, `settings.local.php` and `sites.local.php` are git-ignored. They are environment specific, so keep a local copy.
- `stage_file_proxy` (a require-dev package) is configured in each site's `settings.local.php` to fetch missing images from production. It is excluded from config export.

## Custom code

Custom modules are in `web/modules/custom`:

| Module | Enabled on | Purpose |
|--------|-----------|---------|
| `ibase_block_styles` | the | Block style definitions for block_style_plugins. |
| `ibase_email_js` | both | EmailJS-based contact form block. |
| `ibase_external_content` | zeigen | Pulls artworks from thegallery.art JSON:API into local nodes and media. |
| `ibase_forms` | zeigen | Form alters. |
| `ibase_menu` | both | Main menu template `menu--main--the.html.twig` with the language dropdown, plus its JS/CSS. |
| `ibase_responsive_lb` | both | Responsive Layout Builder sections. |
| `ibase_seo` | both | JSON-LD, page meta tags, robots.txt and llms.txt for each site. |
| `the_content` | both | Content blocks, for example a sidebar node block. |
| `the_pager` | the | Custom pagers. |
| `the_price` | the | One-off migration of legacy price fields to Price paragraphs. |
| `the_update` | the | Update hooks for the `the` site. |

- `web/modules/sandbox/price` is a sandboxed copy of the `price` module, decoupled from Commerce, and is enabled on both sites.
- Contrib modules come from Composer only. Remove a package with `ddev composer remove` once its modules are disabled on both sites.

## Theming

- **`the`** (`web/themes/the`): Starterkit-based theme on top of `stable9`, written in Stylus.
  - `ddev cmd npm install`, then `ddev cmd npm run compile` (one-off build) or `ddev cmd npm run watch`.
  - `ddev cmd npm run reload` runs livereload for the CSS.
- **`zeigen`** (`web/themes/zeigen`): child theme of `the` with its own `zeigen/global` library.
  - `ddev cmd npm run livereload` runs livereload for the CSS.

## Testing

- There are no custom PHPUnit suites yet. If you add tests under `web/modules/custom/<module>/tests`, run them with `ddev exec ./vendor/bin/phpunit ...` once a `phpunit.xml` exists.
- Smoke test: run `cr` on both sites, then check that the home page and a few detail pages return 200 on each host.
