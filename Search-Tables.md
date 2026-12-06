A search table uses three files: `_data/tables/TABLE.yml` (settings and columns), `TABLE/_entries.md` (entries; see [Search Table Entries](Search-Table-Entries)), and `_includes/table/templates/TABLE.md` (popup text). A page that houses a search table needs `layout: wiki` and `table: TABLE` in its front matter (see [Pages](Pages)).

## Table Keys
| Keys | Values | Description |
| :--- | :--- | :--- |
| `search_fields` | `[FIELD]` (defaults to `[description]`) | The entry fields that the search bar reads. |
| `template` (required) | `NAME` | The file in `_includes/table/templates/` (without `.md`) that builds each entry's popup. |
| `noun` | `prose` (defaults to `entries`) | The word in the count line (i.e., "Showing 5 of 20 NOUN") |
| `default_sort` | `KEY` (defaults to the first entry in `columns`) | The column the table is initially sorted by. |
| `default_dir` | `asc` (default)/`desc` | The direction of `default_sort`. |
| `placeholder` | `prose` (defaults to `table_placeholder` in `strings.yml`) | The hint text in the table's search box. |
| `dialog` | `—` (default), `statblock` | Adds a style class to the entry popup. |
| `tags` | `[TAG]`/`false` | The tags offered by the filter panel. `false` hides tags in the panel and entry popup, but search bar still sees them. |
| `auto_tags`<br> &emsp;`- { tag,`<br> &emsp;`field,`<br> &emsp;`equals,`<br> &emsp;`contains,`<br> &emsp;`item,`<br> &emsp;`prefix,`<br> &emsp;`values,`<br> &emsp;`ignore,`<br> &emsp;`parens }` | `—`<br> &emsp;`prose`<br> &emsp;`KEY`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`true`/`false` (default) | Assigns tags to an entry if it fulfills given conditions. `parens` copies the text inside parentheses, instead of the whole field. |
| `value_lists`<br> &emsp;`- VALUE_LIST` | `—`<br> &emsp;`FIELD` or `{ field: FIELD, parens: true/false` (default) `}` | Builds a list from the table's own entries. The left side is the list's name, and the right side is an entry field. The list holds every different value that field has across all entries, sorted alphabetically. |
| `markers`<br> &emsp;`symbol`<br> &emsp;`tag`<br> &emsp;`color`<br> &emsp;`color_by`<br> &emsp;`label` | `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`COLOR_TOKEN`<br> &emsp;`KEY`<br> &emsp;`prose` | Assigns a symbol next to an entry's name if it fulfills given conditions. Configure color tokens in `_sass/custom/_settings.scss`. |
| `limit_default` | `#` (defaults to `500`) | The starting value of the "Results shown" slider. |
| `limit_min` | `#` (defaults to `50`) | The slider's minimum. |
| `limit_max` | `#` (defaults to `1000`) | The slider's maximum. |
| `limit_step` | `#` (defaults to `50`) | The slider's increment size. |
| `columns` (required)<br> &emsp;`- key`<br> &emsp;`label`<br> &emsp;`type`<br> &emsp;`abbreviate`<br> &emsp;`order`<br> &emsp;`subs`<br> &emsp;`subs_from`<br> &emsp;`derive`<br> &emsp;&emsp;`fallback`<br> &emsp;&emsp;`rules`<br> &emsp;&emsp;&emsp;`- RULE`<br> &emsp;`blank_as`<br> &emsp;`format`<br> &emsp;`prefix`<br> &emsp;`suffix`<br> &emsp;`unit`<br> &emsp;`zero_label`<br> &emsp;`plain`<br> &emsp;`symbols`<br> &emsp;&emsp;`"VALUE"`<br> &emsp;`labels`<br> &emsp;&emsp;`"VALUE"`<br> &emsp;`in_table`<br> &emsp;`note`<br> &emsp;&emsp;`field`<br> &emsp;&emsp;`ref`<br> &emsp;&emsp;`format`<br> &emsp;&emsp;`show_if`<br> &emsp;&emsp;`sort`<br> &emsp;`sortable`<br> &emsp;`filter`<br> &emsp;`match`<br> &emsp;`units`<br> &emsp;`slider`<br> &emsp;&emsp;`max`<br> &emsp;&emsp;`min_label`<br> &emsp;&emsp;`max_label`<br> &emsp;`buckets`<br> &emsp;&emsp;`- BUCKET` | `—`<br> &emsp;`KEY`<br> &emsp;`prose`<br> &emsp;`text` (default)/`list`/`rank`/`number`/`measure`<br> &emsp;`#`<br> &emsp;`[prose]`/`LIST`<br> &emsp;`{ CATEGORY: prose }`<br> &emsp;`prose`<br> &emsp;`—`<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`—`<br> &emsp;&emsp;&emsp;`{ value: prose, field: prose, equals: prose, sub: prose }`<br> &emsp;`prose`<br> &emsp;`cr`/`money`/`weight`/`signed`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`true`/`false` (default)<br> &emsp;`—`<br> &emsp;&emsp;`prose`<br> &emsp;`—`<br> &emsp;&emsp;`prose`<br> &emsp;`true` (default)/`false`<br> &emsp;`—`<br> &emsp;&emsp;`KEY`<br> &emsp;&emsp;`true`/`false` (default)<br> &emsp;&emsp;`prose` (defaults to ` %s`)<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`true`/`false` (default)<br> &emsp;`true` (default)/`false`<br> &emsp;`true` (default)/`false`<br> &emsp;`exact`<br> &emsp;`{ UNIT: # }`<br> &emsp;`—`<br> &emsp;&emsp;`#`<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`prose`<br> &emsp;`—`<br> &emsp;&emsp;`[prose]`/`{ label: prose, up_to/includes: prose }` | The table's columns. See what each sub-key does in the Column Keys section. |

