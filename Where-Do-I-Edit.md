# Where Do I Edit?

| To change | Edit |
|---|---|
| Any site wording (buttons, messages, table text) | `_data/strings.yml` |
| Themes: fonts, background, cursor, sounds, music, effects | `_data/themes.yml` |
| Worlds, creature types, sizes | `_data/lists.yml` |
| Sound defaults, volumes, event-to-file mapping, playlists | `_data/audio.yml` |
| Entrance screen picture, zoom point, timings | `_data/gate.yml` |
| Visit length, what is forgotten | `_data/session.yml` |
| Text size limits and step | `_data/text_size.yml` |
| What counts as clickable (cursor swap, hover sound, torch glow) | `_data/interactive.yml` |
| Irregular plurals for Swarms | `_data/plurals.yml` |
| CR to XP and Proficiency Bonus | `_data/challenge.yml` |
| Animation speed, popup widths, tooltip width, right panel width, hide/show button size, rarity colors, panel see-through level, parallax, entrance and scrollbar heights, effect colors and sizes | `_sass/custom/_settings.scss` |
| One theme's heading weight, body size, heading size | `_data/themes.yml` (`heading_weight`, `body_size`, `heading_size`) |
| A theme's colors | `_sass/color_schemes/ID.scss` |
| A table's columns, filters, tags, limits | `_data/tables/NAME.yml` ([Table Settings](Table-Settings)) |
| Which entry fields the sidebar search reads | `search_fields` in `_data/tables/NAME.yml` ([Site Search](Site-Search)) |
| A table's entries | `NAME/_entries.md` ([Entry Format](Entry-Format)) |
| How a table's popup reads | `_includes/table/templates/TEMPLATE.md` |
| How often an effect fires, how big, how long | its entry in `themes.yml`; defaults at the top of `effects/NAME.js` |
| A page's text | that page's `.md` file |
| A page's right-hand outline | `outline` in that page's front matter ([Writing Pages](Writing-Pages)) |

## Notes on the settings files

**Strings.** `{name}` is a fill-in spot, such as `{title}` or `{shown}`. Only `nav_footer` and `unfinished` accept Markdown and `[[links]]`. Quote a value that contains a colon followed by a space.

**`_settings.scss`.** Every value ends in `!default`, so a color scheme can override one for just that theme by writing the same variable without `!default`. Never set `$theme-body-font`, `$theme-heading-font`, `$theme-background`, `$theme-cursor`, `$theme-cursor-pointer`, or `$interactive-selector` in a color scheme. They come from `themes.yml` and `interactive.yml` through `theme.scss.liquid`, which also writes `$heading-weight`, `$body-size`, and `$heading-size` for themes that set them.

**Other color scheme overrides:** `$stripe-odd-color`, `$stripe-even-color`, `$unlisted-color`, `$missing-background`, `$marker-colors` (`_helpers.scss` adds `varies` and `variant` to it).
