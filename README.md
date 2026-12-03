# Gistful for GitHub

Embed GitHub Gists in WordPress. A modern replacement for GistPress.

Available on the WordPress.org Plugin Directory: [Gistful for GitHub](https://wordpress.org/plugins/gistful-for-github/).

Based on GistPress by Brady Vercher and Gary Jones. Licensed GPL-3.0-or-later.

## Features

- Block, `[gistful]` shortcode (plus `[gist]` as a GistPress compatibility alias) and pasted URLs; replacement for GistPress.
- Server-side fetch and cache; local CSS and a small local script only for the copy buttons, so the plugin's own assets make no browser requests to GitHub (images inside Markdown gists are served by GitHub).
- "Copy" button per code and CSV file and "Copy all" on multi-file gists (only the lines shown; Markdown, shown rendered, has none); opt out in the settings, per block or with `copy="no"`.
- Dark mode (auto or forced), line numbers, ranges, highlighting, multi-file gists.
- Markdown and CSV render inline; files GitHub shows with special viewers (notebooks, maps, 3D models) get a link to GitHub.
- GistPress migration tool, WP-CLI cache command, hardened HTML sanitizing.
- Optional API token via the `GISTFUL_GITHUB_TOKEN` constant (never stored).

## Requirements

PHP 8.1+, WordPress 6.5+.

## Installation

From the WordPress dashboard: **Plugins → Add New**, search for "Gistful for GitHub", then install and activate it. Updates arrive through the usual WordPress update screen.

Without WordPress.org: download `gistful-X.Y.Z.zip` from the [latest GitHub release](https://github.com/gioxx/wp-gistful/releases/latest) and upload it from **Plugins → Add New → Upload Plugin**, or build it yourself with `bin/package.sh`.

Coming from GistPress: `[gist]` stays with GistPress until you deactivate it, or until you enable the takeover option in **Settings → Gistful**. **Tools → Gistful Migration** imports its backups and cleans up its data.

More plugins by the same author: [wordpress.gxware.org](https://wordpress.gxware.org/).

## Language

The plugin interface is in English. Translations (including Italian) are handled on [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/gistful-for-github/) under the text domain `gistful-for-github`, rather than bundled with the plugin.

## Development

Everything is project-local: no Docker or MySQL needed. Tests run on SQLite.

```bash
composer install
composer test                       # PHPUnit (WP test suite on SQLite)
composer test -- --filter test_name # run a subset
composer lint                       # PHPCS (WordPress standards)
composer serve                      # dev site on http://localhost:8888 (admin / password)
bin/dev-site.sh 9000                # same, custom port
npm ci                              # JS dependencies
npm run build                       # compile the block into build/
npm run test:unit                   # Jest
bin/package.sh                      # build dist/gistful.zip (WordPress.org package)
```

`npm run test:php` delegates to `composer test`. The dev site and test database live under the git-ignored `.dev/` directory; WordPress core is in `vendor/johnpbloch/wordpress-core`.

## Releasing

Bump the version in `gistful.php` (both the `Version` header and `GISTFUL_VERSION`), in `package.json` and in `Stable tag` in `readme.txt`. Add a `## X.Y.Z - YYYY-MM-DD` section to `CHANGELOG.md`, and a `= X.Y.Z =` entry to the changelog and upgrade notice in `readme.txt`. When the change to `gistful.php` reaches `main`, the Release workflow:

1. builds the package with `bin/package.sh` and publishes a GitHub release `vX.Y.Z` with `gistful-X.Y.Z.zip` and that changelog section;
2. commits the same package to the WordPress.org SVN repository (`trunk` and `tags/X.Y.Z`), using the `SVN_USERNAME` and `SVN_PASSWORD` repository secrets.

A version that is already tagged on GitHub or in SVN is skipped, so a manual run of the workflow retries only what is missing. The job stops if `Version` and `Stable tag` differ.

WordPress.org directory assets (`banner-772x250.png`, `banner-1544x500.png`, `icon-128x128.png`, `icon-256x256.png`, `icon.svg`, `screenshot-N.png`) live in `.wordpress-org/`, which is kept out of the plugin package. A change there on `main` syncs them to the SVN `/assets` folder without a new release. Screenshot captions go under `== Screenshots ==` in `readme.txt`.

## Credits

Based on [GistPress](https://github.com/bradyvercher/gistpress) by Brady Vercher and Gary Jones.
