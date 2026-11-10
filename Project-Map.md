# Project Map

## Root
- `_config.yml`: site settings (see [Getting Started](Getting-Started)).
- `index.md`: Home. A normal Just the Docs page (no `layout: wiki`) with a link table of the sections and a closing quote.
- `404.md`: the error page (`title: ???`, `unfinished: true`, hidden from nav and search).
- `README.md`: the repository's front page, with the link to the live site.
- `zzzz-search-data.json`: the site search index. Lives at the repo root on purpose ([Site Search](Site-Search)).
- `assets/js/zzzz-search-data.json`: a three-line stub that replaces the theme's copy of the index. **Never delete it.**
- `assets/PERSONAL-NOTES.md`: the author's worldbuilding notes (excluded from the site).

## Data (`_data/`)
- `strings.yml`: all site wording that is not page content.
- `themes.yml`: themes, fonts, background, cursor, sounds, music, effects.
- `lists.yml`: lists shared by table columns (`settings`, `creature_types`, `sizes`).
- `audio.yml`: sound defaults, volumes, effect sets, playlists.
- `gate.yml`: the entrance screen.
- `session.yml`: how long the site must be closed before a visit ends, and what is forgotten.
- `text_size.yml`: lowest size, highest size, and step of the Size buttons.
- `interactive.yml`: CSS selectors that count as "clickable".
- `challenge.yml`: Challenge Rating to XP and Proficiency Bonus. Fractions are decimals. **Row order matters** (lair XP uses the next row).
- `plurals.yml`: irregular plurals for Swarm stat blocks (`fey`, `monstrosity`, `undead`; anything unlisted gets an "s").
- `tables/`: one settings file per search table: `feats`, `items`, `monsters`, `species`, `spells`.

## Styling
- `_sass/color_schemes/`: one colors-only file per theme (`dungeon.scss`, `parchment.scss`). Just the Docs' own `dark` and `light` need none.
- `assets/css/just-the-docs-ID.scss`: one 3-line stub per theme (`light`, `dark`, `dungeon`, `parchment`). `just-the-docs-default.scss` is loaded by every page first and builds the `color_scheme` theme. **Never delete it.**
- `_sass/custom/`: all custom CSS, loaded in this order by `custom.scss` (import each file once):
  - `_settings`: every adjustable visual value, each with `!default`.
  - `_helpers`: derived variables, the `$panels` map, and the mixins (`outlined`, `outlined-button`, `muted`, `fit-table`, `accent-on-hover`, `parallax-layer`, `vignette-picture`, `toc-fits`, `panel-fits`, `panel-in-place`, `panel-under-main`) plus `css-max`.
  - `_theme`: fonts, heading weight and size, body size variable, theme cross-fade.
  - `_base`: links, scrollbar color, `.indent`, `.italic`, animation speed variable.
  - `_tables`: flat striped tables (`.catalog`, `.headless`).
  - `_search-table`: search tables, filter panel, popup.
  - `_statblock`: the monster popup.
  - `_panels`: left and right side panels and their buttons.
  - `_search-bar`: widens the theme's search box to the panel width.
  - `_tooltip`, `_dropdown`, `_checkbox`, `_dock`: hover bubble, `<details>`, checkboxes, dock.
  - `_background`, `_cursor`, `_scrollbar`, `_effects`, `_gate`.
- `assets/fonts/`, `assets/images/` (backgrounds, `cursors/`, `entrance.webp`), `assets/audio/` (plus `music/`), `assets/favicon.webp`. Paths are set in `themes.yml`, `audio.yml`, `gate.yml`.

## Layout and reusable HTML (`_layouts/`, `_includes/`)
- `_layouts/wiki.html`: the page layout ([Writing Pages](Writing-Pages)).
- `text.html` (universal text formatter), `links.html` (`[[links]]`), `quote.html`, `tooltip.html`.
- `catalog.html`: link tables. `search-table.html`: search tables. `backlink.html`: automatic "Back to..." link.
- `components/sidebar.html`: replaces the theme's sidebar. `panel.html`, `panel-toggles.html`, `outline.html`: panels ([Dock and Panels](Dock-and-Panels)).
- `gate.html`: entrance screen.
- `head_custom.html`, `footer_custom.html`, `nav_footer_custom.html`: theme hook points. `head_custom` loads every script, hands data to them, adds `has-right` to `<html>` when the page has an outline, and adds the redirect for class stubs. `footer_custom` holds the "unfinished" quote, back link, dock, and entrance screen. `nav_footer_custom` is the left panel's footer line.
- `theme.scss.liquid`: builds one theme's stylesheet (fonts, Sass variables, color scheme).
- `table/`: helpers for `search-table.html` and the search index:
  - `parse-entry` (entry text to packed fields), `split-entries`, `field` (reads one field), `value`, `cell`, `format` (`money`, `weight`, `cr`, `signed`, or prefix/suffix).
  - `list`, `join-words`, `plural`, `named-list`, `item-name`, `tags` (including `auto_tags`), `marker`.
  - `templates/`: `item`, `species`, `spell`, `monster`, `feat` (how fields become popup text).

## Scripts (`assets/js/`)
- `session.js`: runs first in the head. Decides new visit, forgets old choices, decides if the entrance screen shows.
- `theme-switcher.js`: remembers the theme, swaps its stylesheet, preloads fonts, sets `<html data-theme>`, announces `themechange`.
- `effects-snapshot.js`: keeps effect classes and variables across page loads.
- `text-size.js`, `panel-toggle.js`, `tooltips.js`.
- `site/`: `main.js` starts `shared.js`, `dock.js`, `parallax.js`, `hover.js`, `gate.js`, `audio.js`, `cursor.js`, `scrollbar.js`, `effects.js`, and `effects/` (`torch-glow`, `vignette`, `stone-crumble`, `ink-writing`, `ink-drip`).
- `search-table/`: see [How Tables Work](How-Tables-Work). These scripts do not import from `site/`.

## Content folders
`feats/`, `items/`, `monsters/`, `rules/`, `settings/`, `species/`, `spells/`, `subclasses/`. Each has an `index.md`. Feats, items, monsters, species, and spells also have an `_entries.md` holding their table entries.
