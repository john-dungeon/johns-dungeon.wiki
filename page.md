# Pages

## Primary Workflow
text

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