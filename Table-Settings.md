# Table Settings (`_data/tables/NAME.yml`)

A table named `items` uses three files: `_data/tables/items.yml` (settings and columns), `items/_entries.md` (entries, see [Entry Format](Entry-Format)), and `_includes/table/templates/<template>.md` (popup text). The page needs `layout: wiki` and `table: items` ([Writing Pages](Writing-Pages)).

Current tables: `feats`, `items`, `monsters`, `species`, `spells`.

## Table-level keys

- `template` (required), `noun` ("Showing 5 of 20 items"), `default_sort` (column key; default the first), `default_dir` (`asc`/`desc`), `placeholder` (search hint; default in `strings.yml`).
- `search_fields`: which entry fields the **sidebar search** reads ([Site Search](Site-Search)). Default `[description]`. Monsters use `[flavor, traits, actions, bonus_actions, reactions, charged_actions, legendary_actions, regional_effects]`; species use `[description, traits]`. Does not affect the table's own search box.
- `dialog`: optional popup style class `st-dialog--NAME`. Only `statblock` exists.
- `tags`: the tags the Filter panel offers, in order, even if unused. A tag an entry uses that is not listed shows red in its popup and turns its row red. `tags: false` hides tags in the panel and popup (search still understands them).
- `auto_tags`: rules adding a tag automatically (also add the tag to `tags`). Rule keys: `tag`; `field` (comma-separate several; any one firing is enough); `equals` (fire only when equal, case-insensitive; omit to fire whenever the field has a value); `item` (for named-list fields: fire when an item with this title exists).
- `markers`: symbols next to names: `symbol`, `tag` (only entries with this tag), `color_by` (entry field whose value picks the color from `$marker-colors`), `label` (hover text prefix).
- `limit_default` (500), `limit_min` (50), `limit_max` (1000), `limit_step` (50): the results-shown slider. Defaults are in `search-table/main.js`.
- `columns`: below. The first column is always the name.

## Column options

**Core**
- `key` (matches the entry field), `label` (heading).
- `type`: `text` (default; substring search); `list` (`a, b, c`, each searched and filtered separately); `rank` (ordered categories; sorts by `order`; whole-value search); `number` (sorts by amount; Min/Max or slider); `measure` (amounts with units like `10 minutes`; sorts by `units`; filters with `buckets`).
- `abbreviate`: shows the first N letters of each comma-separated part plus a period, full name in the hover bubble. Text and list columns only.
- `order`: the Filter buttons' categories, in order, even if unused. A list, or the name of a list in `lists.yml`. Rank, number, and measure columns also sort by it. An unlisted cell value turns red (unless a number or measure column can read it as an amount). Without `order`, no buttons and nothing flagged. A quoted `"..."` marks where amounts go: names before it sort first, names after it last; without it, amounts come after all names. (`cr` uses `[None, "..."]`; `cost` uses `[None, "...", Varies, Priceless]`.)
- `blank_as`: blank entries count as this value in search, filters, and sorting. The cell shows its `symbols` entry if any, otherwise the value (or "—"). A blank cell with no `blank_as` (and not `in_table: false`) is highlighted red as missing.

**Display**
- `format`: `cr` (`0.5` shows `1/2`), `money` (GP/SP/CP), `weight` (0.1 or less in ounces, others in pounds), `signed` (`+3`, `−1`). Display only; sorting and filters use the exact number. Non-numbers (like "Varies") are shown as written.
- `prefix` and `suffix` for other numbers. `unit` shows in the Filter heading ("Cost (GP)").
- `zero_label`: a value of exactly `0` shows as this word (like `Weightless`).
- `plain: true`: list cells hide "(notes)".
- `symbols` (value to icon) and `labels` (value to friendly text, also used on Filter buttons). Quote `"true"` and `"false"` keys.
- `in_table: false`: searchable and filterable but hidden from the table.
- `note`: adds an entry field to the cell: `field`, `format` (`%s` is the value; default ` (%s)`), `show_if`, `sort: true`. Text columns only.

**Behavior**
- `sortable: false`, `filter: false` (skip its Filter group), `match: exact` (default for `rank`).
- `units`: measure columns, unit word to size, like `{foot: 1, feet: 1, mile: 5280}`. Plurals ending in "s" match automatically.
- `slider`: number columns: `{ max, min_label, max_label }` makes a double-ended slider. Positions: `0` (min label, no lower limit), `1` to `max`, `max+1` (max label, no upper limit). Entries whose text equals a label count as 0 or infinity.
- `buckets`: replaces the `order`-based buttons. A plain word matches that exact value. `{ label, up_to }` catches amounts up to that size (using `units`). `{ label }` with no `up_to` catches every larger amount. List amount buckets smallest to largest.

## Shared lists

`lists.yml` holds lists used by several tables (`order: settings`). To add a world, add its name to `settings` there and create its page in `settings/`. A `settings` value missing from the list shows in red.

## The table's own search box

- Plain words search names. `field:value` searches a column (`classes:wizard`). `"quoted phrase"` keeps words together. `-word` excludes.
- `#tag` or `tag:word` searches tags.
- Numbers accept `cost:>=100`, `cost:<50`, `weight:1-5`, `cr:0.5`. Words in a number column match its text (`cr:none`).
- Filter panel: click once to include, twice to exclude, three times to clear. Tags match all included tags unless "Match any" is ticked.
- This is separate from the sidebar search bar.
