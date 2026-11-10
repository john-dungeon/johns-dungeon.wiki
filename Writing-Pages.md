# Writing Pages

## Front matter keys

- `title`: required. For sections and pages, `parent` is the exact title of the section page. For subclasses, `parent` is the class and `grand_parent` is `Subclasses`.
- `has_children: true`: on section pages and class stubs.
- `layout: wiki`: builds the page from the keys below. Without it, the page is a normal Just the Docs page (Home does this).
- `tagline`: italic line under the title; also the first line of the page's tooltip in link tables. `summary`: the rest of that tooltip. A page with only a `summary` shows just that.
- `intro`: the paragraph under the title.
- `catalog`: a link table. `catalog: true` lists every page whose `parent` is this page's title. Or give a map of `grand_parent`, `group_by` (a front matter key), `columns` (minimum, default 3), `max_columns` (default 5). The table picks whichever column count between the two leaves the fewest empty cells.
- `table`: a search table, by name (a file in `_data/tables/`).
- `quote`: the closing quote, without outer quotation marks.
- `outline`: a list of heading titles. The page gets a right-hand panel linking to each matching heading. Each title must match the heading text exactly, including curly apostrophes: type `’` itself in both places (a straight `'` becomes an entity in the heading and will not match). A title with no matching heading shows in red with a tooltip.
- `unfinished: true`: shows the "not constructed yet" message and Back link. Leave the body empty.
- `nav_exclude`, `search_exclude`, `redirect_url`: Just the Docs and class stub settings. `nav_exclude: true` also hides a page from link tables. `search_exclude: true` keeps a page (or a table page's entries) out of the search bar.
- `nav_order`: only Home uses it. Sections sort alphabetically (`nav_sort: case_insensitive`).

A value cannot contain a colon followed by a space, or a space followed by `#`. Wrap it in single quotes if it does.

**Wiki layout order:** title, tagline, intro, page body, link table, search table, divider, quote. Back links are automatic (to `grand_parent`, else `parent`, else Home). Never write one by hand. `[[links]]` in the page body are converted too.

## Placeholder pages

An unfinished page is only front matter plus `unfinished: true`, with a `summary` (and, for subclasses, `tagline: Placeholder`) so its link-table tooltip reads well:

```
---
title: Chayu
parent: Settings
summary: asian medieval fantasy with ambiguous technology level
unfinished: true
---
```

When you write it for real: delete `unfinished`, add `layout: wiki`, a proper `tagline` and `summary`, and a `quote`.

## Subclass pages

A finished subclass (see `monk-storm.md`, `monk-blade.md`, `monk-backwater-inn.md`) has `title`, `parent` (the class), `grand_parent: Subclasses`, `layout: wiki`, `tagline`, `summary`, `quote`, and an `outline` listing its feature headings. The body is an intro paragraph, then one `## Level N: Feature Name` heading per feature level, with run-in features written as `***Feature Name.*** text`. Headings are bold automatically.

## Class stubs

`subclasses/CLASS.md` exists for each class (Artificer, Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard) with `title`, `parent: Subclasses`, `has_children: true`, `redirect_url: /subclasses/`, `search_exclude: true`, and no body. They only give the sidebar its class folders; visiting one redirects to the Subclasses page. The Subclasses page groups its link table by each page's `parent`, so a subclass appears under its class automatically.

## Text rules

Everything passes through `text.html`, so these work everywhere:

- Markdown: `*italic*`, `**bold**`, lists. `<br>` makes a line break (use it in tooltips and stat blocks; in other popups a trailing `\` also works; a stray `\` means use `\\` or `<br>`).
- Links: `[[Name]]`, `[[Name|label]]`, `[[table:Name]]`, `[[table:Name|label]]`. They open that entry's popup. `table` defaults to the page's own table (inside a popup, the table that popup belongs to). Names are matched by slug, so `Surgeon's Tools` and `Surgeon’s Tools` point at the same entry. Links work across tables: `[[items:Mech Frame]]` in a monster entry opens the item.
- Applies to `intro`, `tagline`, quotes, tooltips, footer text, text cells, popups, and the text the search bar indexes for table entries. It does **not** apply to attributes (search hint, aria labels), number cells, or script wording.
- **Headings are bold automatically.** Never write `**` in a heading.
- **Quotes:** `{% include quote.html text="..." %}`, without outer quotation marks.
- **Tooltips:** `{% include tooltip.html text="..." %}` prints a full `data-tooltip="..."` attribute. `tooltips.js` keeps only safe tags (`em`, `i`, `strong`, `b`, `code`, `sup`, `sub`, `del`, `s`, `u`, `a`, `br`); anything else is dropped but its text stays.
- **Italic blocks:** `{: .italic }` on the line after the text. Other classes: `.indent`, `.catalog` (plain table), `.headless` (hide the header row).
- **Dropdowns:** raw HTML with Kramdown attributes, with a blank line after `</summary>` and before each `<details>`:

```
<details markdown="1">
<summary markdown="span">**Title**</summary>

Body text
</details>
```

## Content conventions

- Rules text follows the 2024 (5.5e) style: Capitalized terms (Magic action, Bonus Action, Bloodied, Prone, Emanation), "Hit Points", "Proficiency Bonus". Monsters follow the 2025 Monster Manual.
- Run-in headings: `***Feature.***` (bold italic). Sub-headings inside a feature: `**Name.**`.
- Quiet side rules: a blockquote of italics, opening with `*The following rule isn't often relevant, but may be important when it is.*`, then `> ***Name.*** *text*`.
- Tables inside descriptions end with `{: .catalog }`.
