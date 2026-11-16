# Clickable Elements
Clickable elements are things like buttons, sliders, and checkboxes, which can be interacted with. Elements can be added as clickable elements in `_data/interactive.yml`.

# Entrance Screen
A "session" lasts until the site has been closed in every tab for `timeout` minutes (`_data/session.yml`).

## Entrance Screen Settings (`_data/gate.yml`)
| Settings | Values | Description |
| :--- | :--- | :--- |
| `enabled` | `true`/`false` | Starting sessions trigger the entrance screen or skip it. |
| `image` | `assets/images/IMAGE_FILE`  | The image used for the entrance screen. |
| `focus` | `# #` (x y in px)/`#% #%` (x y in percent of `image`) | The point on `image` that is zoomed into. |
| `scale` | `#` (multiplier) | How far `image` is zoomed in. |
| `zoom` | `#` (seconds) | The duration of the zoom. |
| `darken` | `#` (seconds) | The duration of the fade to black. |
| `fade` | `#` (seconds) | The duration of the fade to site. |

# Fonts
Put files in `assets/fonts/`. Add one line per file under `fonts:`, then name the families in `body_font` and `heading_font`. An example is shown below.
```
fonts:
  - { family: Crimson Pro, file: assets/fonts/CrimsonPro-Regular.ttf }
  - { family: Crimson Pro, file: assets/fonts/CrimsonPro-Italic.ttf, style: italic }
```

# Scripts & Events
Scripts that do not know each other communicate through events on `document`. To react to something new, listen for an event; do not call another script's functions.

| Event | Sent by | Meaning |
|---|---|---|
| `themechange` | `theme-switcher.js` | Theme switched. `detail` is the theme `id`. Sent after the new stylesheet is in place. |
| `popupopen`, `popupclose` | `search-table/dialog.js` | A table popup opened or closed. |
| `hoverstart`, `hoverend` | `site/hover.js` | Pointer entered or left something clickable. Neighboring clickables with no gap count as one hover. |
| `gateenter` | `site/gate.js` | Entrance screen clicked. |
| `gateopen` | `site/gate.js` | Zoom is over; the screen is fading away. |
| `fxsound` | `site/effects.js` | An effect asked for a sound. `detail` is the sound name. `audio.js` plays it. |
| `layerraised` | `site/effects.js` | An effect's top-layer element was re-raised above a popup. `cursor.js` re-raises the fake cursor. |

The active theme's `id` is always on `<html data-theme="...">` (CSS: `html[data-theme="dungeon"]`).

## Shared Scripts `site/shared.js`
The following functions are shared between multiple scripts/events: `root`, `FINE_POINTER` and `CALM` (media queries: mouse available, reduced motion), `hoverableFrom`, `waiting()` (entrance screen still pending), `announce(type, detail)`, `themeConfig(id)`, `cssVar(name)`, `onThemeChange(fn)` (runs now and after every switch), `load(key, fallback)` / `save(key, value)`, `posterize`, `fadeOut`.

## Stored Settings
Certain per-user settings are saved in `localStorage` (every read and write is wrapped in `try`/`catch`).

| Key | Set by | Value |
|---|---|---|
| `theme` | `theme-switcher.js` | a theme `id` |
| `left-collapsed`, `right-collapsed` | `panel-toggle.js` | `true` / `false` (one key per panel) |
| `text-size` | `text-size.js` | a percent, like `110` |
| `sound-effects`, `sound-music` | `audio.js` | `true` / `false` |
| `last-seen` | `session.js` | The last time any page was open, in ms |
| `gate-passed` | `gate.js` | `true` once the entrance screen was clicked this visit |
| `music-state` | `audio.js` | Playlist, song, and position where the last page left off |
| `effect-timers` | `effects.js` | When each persistent effect fires next |

`sessionStorage` (per tab): `effects-snapshot` (effect classes and variables) and `cursor-position`.

Scripts outside `site/` (`session`, `theme-switcher`, `text-size`, `panel-toggle`) write plain strings. Scripts in `site/` use `load`/`save`, which JSON-encode. Booleans and numbers look the same either way; a plain string like the theme `id` does not, so read each key in the style that wrote it.

# Site Wording
Edit the string in `_data/strings.yml`. Do not edit wording inside includes or scripts. Stat block labels like `**CR**` and `**HP**` live in `_includes/table/templates/monster.md` because they are layout.

# Sounds
The settings for sound sets and playlists live in `audio.yml`. Sound behavior lives in `site/audio.js`

Sound sets are groups of sound files that play on certain events: `hover` (hovering over a clickable element), `open` (opening an entry popup), `close` (closing an entry popup), `enter` (entrance screen), and `transition` (page change)

Playlists are named lists of music files. When a song ends, another is picked at random (never the same twice in a row unless it is the only one, which loops).

# Themes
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
| `- id` | `THEME_ID` | The theme's ID. |
| `label` | `THEME_NAME` | The name that appears on the theme switcher button. |
| `body_font` | `FONT_NAME` | The font family for body text. |
| `heading_font` | `FONT_NAME` | The font family for heading text. |
| `body_size` | `#` | The font size for body text. |
| `heading_size` | `#` | The font size for heading text. |
| `heading_weight` | `bold`/`normal` | The weight for heading text. |
| `font_fallback` | `FONT_NAME` | The theme-agnostic font that appears if the theme's font can't load. |
| `fonts`<br> &emsp;`- { family, file, weight, style, preload }` | `—`<br> &emsp;`- { FONT_NAME, FONT_FILE, # `(defaults to `400`; `200 900` for a variable font)` , normal` (default)/`italic, true`/`false }` | The settings for the theme's font. `preload: false` skips preloading the fonts, so they have to be loaded on each page. |
| `background` | `IMAGE_FILE` | The background image of the theme. 2560 × 1440 px is preferable. |
| `cursor`<br> &emsp;`image`<br> &emsp;`pointer`<br> &emsp;`animated`<br> &emsp;`size`<br> &emsp;`hotspot` | `—`<br> &emsp;`IMAGE_FILE`<br> &emsp;`IMAGE_FILE`<br> &emsp;`true`/`false`<br> &emsp;`#` (px)<br> &emsp;`# #` (x y) | `cursor` is the cursor's image. `pointer` is the cursor's image when hovering over clickable elements. `animated` allows a cursor to move. `hotspot` is where on the image that clicking is located. |
| `sounds` | `SOUND_SET_ID` | The set of sounds used for the theme, configurable in `_data/audio.yml`. |
| `music` | `PLAYLIST_ID` | The playlist used for the theme, configurable in `_data/audio.yml`. |
| `effects`<br> &emsp;`- { id }` | `—`<br> &emsp;`- { EFFECT_ID, EFFECT_SETTINGS }` | The ambient effects of the theme. Find effects in `assets/js/site/effects/`. |