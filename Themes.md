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

# Themes, Fonts

## Add a Theme
1. Create `_sass/color_schemes/NAME.scss` (copy and rename from an existing one).
2. Create `assets/css/just-the-docs-NAME.scss`:
   ```
   ---
   ---
   {% include theme.scss.liquid id="NAME" %}
   ```

3. Add an entry to `_data/themes.yml`. `id` must match both file names. Only `id` and `label` are required.
4. To make it the default, set `color_scheme: NAME` in `_config.yml`.

## Theme Settings (`_data/themes.yml`)
| Settings | Values | Description |
| :--- | :--- | :--- |
| `- id` | `THEME_ID` |  |
| `label` | `THEME_NAME` |  |
| `body_font` | `FONT_NAME` |  |
| `heading_font` | `FONT_NAME` |  |
| `body_size` | `#` |  |
| `heading_size` | `#` |  |
| `heading_weight` | `bold`/`normal` |  |
| `font_fallback` | `FONT_NAME` |  |
| `fonts`<br> &emsp;`- { family, file, weight, style, preload }` | `—`<br> &emsp;`- { FONT_NAME, FONT_FILE, # `(defaults to `400`; `200 900` for a variable font)` , normal` (default)/`italic, true`/`false }` |  |
| `background` | `IMAGE_FILE` |  |
| `cursor`<br> &emsp;`image`<br> &emsp;`pointer`<br> &emsp;`animated`<br> &emsp;`size`<br> &emsp;`hotspot` | `—`<br> &emsp;`IMAGE_FILE`<br> &emsp;`IMAGE_FILE`<br> &emsp;`true`/`false`<br> &emsp;`#` (px)<br> &emsp;`# #` (x y) |  |
| `sounds` | `SOUND_SET_ID` |  |
| `music` | `PLAYLIST_ID` |  |
| `effects`<br> &emsp;`- { id }` | `—`<br> &emsp;`- { EFFECT_ID, EFFECT_SETTINGS }` | See the Effects |

## Add a Font
Put files in `assets/fonts/`. Add one line per file under `fonts:`, then name the families in `body_font` and `heading_font`. An example is shown below.
```
fonts:
  - { family: Crimson Pro, file: assets/fonts/CrimsonPro-Regular.ttf }
  - { family: Crimson Pro, file: assets/fonts/CrimsonPro-Italic.ttf, style: italic }
```

# Site Wording
Edit the string in `_data/strings.yml`. Do not edit wording inside includes or scripts. Stat block labels like `**CR**` and `**HP**` live in `_includes/table/templates/monster.md` because they are layout.