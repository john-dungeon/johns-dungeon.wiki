A search table uses three files: `_data/tables/TABLE.yml` (settings and columns), `TABLE/_entries.md` (entries; see [Search Table Entries](Search-Table-Entries)), and `_includes/table/templates/TABLE.md` (popup text). A page that houses a search table needs `layout: wiki` and `table: TABLE` in its front matter (see [Pages](Pages)).

## Table Keys
| Keys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :--- | :--- | :--- |
| `search_fields` | `[FIELD]` (defaults to `[description]`) | The entry fields that the search bar reads. |
| `template` (required) | `NAME` | The file in `_includes/table/templates/` (without `.md`) that builds each entry's popup. |
| `noun` | `prose` (defaults to `entries`) | The word in the count line (i.e., "Showing 5 of 20 NOUN") |
| `default_sort` | `KEY` (defaults to the first column) | The column the table is initially sorted by. |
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
| `columns` (required)<br> &emsp;`- key`<br> &emsp;`label`<br> &emsp;`type`<br> &emsp;&emsp;`list`<br> &emsp;&emsp;`rank`<br> &emsp;&emsp;`number`<br> &emsp;&emsp;`measure`<br> &emsp;`abbreviate`<br> &emsp;`order`<br> &emsp;`blank_as`<br> &emsp;`format`<br> &emsp;`prefix`<br> &emsp;`suffix`<br> &emsp;`unit`<br> &emsp;`zero_label`<br> &emsp;`plain`<br> &emsp;`symbols`<br> &emsp;&emsp;`"VALUE"`<br> &emsp;`labels`<br> &emsp;&emsp;`"VALUE"`<br> &emsp;`in_table`<br> &emsp;`note`<br> &emsp;&emsp;`field`<br> &emsp;&emsp;`format`<br> &emsp;&emsp;`show_if`<br> &emsp;&emsp;`sort`<br> &emsp;`sortable`<br> &emsp;`filter`<br> &emsp;`match`<br> &emsp;`units`<br> &emsp;`slider`<br> &emsp;&emsp;`max`<br> &emsp;&emsp;`min_label`<br> &emsp;&emsp;`max_label`<br> &emsp;`buckets`<br> &emsp;&emsp;`- BUCKET` | `N/A`<br> &emsp;`KEY`<br> &emsp;`prose`<br> &emsp;`text` (default)/`list`/`rank`/`number`/`measure`<br> &emsp;&emsp;`N/A`<br> &emsp;&emsp;`N/A`<br> &emsp;&emsp;`N/A`<br> &emsp;&emsp;`N/A`<br> &emsp;`#`<br> &emsp;`[VALUE]`/`LIST`<br> &emsp;`prose`<br> &emsp;`cr`/`money`/`weight`/`signed`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`true`/`false` (default)<br> &emsp;`N/A`<br> &emsp;&emsp;`prose`<br> &emsp;`N/A`<br> &emsp;&emsp;`prose`<br> &emsp;`true` (default)/`false`<br> &emsp;`N/A`<br> &emsp;&emsp;`KEY`<br> &emsp;&emsp;`prose` (`%s` is the value)<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`true`/`false` (default)<br> &emsp;`true` (default)/`false`<br> &emsp;`true` (default)/`false`<br> &emsp;`exact`<br> &emsp;`{ UNIT: # }`<br> &emsp;`N/A`<br> &emsp;&emsp;`#`<br> &emsp;&emsp;`prose`<br> &emsp;&emsp;`prose`<br> &emsp;`N/A`<br> &emsp;&emsp;`[WORD]`/`{ label: PROSE, up_to: PROSE }`/`{ label: PROSE }` | The table's columns. See what each sub-key does in the Table Keys section. |

## Table Search

## Columns
1. Add the key to the entries that need it.
2. Add a column in the table's `.yml` file (`_data/tables/`).
3. To show it in the popup, add this reader in the template (`_includes/table/templates/`): `{% include table/field.html packed=include.packed key="KEY" %}`.
4. To make its text searchable with the search bar, add the key to `search_fields` in the table's `.yml` file (prose fields only).

## Shared Lists