# John's Dungeon: Maintainer Wiki

This wiki explains how to add content to and look after the [John's Dungeon](https://john-dungeon.github.io/johns-dungeon/) site. The site is a Jekyll site on GitHub Pages using the Just the Docs theme (`just-the-docs/just-the-docs@v0.12.0`, pinned in `_config.yml`).

Almost everything in the repository is one of three things:

- **Content**: Markdown pages and `_entries.md` lists. You edit these most.
- **Settings**: files in `_data/` and `_sass/custom/_settings.scss`. You edit these sometimes.
- **Machinery**: `_includes/`, `_layouts/`, `assets/js/`, `_sass/custom/`. You rarely touch these.

## I want to...

| Goal | Go to |
|---|---|
| Add an item, spell, species, monster, or feat | [Recipes](Recipes) then [Entry Format](Entry-Format) |
| Add or finish a page, subclass, setting, or rules page | [Recipes](Recipes) then [Writing Pages](Writing-Pages) |
| Find which file controls something | [Where Do I Edit](Where-Do-I-Edit) |
| Know what fields an entry can have | [Fields by Table](Fields-by-Table) |
| Change a table's columns, filters, or tags | [Table Settings](Table-Settings) |
| Add a theme, font, effect, or sound | [Themes and Fonts](Themes-and-Fonts), [Effects and Cursor](Effects-and-Cursor), [Sound and Text Size](Sound-and-Text-Size) |
| Fix something that broke | [Getting Started](Getting-Started) and [Gotchas](Gotchas) |
| Understand how the code fits together | [Design Rules](Design-Rules), [Project Map](Project-Map), [How Tables Work](How-Tables-Work) |

## The three questions to ask before any change

1. Is there already a setting for this? ([Where Do I Edit](Where-Do-I-Edit) is a lookup table.)
2. Is there already a rule I can extend instead of adding a new one? ([Design Rules](Design-Rules).)
3. Will it still work when someone else adds the next entry, page, or theme without reading this wiki? If not, make it a rule, not a patch.

## Keeping this wiki healthy

- Each fact lives on **one** page. Link to it instead of copying it.
- When you change how the site works, update the one page that owns that fact, not a giant file.
- The wiki is a separate git repository (`johns-dungeon.wiki.git`). It is not part of the Pages build, so Liquid examples (`{% ... %}`) can be written plainly here.
