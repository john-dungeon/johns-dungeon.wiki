# Root
| File | Description |
| :--- | :--- |
| `_config.yml` | Site settings. |
| `index.md` | Home page. |
| `404.md` | The error page (`title: ???`, `unfinished: true`, hidden from navigation and search). |
| `README.md` | The site's front page, with the link to the live site. |
| `zzzz-search-data.json` | The site search index. |
| `assets/js/zzzz-search-data.json` | A three-line stub that replaces the theme's copy of the index.  |

# Data (`_data/`)
| File | Description |
| :--- | :--- |
| `strings.yml` | All site wording that isn't page content. |
| `themes.yml` | Themes, fonts, background, cursor, sounds, music, and effects. |
| `lists.yml` | Lists shared by table columns (`settings`, `creature_types`, `sizes`). |
| `audio.yml` | Sound defaults, volumes, effect sets, and playlists. |
| `gate.yml` | The entrance screen. |
| `lock.yml` | The password screen that allows access to locked pages. |
| `session.yml` | How long the site must be closed before a visit ends, and what is forgotten. |
| `text_size.yml` | Lowest size, largest size, and step of the text size buttons. |
| `interactive.yml` | CSS selectors that count as "clickable". |
| `challenge.yml` | Challenge Rating to XP and Proficiency Bonus. Fractions are decimals. |
| `plurals.yml` | Irregular plurals for Swarm stat blocks (`fey`, `monstrosity`, `undead`; anything unlisted gets an "s"). |
| `tables/` | One settings file per search table: `feats`, `items`, `monsters`, `species`, `spells`. |

# Styling
| File | Description |
| :--- | :--- |
| `_sass/color_schemes/` | One color file per theme (`dungeon.scss`, `parchment.scss`). Just the Docs' own `dark` and `light` themes don't need one. |
| `assets/css/just-the-docs-ID.scss` | One three-line stub per theme (`light`, `dark`, `dungeon`, `parchment`). `just-the-docs-default.scss` is loaded by every page first and builds the `color_scheme` theme. |
| `_sass/custom/` | All custom CSS, loaded in this order by `custom.scss`:<br> &emsp;`_settings`: Every adjustable visual value, each with `!default`.<br> &emsp;`_helpers`: Derived variables, the `$panels` map, and the mixins (`outlined`, `outlined-button`, `muted`, `fit-table`, `accent-on-hover`, `parallax-layer`, `vignette-picture`, `toc-fits`, `panel-fits`, `panel-in-place`, `panel-under-main`) plus `css-max`.<br> &emsp;`_theme`: Fonts, heading weight and size, body size variable, and theme cross-fade.<br> &emsp;`_base`: Links, scrollbar color, `.indent`, `.italic`, and animation speed variable.<br> &emsp;`_tables`: Flat striped tables (`.catalog`, `.headless`).<br> &emsp;`_search-table`: Search tables, filter panel, and popup.<br> &emsp;`_statblock`: Monster popups.<br> &emsp;`_panels`: Left and right side panels and their buttons.<br> &emsp;`_search-bar`: Widens the theme's search bar to the panel width.<br> &emsp;`_tooltip`, `_dropdown`, `_checkbox`, `_dock`: Hover tooltip, `<details>`, checkboxes, and dock.<br> &emsp;`_background`, `_cursor`, `_scrollbar`, `_effects`, `_gate`: Parallax background, custom cursor, custom scrollbar, ambient effects, and the entrance screen.<br> &emsp;`_lock.scss`: Hides a locked page until the correct password is given. |
| `assets/` | Font, image, and audio files. Paths are set in `themes.yml`, `audio.yml`, `gate.yml`. |

# Layout, Reusable HTML (`_layouts/`, `_includes/`)
| File | Description |
| :--- | :--- |
| `_layouts/wiki.html` | The page layout. |
| `text.html` | The universal text formatter. |
| `links.html` | Formats links (i.e., `[[link]]`). |
| `quote.html` | Places a quote at the bottom of pages that have it configured. |
| `tooltip.html` | Creates tooltip bubbles. |
| `catalog.html` | Creates link tables. |
| `search-table.html` | Creates search tables. |
| `backlink.html` | Creates links that route back to the parent page. |
| `components/sidebar.html`, `panel.html`, `panel-toggles.html` | Replaces the Just the Docs' sidebar. |
| `outline.html` | Creates a page outline for pages that have it configured. |
| `gate.html` | The entrance screen. |
| `lock.html` | Creates the locked page password panel. |
| `head_custom.html`, `footer_custom.html`, `nav_footer_custom.html` | The theme hook points.<br> &emsp;`head_custom`: Loads every script, hands data to them, adds `has-right` to `<html>` when the page has an outline, and adds the redirect for class stubs.<br> &emsp;`footer_custom`: Holds the unfinished page quote, back link, dock, and entrance screen.<br> &emsp;`nav_footer_custom`: The left panel's footer line. |
| `theme.scss.liquid` | Builds a theme's stylesheet (fonts, Sass variables, color scheme) |
| `table/` | Helpers for `search-table.html` and the search index:<br> &emsp;`parse-entry` (entry text to packed fields), `split-entries`, `field` (reads one field), `value`, `cell`, and `format` (`money`, `weight`, `cr`, `signed`, or prefix/suffix).<br> &emsp;`list`, `join-words`, `plural`, `named-list`, `item-name`, `tags` (including `auto_tags`), and `marker`.<br> &emsp;`templates/`: `item`, `species`, `spell`, `monster`, and `feat`. |

