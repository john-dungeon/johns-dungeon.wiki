A search table uses three files: `_data/tables/TABLE.yml` (settings and columns), `TABLE/_entries.md` (entries; see [Search Table Entries](Search-Table-Entries)), and `_includes/table/templates/TABLE.md` (popup text). A page that houses a search table needs `layout: wiki` and `table: TABLE` in its front matter (see [Pages](Pages)).

## Table Keys
| Keys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :--- | :--- | :--- |
| `search_fields` | `[FIELD]` (defaults to `[description]`) | The entry fields that the search bar reads. |
| `template` (required) | `NAME` | The file in `_includes/table/templates/` (without `.md`) that builds each entry's popup. |
| `noun` | `prose` (defaults to `entries`) | The word in the count line (i.e., "Showing 5 of 20 NOUN") |
| `default_sort` | `KEY` (defaults to the first entry in `columns`) | The column the table is initially sorted by. |
| `default_dir` | `asc` (default)/`desc` | The direction of `default_sort`. |
| `placeholder` | `prose` (defaults to `table_placeholder` in `strings.yml`) | The hint text in the table's search box. |
| `dialog` | `N/A` (default), `statblock` | Adds a style class to the entry popup. |
| `tags` | `[TAG]`/`false` | The tags offered by the Filter panel. `false` hides tags in the panel and entry popup, but search bar still sees them. |
| `auto_tags`<br> &emsp;`- { tag,`<br> &emsp;`field,`<br> &emsp;`equals,`<br> &emsp;`contains,`<br> &emsp;`item,`<br> &emsp;`prefix,`<br> &emsp;`values,`<br> &emsp;`copy }` | `N/A`<br> &emsp;`prose`<br> &emsp;`KEY`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`[LIST]`<br> &emsp;`true` | Assigns tags to an entry if it fulfills given conditions. `copy` copies the field's text in as the tag. |
| `markers`<br> &emsp;`symbol`<br> &emsp;`tag`<br> &emsp;`color_by`<br> &emsp;`label` | `N/A`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`KEY`<br> &emsp;`prose` | Assigns a symbol next to an entry's name if it fulfills given conditions. |
| `limit_default` | `#` (defaults to `500`) | The starting value of the "Results shown" slider. |
| `limit_min` | `#` (defaults to `50`) | The slider's minimum. |
| `limit_max` | `#` (defaults to `1000`) | The slider's maximum. |
| `limit_step` | `#` (defaults to `50`) | The slider's increment size. |
| `columns` (required)<br> &emsp;`- key`<br> &emsp;`label`<br> &emsp;`type`<br> &emsp;&emsp;`list`<br> &emsp;&emsp;`rank`<br> &emsp;&emsp;`number`<br> &emsp;&emsp;`measure`<br> &emsp;`abbreviate`<br> &emsp;`order`<br> &emsp;`blank_as`<br> &emsp;`format`<br> &emsp;`prefix`<br> &emsp;`suffix`<br> &emsp;`unit`<br> &emsp;`zero_label`<br> &emsp;`plain`<br> &emsp;`symbols`<br> &emsp;&emsp;`"VALUE"`<br> &emsp;`labels`<br> &emsp;&emsp;`"VALUE"`<br> &emsp;`in_table`<br> &emsp;`note`<br> &emsp;&emsp;`field`<br> &emsp;&emsp;`format`<br> &emsp;&emsp;`show_if`<br> &emsp;&emsp;`sort`<br> &emsp;`sortable`<br> &emsp;`filter`<br> &emsp;`match`<br> &emsp;`units`<br> &emsp;`slider`<br> &emsp;&emsp;`max`<br> &emsp;&emsp;`min_label`<br> &emsp;&emsp;`max_label`<br> &emsp;`buckets`<br> &emsp;&emsp;`- BUCKET` | `N/A`<br> &emsp;`KEY`<br> &emsp;`prose`<br> &emsp;`text` (default)/`list`/`rank`/`number`/`measure`<br> &emsp;&emsp;`N/A`<br> &emsp;&emsp;`N/A`<br> &emsp;&emsp;`N/A`<br> &emsp;&emsp;`N/A`<br> &emsp;`#`<br> &emsp;`[prose]`/`LIST`<br> &emsp;`prose`<br> &emsp;`cr`/`money`/`weight`/`signed`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`true`/`false` (default)<br> &emsp;`N/A`<br> &emsp;&emsp;`prose`<br> &emsp;`N/A`<br> &emsp;&emsp;`prose`<br> &emsp;`true` (default)/`false`<br> &emsp;`N/A`<br> &emsp;&emsp;`KEY`<br> &emsp;&emsp;`prose` (`%s` is the value)<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`true`/`false` (default)<br> &emsp;`true` (default)/`false`<br> &emsp;`true` (default)/`false`<br> &emsp;`exact`<br> &emsp;`{ UNIT: # }`<br> &emsp;`N/A`<br> &emsp;&emsp;`#`<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`prose`<br> &emsp;`N/A`<br> &emsp;&emsp;`[prose]`/`{ label: prose, up_to: prose }` | The table's columns. See what each sub-key does in the Column Keys section. |

