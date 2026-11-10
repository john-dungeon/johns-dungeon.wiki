# Design Rules

These rules are why the site is easy to extend. Follow them when adding anything.

- **One place per setting.** Wording: `strings.yml`. Themes, fonts, cursors, effects: `themes.yml`. Shared lists: `lists.yml`. Sound: `audio.yml`. Entrance screen: `gate.yml`. Clickable elements: `interactive.yml`. Look-and-feel numbers: `_settings.scss`. Table behavior: `_data/tables/`.
- **A list needed by both Sass and JavaScript lives in `_data/` and is written into both by Liquid.** Sass and JS cannot read `_data/` directly, so Liquid is the bridge: `theme.scss.liquid` writes a Sass variable, `head_custom.html` writes a JS global. `interactive.yml` is the model. Never copy such a list into a script or stylesheet by hand.
- **Universal rules over local fixes.** All text goes through `text.html`, tooltips through `tooltip.html`, quotes through `quote.html`, numbers through `format.html`, links through `links.html`, side panels through `panel.html`. Do not reimplement these in one spot.
- **Work it out, do not hand-write it.** If the site can derive a value (tags, passive Perception, lair XP, saves, the search index), derive it. Hand-written copies drift out of date.
- **Logic is separate from the page.** The search table's `columns`, `records`, `query`, and `filters` scripts never touch the page. Only `panel`, `dialog`, `deeplink`, and `main` do.
- **Announce, do not call.** Scripts that do not depend on each other talk through events on `document` ([Scripts and Events](Scripts-and-Events)).
- **Colors and fonts come from the color scheme and `themes.yml`**, never hard-coded in `_sass/custom/`.
- **Delete before adding.** A new feature should first look for an existing rule to extend.