# Scripts (`assets/js/`)
| File | Description |
| :--- | :--- |
| `session.js` | Decides new visit, forgets old choices, and decides if the entrance screen shows. |
| `theme-switcher.js` | Remembers the theme, swaps its stylesheet, preloads fonts, sets `<html data-theme>`, and announces `themechange`. |
| `effects-snapshot.js` | Keeps effect classes and variables across page loads. |
| `text-size.js` | Handles text size changes from the text size setting. |
| `panel-toggle.js` | Handles the show/hide buttons of the left and right side panels. |
| `tooltips.js` | Handles tooltips. |
| `site/` | `main.js` starts `shared.js`, `dock.js`, `parallax.js`, `hover.js`, `gate.js`, `lock.js`, `audio.js`, `cursor.js`, `scrollbar.js`, `effects.js`, and `effects/`. |
| `search-table/` | Handles all the functions of search tables. These scripts do not import from `site/`. |

# Content
`feats/`, `items/`, `monsters/`, `rules/`, `settings/`, `species/`, `spells/`, `subclasses/`. Each has an `index.md`. Feats, items, monsters, species, and spells also have an `_entries.md` holding their search table entries.

# Editing
| To Change | Edit |
|---|---|
| Any site wording (buttons, messages, table text) | `_data/strings.yml` |
| Themes, fonts, background, cursor, sounds, music, effects | `_data/themes.yml` |
| Worlds, creature types, sizes | `_data/lists.yml` |
| Sound defaults, volumes, event-to-file mapping, playlists | `_data/audio.yml` |
| Entrance screen image, zoom point, timings | `_data/gate.yml` |
| Visit length, session storage | `_data/session.yml` |
| Text size limits and step | `_data/text_size.yml` |
| Clickable elements (cursor swap, hover sound) | `_data/interactive.yml` |
| Irregular plurals | `_data/plurals.yml` |
| CR to XP and Proficiency Bonus | `_data/challenge.yml` |
| Animation speed, popup widths, tooltip width, right panel width, hide/show button size, rarity colors, panel opacity, parallax, entrance and scrollbar heights, effect colors and sizes | `_sass/custom/_settings.scss` |
| Theme heading weight, body size, heading size | `_data/themes.yml` (`heading_weight`, `body_size`, `heading_size`) |
| Theme colors | `_sass/color_schemes/ID.scss` |
| Search table columns, filters, tags, limits | `_data/tables/NAME.yml` |
| Fields searchable by the search bar | `search_fields` in `_data/tables/NAME.yml` |
| Table entries | `NAME/_entries.md` |
| Table Popups | `_includes/table/templates/TEMPLATE.md` |
| Effect frequency, size, duratino | effect entry in `themes.yml`; defaults at the top of `effects/NAME.js` |
| Page text | the page's `.md` file |
| Page right-hand outline | `outline` in the page's front matter |

## Notes
***Strings.*** `{name}` is a fill-in spot, such as `{title}` or `{shown}`. Only `nav_footer` and `unfinished` accept Markdown and `[[links]]`. Quote a value that contains a colon followed by a space.

***`_settings.scss`.*** Every value ends in `!default`, so a color scheme can override one for just that theme by writing the same variable without `!default`. Never set `$theme-body-font`, `$theme-heading-font`, `$theme-background`, `$theme-cursor`, `$theme-cursor-pointer`, or `$interactive-selector` in a color scheme. They come from `themes.yml` and `interactive.yml` through `theme.scss.liquid`, which also writes `$heading-weight`, `$body-size`, and `$heading-size` for themes that set them.

***Color Scheme Overrides.*** `$stripe-odd-color`, `$stripe-even-color`, `$unlisted-color`, `$missing-background`, and `$marker-colors` (`_helpers.scss` adds `varies` and `variant` to it).
