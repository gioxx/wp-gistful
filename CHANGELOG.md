# Changelog

## 0.3.1 - 2026-12-03

- First release on the WordPress.org Plugin Directory (https://wordpress.org/plugins/gistful-for-github/). No functional changes from 0.3.0.
- Release workflow: a new version is also committed to the WordPress.org SVN repository (trunk and tag), with directory assets synced from `.wordpress-org/` when present.
- Dev dependencies: updated `glob` and `minimatch` (Dependabot alerts) and the other packages flagged by `npm audit`.

## 0.3.0 - 2026-11-22

- New `[gistful]` shortcode, always available. `[gist]` stays as a GistPress compatibility alias, but Gistful no longer replaces another plugin's `[gist]` handler (GistPress, Jetpack Shortcodes) unless the new "[gist] shortcode" takeover option is turned on in Settings > Gistful. The gist URL embed handler is registered under the `gistful` ID and runs after other handlers unless the takeover is on.
- The conflict notice shows only on the Plugins and Gistful settings screens, and says who renders `[gist]`.
- readme: "External services" section documenting the requests to GitHub, with links to GitHub's Terms of Service and Privacy Statement.

## 0.2.1 - 2026-11-15

- Text domain is now `gistful-for-github`, matching the WordPress.org slug, so translations from translate.wordpress.org load.

## 0.2.0 - 2026-11-08

- Copy buttons: "Copy" on every code and CSV file and "Copy all" on gists with more than one such file. They copy exactly the lines shown (no line numbers; CSV files copy as CSV rebuilt from the table; Markdown, shown rendered, has no button), announce the result to screen readers and fall back to the legacy copy command on sites without HTTPS. A small deferred script, served from the site, loads only on pages that show a gist with something to copy; without JavaScript nothing changes. Opt out globally (Settings > Gistful), per block (Display panel) or with `copy="no"` on the shortcode.
- Fix: GitHub occasionally serves a gist without syntax highlighting, and that copy was cached for the full TTL (and could replace the highlighted backup), so code showed without colours until the cache was cleared. Such a response (even a one-line snippet) is now treated like the API fallback: cached for at most one hour, never stored over a highlighted backup of the same code, and replaced by that backup when the post has one. Copies are compared by their code, so an edited gist always shows its current code and updates the backup.
- Plugins screen: "View on GitHub" (when the row does not already link to the repository) and "More plugins by Gioxx" links under the plugin description.

## 0.1.0 - 2026-11-08

Initial release.

- Gist embeds via a block, the `[gist]` shortcode and pasted URLs; drop-in replacement for GistPress.
- Server-side fetching with caching; local CSS, with no browser requests to GitHub from the plugin's own assets (Markdown gist images are served by GitHub).
- Dark mode (auto, light or dark override), line numbers, ranges and highlighting, multi-file gists.
- Markdown and CSV render inline; notebooks, maps and 3D models get a link to GitHub.
- GistPress migration tool with backup.
- Security hardening: strict HTML sanitizing, GitHub-only hosts, size and time limits, token from `GISTFUL_GITHUB_TOKEN` only.
- WP-CLI cache command and clean uninstall.
- WordPress.org packaging and Plugin Check in CI.
