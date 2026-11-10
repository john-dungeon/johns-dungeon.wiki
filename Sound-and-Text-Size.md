# Sound, Text Size, Checkboxes, Scrollbars

## Sound
Settings: `audio.yml`. Behavior: `site/audio.js`. The Sound menu has checkboxes `data-sound="effects"` and `"music"`.
- `defaults` is what first-time visitors get (music on, since clicking the entrance screen grants playback permission). `volume` runs 0 to 1.
- **Sets** are groups of effect files; a theme picks one with `sounds: NAME` (none means silent). Events: `hover`, `open` and `close` (table popup), `enter` (entrance screen), `transition` (page change within the site, or Back button), plus any name an effect requests with `ctx.sound()` (like `crumble`). A missing event is silent. Dark and Light share `basic`.
- **Playlists** are named lists of music files; a theme picks one with `music: NAME`. When a song ends, another is picked at random (never the same twice in a row unless it is the only one, which loops).
- **Saved position:** on page leave, `audio.js` saves playlist, song, and position (`music-state`). The next page resumes there if its theme has the same playlist. Forgotten when a visit ends.
- Music pauses when the tab is hidden and stays silent until the entrance screen is passed. If the browser blocks it on a later page, it starts on the first click or key press.
- Use `.mp3` or `.ogg` (current files are `.ogg`). Keep effects under about a second. A missing file fails silently.

## Text size
Settings: `text_size.yml`. `text-size.js` runs in the head and sets an inline `font-size` on `<html>`, `!important`, as `calc(PERCENT% * var(--body-scale, 1))`, where `--body-scale` is the theme's `body_size` (so buttons adjust from each theme's base and follow theme switches). Everything is sized in `rem`, so it scales together except the dock. Text that does not scale is in `px` somewhere.

## Checkboxes
`_checkbox.scss` restyles every `<input type="checkbox">` in the color scheme's colors. A new checkbox needs no class. Do not add `accent-color`. Size is `$checkbox-size`, in `em`.

## Scrollbars
Only active with the animated cursor (a hidden real cursor needs a drawn scrollbar). `scrollbar.js` hides the native scrollbars (`html.fake-cursor`) and draws a track and thumb for the page and for each selector in its `SCROLLERS` list (popup, table wrapper, side panel body). Dragging the thumb or clicking the track works; wheeling over the track glides smoothly. To give a new scrolling box a custom scrollbar, add its selector to `SCROLLERS` (the box must exist at page load). Tuning numbers (`MIN_THUMB`, `PAGE_STEP`, `LINE`, `EASE`) are at the top of the file; colors and size are in `_scrollbar.scss`.
