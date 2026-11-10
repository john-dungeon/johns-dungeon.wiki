# Recipes

Step-by-step jobs. Each links to the page that holds the details.

## Add an item, spell, species, monster, or feat
1. Open the table's `_entries.md`.
2. Add a line `---` after the last entry, then the new entry's fields ([Fields by Table](Fields-by-Table)). Copy a similar entry as a starting point.
3. Use only listed values for `order`ed columns (category, rarity, school, settings...). Unlisted values show in red; add a genuinely new value to the column's `order` (or `lists.yml`).
4. Use only tags from the table's `tags` list. Do not type auto-tags.
5. If a field is appended to other text (`condition`, `note_rarity`), start it with its own punctuation ([Entry Format](Entry-Format)).
6. Commit, wait for the build, hard refresh, open the entry's popup and check it. It should also be findable in the sidebar search.

## Add a summon
A normal monster entry with `cr: None`. Leave out `settings` unless it belongs to a world. Write `saves` as usual (each shows `+ PB`) and type attack bonuses and DCs in terms of PB or the summoner's modifiers. See [Fields by Table](Fields-by-Table).

## Add a tag
Add it to `tags` in the table's `.yml`. If it should be added automatically, add an `auto_tags` rule too ([Table Settings](Table-Settings)).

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

## Add a creature type, size, or other shared category value
Add it to the right list in `lists.yml` (`creature_types`, `sizes`) or to the column's `order`. If it needs a plural that is not "+s", add it to `plurals.yml`.

## Add a column to a table
1. Add the key to the entries that need it.
2. Add a column in the table's `.yml` ([Table Settings](Table-Settings)).
3. To show it in the popup, read it in the template: `{% include table/field.html packed=include.packed key="your_key" %}`.
4. To make its text searchable from the sidebar, add the key to `search_fields` (prose fields only).

## Add a new section to monster stat blocks (like Charged Actions)
1. Add `key|Heading` to `ms_section_defs` in `_includes/table/templates/monster.md`, in display position.
2. In entries, use a named list under that key. `intro_KEY` and `outro_KEY` already work; neither is italicized for you.
3. Add the key to `search_fields` in `monsters.yml`.
4. For an automatic tag, add an `auto_tags` rule and the tag to `tags`.
5. If it should also grant lair XP (like `regional_effects`), add its key to the lair check in the CR block of `monster.md`.
6. If it is homebrew, explain it in a dropdown in `monsters/index.md`.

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
