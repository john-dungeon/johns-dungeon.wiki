A search table uses three files: `_data/tables/TABLE.yml` (settings and columns), `TABLE/_entries.md` (entries; see [Search Table Entries](Search-Table-Entries)), and `_includes/table/templates/TABLE.md` (popup text). A page that houses a search table needs `layout: wiki` and `table: TABLE` in its front matter (see [Pages](Pages)).

## Table Keys
| Keys | Values | Description |
| :--- | :--- | :--- |
| `search_fields` | `[FIELD]` (defaults to `[description]`) |  |
| `template` (required) | `prose` |  |
| `noun` | `prose` |  |
| `default_sort` | `KEY` |  |
| `default_dir` | `asc` (default)/`desc` |  |
| `placeholder` | `prose` |  |
| `dialog` | `N/A` (default), `statblock` |  |
| `tags` | `prose` |  |
| `auto_tags`<br> &emsp;`- { tag, CONDITION }` |  |  |
| `markers`<br> &emsp;`symbol`<br> &emsp;`tag`<br> &emsp;`color_by`<br> &emsp;`label` |  |  |
| `limit_default` |  |  |
| `limit_min` |  |  |
| `limit_max` |  |  |
| `limit_step` |  |  |
| `columns` (required)<br> &emsp;`- key`<br> &emsp;`label`<br> &emsp;`type`<br> &emsp;`list`<br> &emsp;`rank`<br> &emsp;`number`<br> &emsp;`measure`<br> &emsp;`abbreviate`<br> &emsp;`order`<br> &emsp;`blank_as`<br> &emsp;`format`<br> &emsp;`prefix`<br> &emsp;`suffix`<br> &emsp;`unit`<br> &emsp;`zero_label`<br> &emsp;`plain`<br> &emsp;`symbols`<br> &emsp;`labels`<br> &emsp;&emsp;`"KEY"`<br> &emsp;`in_table`<br> &emsp;`note`<br> &emsp;`sortable`<br> &emsp;`filter`<br> &emsp;`match`<br> &emsp;`units`<br> &emsp;`slider`<br> &emsp;`buckets` | DELETE LATER`N/A`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`prose`<br> &emsp;`list`<br> &emsp;`rank`<br> &emsp;`number`<br> &emsp;`measure`<br> &emsp;`abbreviate`<br> &emsp;`order`<br> &emsp;`blank_as`<br> &emsp;`format`<br> &emsp;`prefix`<br> &emsp;`suffix`<br> &emsp;`unit`<br> &emsp;`zero_label`<br> &emsp;`plain`<br> &emsp;`symbols`<br> &emsp;`labels`<br> &emsp;&emsp;`"KEY"`<br> &emsp;`in_table`<br> &emsp;`note`<br> &emsp;`sortable`<br> &emsp;`filter`<br> &emsp;`match`<br> &emsp;`units`<br> &emsp;`slider`<br> &emsp;`buckets` |  |

## Table Search

## Columns
1. Add the key to the entries that need it.
2. Add a column in the table's `.yml` file (`_data/tables/`).
3. To show it in the popup, add this reader in the template (`_includes/table/templates/`): `{% include table/field.html packed=include.packed key="KEY" %}`.
4. To make its text searchable with the search bar, add the key to `search_fields` in the table's `.yml` file (prose fields only).

## Shared Lists