### Column Keys
| Keys | Values | Description |
| :--- | :--- | :--- |
| `key` (required) | `KEY` | The entry field this column reads. |
| `label` (required) | `prose` | The column heading and the title of the column's filter group. |
| `type` | `text` (default)/`list`/`rank`/`number`/`measure` | How the column's values are searched, sorted, and filtered. `text` is for plain text that sorts alphabetically, `list` is for a list of individual values, `rank` is for ordered categories, `number` is for number values, and `measure` is for number values with units that sort by those units. |
| `order` | `[prose]`/`LIST` | The categories the filter panel offers as buttons. `rank`, `number`, and `measure` type columns sort by this order. |
| `subs` | `{ CATEGORY: prose }` | Gives a choice a dropdown of subchoices. The left side is a category from the column's order, and the right side is the name of the list that supplies its subchoices. |
| `subs_from` | `prose` | Gives a group of choices separate dropdowns of subchoices. Each item is placed under the parent choice it names. Use it with `value_lists` and `parens` to build the list from Parent (Child) text in the entries. Unlike `subs`, each choice can have its own subchoices. |
| `derive` | `—` | Makes the column's value computed from the entry's other fields, instead of read from a field named after the column. |
| `fallback` | `prose` | If exactly one is met, the cell gets that rule's value. If none is met, the cell gets the fallback. If two or more are met, they contradict each other, so the cell is marked missing. |
| `rules` | `—` | The list of rules checked for each entry |
| `- RULE` | `{ value: prose, field: prose, equals: prose, sub: prose }` | `value` is the text the cell gets when the rule is met. `field` is the entry field the rule checks. `equals` means the field's whole value must match this text. Leave equals out and the rule is met whenever the field isn't blank. `sub` is optional and names another entry field whose value becomes a subchoice of the cell's value. The subchoice is shown as written, so if that field holds `id`s, the dropdown shows `id`s. |
| `blank_as` | `prose` | The value a blank entry counts as in search, filters, and sorting. A blank cell with no `blank_as` shows `—` and is marked as missing. |
| `abbreviate` | `#` | For `text` and `list` type columns only. Shows the first `#` letters of each listed value, with the full name in the hoverable tooltip. |
| `format` | `cr`/`money`/`weight`/`signed` | Changes how a number value is displayed. `cr` displays numbers as fractions, `money` converts numbers into money based on a GP standard (`1` = `1 GP`), `weight` displays numbers as `lb.` or `oz.` (for values of `0.1` or below), and `signed` adds a `+` or `-` in front of the number. |
| `prefix` | `prose` | The text shown before a number in the cell, for numbers with no `format`. |
| `suffix` | `prose` | The text shown after a number in the cell, for numbers with no `format`. |
| `unit` | `prose` | The units shown in the filter group's heading (i.e., `Cost (GP)`). |
| `zero_label` | `prose` | Replaces a value of `0` with this value. |
| `plain` | `true`/`false` (default) | For `list` type columns only. If an entry has notes, it can be hidden in the table cell. |
| `symbols` | `—` | Shows an icon in the cell in place of the value, with the value in a hoverable tooltip. |
| `"VALUE"` | `prose` | The icon shown for that value. |
| `labels` | `—` | Replaces a value with text in the cell and on filter buttons. |
| `"VALUE"` | `prose` | The text shown for that value. |
| `in_table` | `true` (default)/`false` | `false` hides the column from the table, but it stays searchable and filterable. |
| `note` | `—` | For `text` type columns only. Adds text from another entry field to the cell. |
| `field` | `KEY` | The entry field to pull the text from. |
| `ref` | `true`/`false` (default) | `true` means the `field` holds the `id` of another entry, and the note shows that entry's name instead. If no entry has that `id`, the `id` is shown as written. |
| `format` | `prose` (defaults to ` (%s)`) | The wrapper around the text, where `%s` is the field's value. |
| `show_if` | `prose` | Only show the note when the field equals this value. |
| `sort` | `true`/`false` (default) | Use the note's value when sorting this column. |
| `sortable` | `true` (default)/`false` | `false` makes the heading unclickable for sorting. |
| `filter` | `true` (default)/`false` | `false` skips this column's Filter group. |
| `match` | `exact` | Search needs a whole-value match. `rank` columns already do this by default. |
| `units` | `{ UNIT: # }` | For `measure` type columns only. Maps each unit word to its size in a base unit, like `{ foot: 1, feet: 1, mile: 5280 }`. Plurals ending in "-s" match automatically. |
| `slider` | `—` | For `number` type columns only. Replaces the "Min/Max" boxes with a double-ended slider. Position 0 is the `min_label`, positions 1 to `max` are numbers, and `max + 1` is the `max label`. |
| `max` | `#` | The largest numbered position. |
| `min_label` | `prose` | The label for position 0. Entries whose text equals it count as 0. |
| `max_label` | `prose` | The label for the top position. Entries whose text equals it count as infinity. |
| `buckets` | `—` | For `measure` type columns only. Replaces the `order` buttons with ranges of amounts. List amount buckets from smallest to largest. |
| `- BUCKET` | `[prose]`/`{ label: prose, up_to/includes: prose }` | A plain word matches that exact value. `{ label, up_to }` catches amounts up to that size (using `units`), `{ label, includes }` catches amounts equal to that value, and `{ label }` alone catches every larger amount. |

## Table Search
A search table's search bar has multiple methods to search:
- Plain words.
- `field:value` (i.e., `classes:wizard`) searches a column.
- `"quoted phrase"` keeps words together.
- `-word` excludes.
- `#tag` or `tag:word` searches for tags.
- Numbers accept `cost:>=#`, `cost:<#`, `weight:#-#`, `cr:#`, etc. Words in a number column match its text (i.e., `cr:none`).

This is separate from the sidebar search bar.

## Columns
1. Add the key to the entries that need it.
2. Add a column in the table's `.yml` file (`_data/tables/`).
3. To show it in the popup, add this reader in the template (`_includes/table/templates/`): `{% include table/field.html packed=include.packed key="KEY" %}`.
4. To make its text searchable with the search bar, add the key to `search_fields` in the table's `.yml` file (prose fields only).