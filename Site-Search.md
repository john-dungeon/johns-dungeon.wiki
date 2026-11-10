# Site Search (the sidebar search bar)

The search bar at the top of the left panel is Just the Docs' own (Lunr). It loads `/assets/js/search-data.json`. The theme only knows pages, so our copy of the index template adds table entries, which are not pages.

## What gets indexed

- **Pages:** the theme's own logic, untouched: one record per page and per `h2` section, skipping `search_exclude: true` pages.
- **Table entries:** one record per entry of every table whose page has `table:` (and is not `search_exclude`). `doc` is the table page's title, `title` is the entry name, `content` is the entry's text as plain words, `url` is the table page plus `#entry-slug`. Clicking a result opens that popup through `deeplink.js`.
- **Entry text:** the fields in the table's `search_fields` (default `description`). Each goes through the same rendering as the popup (`named-list.html` for lists, then `text.html`), so `[[links]]`, `***run-in headings***`, and tables become plain words.

## How it is built

- `zzzz-search-data.json` at the **repo root** copies the theme's `assets/js/zzzz-search-data.json` (v0.12.0), plus a final block for table entries (all variables start with `sx_`). It keeps the permalink `/assets/js/search-data.json`.
- It sits at the root because `include_relative` resolves relative to the **page being rendered** and cannot use `../`. At the root, `items/_entries.md` is reachable.
- `assets/js/zzzz-search-data.json` is a stub with a different permalink and no body. A local file at the theme's path replaces the theme's copy; without the stub both files would write `search-data.json`. **Never delete it.**
- The `zzzz-` name keeps the file last among root pages. Pages in folders render before root pages, so every page's `content` is already HTML when the index reads it.
- The block splits `_entries.md` on `---` lines the same way `search-table.html` does. That logic exists in two places (both use `table/split-entries.html`); if the entry format changes, check both.
- A table's page path comes from the page with `table: NAME` (`page.dir`), so the table's folder must hold that page and its `_entries.md`.

## Using it

- **New table or entries:** nothing to do if the text is in `description`. Otherwise add `search_fields`.
- **Exclude a table:** `search_exclude: true` on its page.
- **Not indexed:** monster intros and outros, tags, and column values (cost, CR...). Use the table's own search box.
- **Apostrophes:** `Alarcon's` and `Alarcon’s` are different words to the search. Entity forms (`&rsquo;`) are converted to a straight `'`.
- **Index size:** the file grows with entries and text length and downloads on every page. If slow, trim `search_fields` (drop long action lists first).
