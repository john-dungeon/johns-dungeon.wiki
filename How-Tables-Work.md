# How a Table Is Built

Liquid builds each row and popup at build time; a script then makes it interactive. They share these attributes:

- `data-config` on `.search-table`: the table's settings file as JSON.
- On each row: `id` (slugified name), `data-tag-names`, `data-v-KEY` (lowercase displayed value), `data-o-KEY` (the `options_` values), `data-s-KEY` (sort override from a column `note`).
- Popup HTML sits in `.st-details`, one `<div data-for="ROW-ID">` per entry. `deeplink.js` opens a popup when the URL ends in `#entry-name` (after the entrance screen is passed) and removes the hash when the popup closes.

## Build steps (`search-table.html`)

1. Read `_entries.md` from the page's own folder (`include_relative`).
2. Split on `---`.
3. Parse each entry into packed fields.
4. Compute tags (including `auto_tags`).
5. Build each row's cells and the popup from the template.
6. Wrap everything in the toolbar, table, and dialog markup.

Every variable it creates starts with `st_`.

## Scripts (`assets/js/search-table/`)

The first four never touch the page, so they can be tested alone.

- `utils.js`: `t()` wording helper (reads `strings.yml`), number syntax (`NUMBER`, `parseSpan`), small DOM helpers.
- `columns.js`: column types. **To add a type, add one line to `TYPES`.** Also adds the tag column (tags behave as one more list column).
- `records.js`: reads rows into records, sorts, flags unlisted values.
- `query.js`: parses the search box and matches terms. `filters.js`: Filter panel state and matching.
- `panel.js`: the Filter panel's buttons, boxes, sliders. `dialog.js`: the popup (announces `popupopen` and `popupclose`). `deeplink.js`: popup from the URL. `main.js`: wires it together.
