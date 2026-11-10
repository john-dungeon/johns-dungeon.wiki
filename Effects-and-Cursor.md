# Background, Cursor, Hover, and Effects

## Background and parallax
- `background: assets/images/.../NAME.webp` in a theme. Without it, the theme keeps its plain color and no background CSS is built.
- `theme.scss.liquid` writes `$theme-background`; `_background.scss` draws it on `body::before`, a fixed layer slightly bigger than the screen. `parallax.js` writes `--parallax-x` and `--parallax-y` (-1 to 1) from the mouse (not for touchscreens or reduced motion). The slide is the `parallax-layer` mixin (also used by the entrance screen).
- `.main` and the side panels are slightly see-through (`$panel-opacity`). If the picture is hidden, another element has a solid background; add it in `_background.scss`.
- **Image:** 2560 × 1440 px WebP, ideally under about 500 KB, scaled to cover and cropped, so keep detail near the middle. Keep `$parallax-range` smaller than `$parallax-margin`.

## Custom cursor
Set per theme in `themes.yml`:
```
cursor:
  image: assets/images/cursors/torch-orange.webp
  pointer: assets/images/cursors/torch-blue.webp
  animated: true
  size: 32
  hotspot: 16 16
```
- `image`: the cursor. `hotspot`: `x y` in displayed pixels, the exact clicking point (default `0 0`). `pointer`: optional image over links and buttons (default `image`).
- **Static (default):** pure CSS. `theme.scss.liquid` writes `$theme-cursor` and `$theme-cursor-pointer`; `_cursor.scss` applies them with `!important`. Use a 32 × 32 px transparent WebP or PNG (Chrome hides larger cursors near the window edge). Browsers show only the first frame of animated files. A missing image falls back to the arrow.
- **Animated (`animated: true`):** browsers cannot animate a native cursor, so `site/cursor.js` hides the real one (`html.fake-cursor`, also set early by `theme-switcher.js`) and moves `#site-cursor` once per frame. It is a `popover="manual"` element in the browser's top layer above dialogs; the script re-raises it on `popupopen` and `layerraised`. `image` can be an animated `.webp`, `.gif`, `.apng`, or `.webm`/`.mp4` (videos autoplay, muted, looped). `size` is the displayed width (default 32). Animated WebP is best (GIF has on/off transparency; WebM transparency fails in Safari).
- The fake cursor is off for touchscreens and themes without `animated`, trails the pointer by about one frame, and appears after the first mouse move.

## What counts as "hovering"
One list, `_data/interactive.yml` (one CSS selector per item), written to both sides by Liquid:
- **JavaScript:** `head_custom.html` writes `window.SITE_INTERACTIVE`. `shared.js` reads it; `hoverableFrom` excludes anything in the entrance screen. `hover.js` announces `hoverstart`/`hoverend`, which swap the cursor image, play the `hover` sound, and turn the torch glow blue.
- **Sass:** `theme.scss.liquid` writes `$interactive-selector`, used by `_cursor.scss` for the static pointer cursor.

Rules for the file: use **single quotes** inside selectors (`"input[type='checkbox']"`); quote any item starting with `[`; `theme.scss.liquid` prints the list with no `default:` on purpose, so a missing file fails the build loudly.

## Ambient effects
Listed per theme in `themes.yml`:
```
effects:
  - { id: torch-glow, x: 16, y: 16 }
  - { id: vignette }
  - { id: stone-crumble }
```
An entry is `{ id: NAME, ...options }` or just `NAME`. Options override the effect's `DEFAULTS` (listed with units at the top of its file).

- `site/effects.js` runs on every theme change and on `gateopen`. It stops the old theme's effects, then starts the new list. Each file loads on demand.
- **Gate and calm rules:** while the entrance screen is pending, only effects with `export const gateSafe = true` start. With reduced motion, only `export const calmSafe = true` effects start.
- **An effect file** exports a default function receiving `ctx` and may return a cleanup function:
  ```js
  export default function myEffect(ctx) {
    ctx.timer(() => { /* add an element to ctx.layer */ }, 8, 20);
  }
  ```
- **`ctx` toolkit:** `options`; `layer` (full-screen, never blocks clicks); `random(min, max)`; `on(target, type, handler)` (removed on stop); `timer(run, min, max, persist)` (skips hidden tabs; with `persist` the next firing time is saved in `effect-timers`, so page changes do not restart the wait; shortening `max` caps an older saved wait); `topLayer()` (a layer above popups, re-raised on `popupopen`, announces `layerraised`); `painter(draw, host)` (canvas; `draw(pen, now)` returns `true` while animating; returns `wake()`); `sound(name)`. Everything registered through `ctx` is undone automatically.
- **No flash across pages:** `effects-snapshot.js` saves every `fx-` class and `--fx-` variable on `<html>` when a page is left and restores them if build, theme, and window size match. So **any class or variable an effect leaves on `<html>` must start with `fx-` / `--fx-`** and be removed in cleanup.
- **To add an effect:** create `effects/NAME.js`, add it to a theme's `effects`, put CSS in `_effects.scss` and settings in `_settings.scss`, add sound names to the theme's set in `audio.yml`.

### Current effects
- **Torch glow:** adds `html.fx-torch-glow` and sets `--fx-torch-glow-x/y` from options `x` and `y` (flame position in the cursor image). CSS draws a soft light as `#site-cursor::before`, redrawn as a small pixel sprite a few times a second; turns blue over clickables. Needs an `animated: true` cursor. Settings: `$torch-glow-*`. Reduced motion gets a steady glow. Aim it live: `document.documentElement.style.setProperty('--fx-torch-glow-x', '12px')`.
- **Vignette:** a pixelated dark border over the page, side panels, and entrance screen. Settings: `$vignette-color` and options `cell`, `levels`, `start`, `strength`.
- **Stone crumble:** every `min` to `max` seconds (default 120 to 300, persistent) the screen shakes, dust drifts in, stones fall, and `crumble` plays. Options: `min`, `max`, `duration`, `stones`, `stoneSize`, `dust`, `dustSize`, `dustFadeIn`, `dustFadeOut`, `shake`. Colors: `$stone-*`, `$dust-*`; sprite size `$effect-pixel`. To test: set `min: 5, max: 10` and delete `effect-timers` from `localStorage`.
- **Ink writing:** hold Shift and drag with the left button to draw ink that holds `hold` seconds, then fades over `fade`. Not used on inputs. The click ending a stroke is swallowed. With a popup open, the stroke draws on a top-layer canvas above it. Options: `width`, `hold`, `fade`, `gap`. Runs under reduced motion (`calmSafe`).
- **Ink drip:** when the pointer rests `idle` seconds, drops fall every `min` to `max` seconds and land in pools that grow per drop, then fade. Ignores touch and reduced motion. Options: `idle`, `min`, `max`, `slop`, `dropSize`, `fallMin`, `fallMax`, `fallTime`, `poolStart`, `poolGrow`, `poolMax`, `hold`, `fade`.
- Ink color is `$ink-color` (default: theme text color) written to `--ink-color`; `$ink-layer-z` sets the writing layer's height, just under the scrollbars.
