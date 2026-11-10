# Getting Started

## How to work on the site

1. Edit files on GitHub. Press `.` on the repository page to open **github.dev**, a browser editor with multi-file Search and Replace (regex supported).
2. Commit. GitHub Pages rebuilds the site (give it a minute or two).
3. Reload with a **hard refresh** (Ctrl+Shift+R). A mix of old and new script files breaks every table.
4. If something looks wrong, open the browser console (F12) first. A script error names the file and line. A Liquid or YAML mistake instead shows up as a failed build in the repository's **Actions** tab, or as a missing page or section.

## Reading a failed build

- A Liquid error names the *including* file, not the broken one. `'if' tag was never closed` reported in `search-table.html` can come from a template it includes (for example `templates/monster.md`). The reported line number is the clue: look for a file whose last line matches it.
- The usual cause is a file cut off by an incomplete paste or commit. After editing a template, check its last line, and replace whole files by selecting all before pasting.

## Quick checks

- Site search data: open `/assets/js/search-data.json` on the live site (add the `/johns-dungeon` base path). Empty or missing means the build failed.
- Entrance screen: type `SITE_SESSION` in the console; `timeout` should be a number. See [Entrance Screen](Entrance-Screen).
- Cursor: open the theme's stylesheet and search for `cursor:`.

## Facts about the repository

- `README.md`, `dev-notes.md`, and `assets/PERSONAL-NOTES.md` are listed under `exclude` in `_config.yml`, so they stay off the website. They are still in the public repository, so nothing private belongs in them.
- `defaults` in `_config.yml` sets `has_toc: false` for every page. Do not repeat it.
- The theme version is pinned. Change it on purpose.
- `color_scheme: dungeon` is the theme first-time visitors see. It must match a `themes.yml` `id`.
