# Recipes

## Add a setting (world)
1. Create `settings/NAME.md` (copy a placeholder page, [Writing Pages](Writing-Pages)).
2. Add the name to `settings` in `_data/lists.yml`.
3. Use it in `setting:` (items) or `settings:` (monsters, species).

## Add a subclass
1. Make sure `subclasses/CLASS.md` exists (class stub).
2. Create `subclasses/CLASS-NAME.md` with `title`, `parent: CLASS`, `grand_parent: Subclasses`, plus either the placeholder keys or the full keys including `outline`.

## Add a page outline (right panel)
Add `outline:` to the front matter, one quoted title per heading, in order:
```
outline:
  - "Level 3: Blade"
  - "Level 6: Hone"
```
Each title must match its heading text exactly (use the literal `’`). A title with no match shows red in the panel.

## Add a rules page
Create `rules/NAME.md` with `title` and `parent: Rules` (plus `unfinished: true` while empty). The Rules page lists it automatically.

## Add a column to a table
1. Add the key to the entries that need it.
2. Add a column in the table's `.yml` ([Table Settings](Table-Settings)).
3. To show it in the popup, read it in the template: `{% include table/field.html packed=include.packed key="your_key" %}`.
4. To make its text searchable from the sidebar, add the key to `search_fields` (prose fields only).

## Add a new table
1. Create `_data/tables/NAME.yml`, `NAME/_entries.md` (at least one entry), and `_includes/table/templates/TEMPLATE.md` (copy `feat.md`, the simplest; prefix its variables).
2. Create `NAME/index.md` with `title`, `parent: Home`, `has_children: true`, `layout: wiki`, `table: NAME`, `intro`, `quote`. No `nav_order`; Home's link table picks it up.
3. If prose lives outside `description`, add `search_fields`. Sidebar search picks the table up automatically.

## Add a section with plain pages
Create `NAME/index.md` with `title`, `parent: Home`, `has_children: true`, `layout: wiki`, `intro`, `quote`, `catalog: true`.

## Change wording on the site
Edit the string in `_data/strings.yml`. Do not edit wording inside includes or scripts. (Stat block labels like `**CR**` and `**HP**` live in `monster.md` because they are layout.)

## Make an element behave like a link (cursor, sound, glow)
Add its selector to `_data/interactive.yml` ([Effects and Cursor](Effects-and-Cursor)). Nothing else changes.

## Share a data list between Sass and JavaScript
1. Put the list in `_data/NAME.yml`.
2. Sass: assign it in `theme.scss.liquid` with a `th_` variable (no `default:`), print it as a `$variable` beside the other `$theme-...` lines, and use `jsonify` so it becomes a quoted string.
3. JavaScript: add a `window.SITE_NAME` global in `head_custom.html` and read it in the script.

## Add a theme, font, effect, sound, dock button
See [Themes and Fonts](Themes-and-Fonts), [Effects and Cursor](Effects-and-Cursor), [Sound and Text Size](Sound-and-Text-Size), [Dock and Panels](Dock-and-Panels).
