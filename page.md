# Pages

## Workflow
1. Create a `PAGE.md` file in the relevant folder, using the front matter keys (see the Front Matter Keys section below).

## Front Matter Keys
| Key | Value | Description |
| :--- | :--- | :--- |
| `title` | `prose` | The page's title. It shows up on the site tab and can be used as the `parent` and `grand_parent` keys. |
| `parent` | `prose` | The page's parent page, used for backlinks. |
| `grand_parent` | `prose` | The page's grandparent page, used for grouping in catalog tables. |
| `has_children` | `true`/`false` (default) | The page is either a parent page or it isn't. |
| `layout` | `wiki` | Allows the page to be built from the keys below. |
| `tagline` | `prose` | Includes italicized text under the page's title and the first line of the tooltip on its page link. |
| `intro` | `prose` | Includes a paragraph under the page's title and tagline. |
| `summary` | `prose` | Includes text that appears under the tagline in the page link's tooltip. |
| `catalog`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br> &emsp;`grand_parent`<br> &emsp;`group_by`<br> &emsp;`columns`<br> &emsp;`max_columns` | `N/A`<br> &emsp;`prose`<br> &emsp;`parent`<br> &emsp;`#`<br> &emsp;`#` | Includes a catalog table of child pages, grouped by `parent` if configured (`grand_parent` must also be configured for this function). |
| `table` | `prose` | Includes a search table with entries from a corresponding `_entries.md` file. |
| `quote` | `prose` | Includes an italicized blockquote at the bottom of the page. |
| `outline`<br> &emsp;`- ` | `N/A`<br> &emsp;`"HEADING"` | Includes an outline sidebar made of heading titles. |
| `unfinished` | `true`/`false` | Overrides the page with `404.md`. |
| `nav_exclude` | `true`/`false` | Excludes the page from the navigation sidebar. |
| `search_exclude` | `true`/`false` | Excludes the page from the searchbar. |
| `redirect_url` | `URL` | Redirects to a certain page upon entering the page. |
| `nav_order` | `#` | Orders the page on the navigation sidebar. |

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

## Add a section with plain pages
Create `NAME/index.md` with `title`, `parent: Home`, `has_children: true`, `layout: wiki`, `intro`, `quote`, `catalog: true`.