# Visits and the Entrance Screen

A "visit" lasts until the site has been closed, in every tab, for `timeout` minutes (`session.yml`).

## How visits work
- While any page is open, `session.js` writes `last-seen` every 15 seconds and on page leave. When a page loads and `last-seen` is missing or too old, the visit is over: the keys in `reset`, plus `gate-passed`, `music-state`, and `effect-timers`, are removed.
- The entrance screen shows when `gate-passed` is missing. `session.js` sets `<html data-gate="pending">` before paint (CSS hides the page, not the gate). `gate.js` opens the gate as a modal `<dialog>`, so the page is unclickable underneath. Escape cannot close it.
- `data-gate` is missing (no gate), `pending`, or `open`. `audio.js` stays silent and `effects.js` and `deeplink.js` wait while it is `pending`.

## Settings (`gate.yml`)
`enabled`; `image` (the picture); `focus` (zoom point, `x y` from the top-left); `scale` (how far it zooms); `zoom`, `darken`, `fade` (three durations in seconds).

## The click sequence
1. Click (or Enter): `.is-opening` is added and `gateenter` is announced (door sound, music permission unlocked).
2. For `zoom` seconds the picture zooms into `focus`. The Enter button fades away. Over the last `darken` seconds a black layer fades in, so the screen is fully black exactly when the zoom ends.
3. Zoom over: `gate-passed` is saved, `data-gate` becomes `open`, `.is-leaving` fades the dialog out over `fade` seconds (black to site), and `gateopen` is announced (music and gate-blocked effects start).
4. After the fade, the dialog closes.

## Details and failure modes
- **Reduced motion:** all three durations become 0 and the scale becomes 1, so entering is instant.
- **The fade is the dialog's `opacity`.** `::backdrop` ignores it, so `_gate.scss` makes the backdrop transparent.
- The picture slides with the mouse via the `parallax-layer` mixin and is drawn pixelated. If `image` is empty, the screen is a plain colored panel with the button.
- If storage is blocked, visits cannot be tracked, so both the reset and the entrance screen are skipped.
- If `timeout` is missing or not positive, `session.js` warns in the console and visits never expire (a missing value must never count as 0).
- If `gate.js` fails, the page appears after 5 seconds (`data-gate-late`). If there is no `#gate` element, `session.js` warns and skips the screen.

## Check by hand
`SITE_SESSION` in the console shows the settings. `localStorage` `last-seen` should keep changing; `gate-passed` should be `true` after entering. `document.getElementById('gate')` should print the dialog. To see the entrance screen again, delete `gate-passed` and reload.
