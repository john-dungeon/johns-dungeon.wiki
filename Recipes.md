# Recipes

## Change wording on the site
Edit the string in `_data/strings.yml`. Do not edit wording inside includes or scripts. (Stat block labels like `**CR**` and `**HP**` live in `monster.md` because they are layout.)

## Make an element behave like a link (cursor, sound, glow)
Add its selector to `_data/interactive.yml` ([Effects and Cursor](Effects-and-Cursor)). Nothing else changes.

## Share a data list between Sass and JavaScript
1. Put the list in `_data/NAME.yml`.
2. Sass: assign it in `theme.scss.liquid` with a `th_` variable (no `default:`), print it as a `$variable` beside the other `$theme-...` lines, and use `jsonify` so it becomes a quoted string.
3. JavaScript: add a `window.SITE_NAME` global in `head_custom.html` and read it in the script.

## Add a theme, font, effect, sound, dock button
See [Themes and Fonts](Themes-and-Fonts), [Effects and Cursor](Effects-and-Cursor), [Sound and Text Size](Sound-and-Text-Size), [Dock and Panels](Dock-and-Panels).