### Column Keys
| Keys | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :--- | :--- | :--- |
| `key` (required) | `KEY` | The entry field this column reads. The first column is always the name column. |
| `label` (required) | `prose` | The column heading. It is also the title of the column's Filter group. |
| `type` | `text` (default)/`list`/`rank`/`number`/`measure` | How the column's values are searched, sorted, and filtered. |
| `text` | `N/A` | Plain text. Search matches any part of the value, and sorting is alphabetical. |
| `list` | `N/A` | Comma-separated values (`a, b, c`), each searched and filtered separately. |
| `rank` | `N/A` | Ordered categories. Searching needs the whole value, and sorting and filter buttons follow `order`. |
| `number` | `N/A` | Numbers. Sorting is by amount, and filtering uses Min/Max boxes or a `slider`. |
| `measure` | `N/A` | Amounts with units, like `10 minutes`. Sorting is by size using `units`, and filtering uses `buckets`. |
| `order` | `[prose]`/`LIST` | The categories the Filter panel offers as buttons, in order, even if no entry uses them. It can be a written list or the name of a list in `lists.yml`. Rank, number, and measure columns also sort by this order. A cell value that isn't listed turns red (unless a number or measure column can read it as an amount). Without `order`, there are no buttons and nothing turns red. A quoted `"..."` marks where amounts go: names before it sort first, names after it sort last. Without it, amounts come after all names. |
| `blank_as` | `prose` | The value a blank entry counts as in search, filters, and sorting. The cell shows its `symbols` entry if it has one, otherwise this value. A blank cell with no `blank_as` shows "—" and is highlighted red as missing (unless the column has `in_table: false`). |
| `abbreviate` | `#` | *Text and list columns only.* Shows the first N letters of each comma-separated part plus a period, with the full name in the hover bubble. |
| `format` | `cr`/`money`/`weight`/`signed` | *Number columns.* Changes how the number is displayed. Sorting and filtering still use the exact number, and text like "Varies" is shown as written. |
| `cr` | `N/A` | `0.125`, `0.25`, and `0.5` display as 1/8, 1/4, and 1/2. |
| `money` | `N/A` | Gold amounts display as GP/SP/CP (`0.5` becomes 5 SP). |
| `weight` | `N/A` | `0.1` and under displays in ounces, and anything else in pounds. |
| `signed` | `N/A` | Adds a sign: +3 or −1. |
| `prefix` | `prose` | Text shown before a number in the cell, for numbers with no `format`. |
| `suffix` | `prose` | Text shown after a number in the cell, for numbers with no `format`. |
| `unit` | `prose` | Shown in the Filter group's heading, e.g. "Cost (GP)". It does not change the cell. |
| `zero_label` | `prose` | A value of exactly `0` displays as this word instead (e.g. "Weightless"). |
| `plain` | `true`/`false` (default) | *List columns.* Hides each item's "(notes)" in the cell. |
| `symbols` | `N/A` | Shows an icon in the cell in place of the value, with the value in the hover bubble. |
| `"VALUE"` | `prose` | The icon shown for that value. Quote `"true"` and `"false"`. |
| `labels` | `N/A` | Replaces a value with friendlier text in the cell and on Filter buttons. |
| `"VALUE"` | `prose` | The text shown for that value. Quote `"true"` and `"false"`. |
| `in_table` | `true` (default)/`false` | `false` hides the column from the table, but it stays searchable and filterable. |
| `note` | `N/A` | *Text columns only.* Adds text from another entry field to the cell. |
| `field` | `KEY` | The entry field to pull the text from. |
| `format` | `prose` (defaults to ` (%s)`) | The wrapper around the text, where `%s` is the field's value. |
| `show_if` | `prose` | Only show the note when the field equals this value (case-insensitive). |
| `sort` | `true`/`false` (default) | Use the note's value when sorting this column. |
| `sortable` | `true` (default)/`false` | `false` makes the heading unclickable for sorting. |
| `filter` | `true` (default)/`false` | `false` skips this column's Filter group. |
| `match` | `exact` | Search needs a whole-value match. `rank` columns already do this by default. |
| `units` | `{ UNIT: # }` | *Measure columns.* Maps each unit word to its size in a base unit, like `{ foot: 1, feet: 1, mile: 5280 }`. Plurals ending in "s" match automatically. |
| `slider` | `N/A` | *Number columns.* Replaces the Min/Max boxes with a double-ended slider. Position 0 is the min label (no lower limit), positions 1 to `max` are numbers, and `max` + 1 is the max label (no upper limit). |
| `max` | `#` | The largest numbered position. |
| `min_label` | `prose` | The label for position 0. Entries whose text equals it count as 0. |
| `max_label` | `prose` | The label for the top position. Entries whose text equals it count as infinity. |
| `buckets` | `N/A` | *Measure columns.* Replaces the `order` buttons with ranges of amounts. List amount buckets from smallest to largest. |
| `- BUCKET` | `[prose]`/`{ label: prose, up_to: prose }` | A plain word matches that exact value. `{ label, up_to }` catches amounts up to that size (using `units`), and `{ label }` alone catches every larger amount. |

## Table Search

## Columns
1. Add the key to the entries that need it.
2. Add a column in the table's `.yml` file (`_data/tables/`).
3. To show it in the popup, add this reader in the template (`_includes/table/templates/`): `{% include table/field.html packed=include.packed key="KEY" %}`.
4. To make its text searchable with the search bar, add the key to `search_fields` in the table's `.yml` file (prose fields only).

## Shared Lists