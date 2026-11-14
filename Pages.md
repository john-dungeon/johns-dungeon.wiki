# Workflow
1. Create a `PAGE.md` file in the relevant folder, using the front matter keys (see the Front Matter Keys section below).
2. Depending on the type of page, do the following:
   - Index: In the `index.md` file, set `parent: Home`, `has_children: true`, `layout: wiki`, `intro: FLAVOR_TEXT`, `quote: `QUOTE_TEXT`, and `catalog: true`.
   - Rule: Nothing else is needed.
   - Setting: Add the name to `settings` in `_data/lists.yml`.
   - Subclass: In the `subclasses/SUBCLASS.md` file, set `parent: CLASS` and `grand_parent: Subclasses`.
3. If necessary, configure an outline sidebar. First, include `outline` in the front matter, then list the heading titles in their exact text. An example is shown below.

```
outline:
  - "Heading 1"
  - "Heading 2"
```

# Front Matter Keys
| Keys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Values&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :--- | :--- | :--- |
| `title` | `prose` | The page's title. It shows up on the site tab and can be used as the `parent` and `grand_parent` keys. |
| `parent` | `prose` | The page's parent page, used for backlinks. |
| `grand_parent` | `prose` | The page's grandparent page, used for grouping in catalog tables. |
| `has_children` | `true`/`false` (default) | The page is either a parent page or it isn't. |
| `layout` | `wiki` | Allows the page to be built from the keys below. |
| `tagline` | `prose` | Includes italicized text under the page's title and the first line of the tooltip on its page link. |
| `intro` | `prose` | Includes a paragraph under the page's title and tagline. |
| `summary` | `prose` | Includes text that appears under the tagline in the page link's tooltip. |
| `catalog`<br> &emsp;`grand_parent`<br> &emsp;`group_by`<br> &emsp;`columns`<br> &emsp;`max_columns` | `N/A`<br> &emsp;`prose`<br> &emsp;`parent`<br> &emsp;`#`<br> &emsp;`#` | Includes a catalog table of child pages, grouped by `parent` if configured (`grand_parent` must also be configured for this function). |
| `table` | `prose` | Includes a search table with entries from a corresponding `_entries.md` file. |
| `quote` | `prose` | Includes an italicized blockquote at the bottom of the page. |
| `outline`<br> &emsp;`- ` | `N/A`<br> &emsp;`"HEADING"` | Includes an outline sidebar made of heading titles. |
| `unfinished` | `true`/`false` | Overrides the page with `404.md`. |
| `nav_exclude` | `true`/`false` | Excludes the page from the navigation sidebar. |
| `search_exclude` | `true`/`false` | Excludes the page from the searchbar. |
| `redirect_url` | `URL` | Redirects to a certain page upon entering the page. |
| `nav_order` | `#` | Orders the page on the navigation sidebar. |

# Rules
- Markdown: `*TEXT*` (italic); `**TEXT**` (bold); `<br>`, `\`, or `\\` (line break).
- Links: `[[NAME]]`, `[[NAME|DISPLAY_NAME]]`, `[[TABLE_NAME:NAME]]`, `[[TABLE_NAME:NAME|DISPLAY_NAME]]`.
- Headings are bold automatically, so don't use bold Markdown in a heading.

## Classes
Include a class after a block of text to modify it. An example is shown below.

```
This text will be rendered as italicized text.
{: .italic }
```

| Class | Description |
| --- | :--- |
| `{: .catalog }` | Gives a table special formatting, including zebra striping and invisible borders. |
| `{: .headless }` | Hides the heading of a table. |
| `{: .indent }` | Indents a block of text. |
| `{: .italic }` | Italicizes a block of text. |

## Dropdown Text
Clicking a dropdown title shows/hides body text. An example is shown below.

```
<details markdown="1">
<summary markdown="span">**TITLE**</summary>

BODY_TEXT
</details>
```