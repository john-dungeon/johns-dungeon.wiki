# Scripts, Events, and Stored Settings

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

## `site/shared.js` toolbox

`root`, `FINE_POINTER` and `CALM` (media queries: mouse available, reduced motion), `hoverableFrom`, `waiting()` (entrance screen still pending?), `announce(type, detail)`, `themeConfig(id)`, `cssVar(name)`, `onThemeChange(fn)` (runs now and after every switch), `load(key, fallback)` / `save(key, value)`, `posterize`, `fadeOut`.

## Data handed to scripts

`head_custom.html` writes these globals from `_data/` before any module runs: `SITE_STRINGS`, `SITE_LISTS`, `SITE_AUDIO`, `SITE_INTERACTIVE` (clickable selector as one string), `SITE_THEMES`, `SITE_DEFAULT_THEME`, `SITE_ROOT`, `SITE_SESSION`, `SITE_BUILD`. To give a script a new data file, add a global there.

## Stored settings

`localStorage` (every read and write is wrapped in `try`/`catch`):

| Key | Set by | Value |
|---|---|---|
| `theme` | `theme-switcher.js` | a theme `id` |
| `left-collapsed`, `right-collapsed` | `panel-toggle.js` | `true` / `false` (one key per panel) |
| `text-size` | `text-size.js` | a percent, like `110` |
| `sound-effects`, `sound-music` | `audio.js` | `true` / `false` |
| `last-seen` | `session.js` | last time any page was open, in ms |
| `gate-passed` | `gate.js` | `true` once the entrance screen was clicked this visit |
| `music-state` | `audio.js` | playlist, song, and position where the last page left off |
| `effect-timers` | `effects.js` | when each persistent effect fires next |

`sessionStorage` (per tab): `effects-snapshot` (effect classes and variables) and `cursor-position`.

Scripts outside `site/` (`session`, `theme-switcher`, `text-size`, `panel-toggle`) write plain strings. Scripts in `site/` use `load`/`save`, which JSON-encode. Booleans and numbers look the same either way; a plain string like the theme `id` does not, so read each key in the style that wrote it.
