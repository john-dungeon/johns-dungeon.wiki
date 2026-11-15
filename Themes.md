# Entrance Screen, Sessions
A "session" lasts until the site has been closed in every tab for `timeout` minutes (`_data/session.yml`).

## Entrance Screen Settings (`_data/gate.yml`)
| Settings | Values | Description |
| :--- | :--- | :--- |
| `enabled` | `true`/`false` | Sessions trigger the entrance screen or skip it. |
| `image` | `assets/images/IMAGE_FILE`  | The image used for the entrance screen. |
| `focus` | `# #` (x y in px)/`#% #%` (x y in percent of `image`) | The point on `image` that is zoomed into. |
| `scale` | `#` (multiplier) | How far `image` is zoomed in. |
| `zoom` | `#` (seconds) | The duration of the zoom. |
| `darken` | `#` (seconds) | The duration of the fade to black. |
| `fade` | `#` (seconds) | The duration of the fade to site. |

# Themes and Fonts

## Add a theme
1. Add `_sass/color_schemes/NAME.scss` (copy an existing one).
2. Add `assets/css/just-the-docs-NAME.scss`:
   ```
   ---
   ---
   {% include theme.scss.liquid id="NAME" %}
   ```
3. Add an entry to `themes.yml` (`id` must match both file names; only `id` and `label` are required).
4. To make it the default, set `color_scheme: NAME` in `_config.yml`.

## Theme keys (`themes.yml`; the file's header comment lists them too)
`id`, `label`, `body_font`, `heading_font`, `font_fallback`, `fonts`, `heading_weight` (default 400), `body_size`, `heading_size`, `background`, `cursor`, `sounds`, `music`, `effects`. See [Effects and Cursor](Effects-and-Cursor) and [Sound and Text Size](Sound-and-Text-Size).

Current themes: `dungeon` (pixel fonts, torch cursor, torch glow, vignette, stone crumble, dungeon sounds and music), `parchment` (IM Fell fonts, quill cursor, ink writing and drip, page sounds), `dark` and `light` (Just the Docs' own colors, basic sounds).

## Add fonts to a theme
Put files in `assets/fonts/` (case-sensitive names, no spaces; `.woff2` is smallest, `.ttf` works). Add one line per file under `fonts:`, then name the families in `body_font` and `heading_font`:
```
fonts:
  - { family: Crimson Pro, file: assets/fonts/CrimsonPro-Regular.ttf }
  - { family: Crimson Pro, file: assets/fonts/CrimsonPro-Italic.ttf, style: italic }
```
`weight` is 400 by default (`"200 900"` for a variable font). `preload: false` skips the early download.

- **Heading weight:** if the heading font has no file at `heading_weight`, the browser fakes bold, which looks smeared. A font with only a Regular file wants `heading_weight: normal`.
- **Text size:** `body_size` and `heading_size` (percent of normal) calibrate fonts. They are independent: `_theme.scss` computes `--heading-ratio` so changing one does not move the other. Heading size uses CSS `zoom` (the theme sets heading sizes with `!important` in `rem`), only written when the two sizes differ; zoom also scales margins.
- **How it works:** `theme.scss.liquid` writes one `@font-face` per file plus the Sass variables. `theme-switcher.js` preloads the active theme's font files.