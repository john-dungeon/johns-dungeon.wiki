# The Dock and Side Panels

## The dock
The Sound, Size, and Theme buttons at the bottom right. Markup: `footer_custom.html`; behavior: `site/dock.js`; styles: `_dock.scss`.
- Each `.dock-item` holds a button and its `.dock-menu` (starts `hidden`). One menu is open at a time; clicking outside or pressing Escape closes all. A `role="menuitem"` button also closes its menu; checkboxes and plain buttons do not.
- The theme menu is built from `themes.yml`. The Sound menu's checkboxes are `data-sound="effects"` and `"music"`. The Size menu reads its limits from `text_size.yml`.
- **Add a button:** copy a `.dock-item`, give the menu and button matching `id` and `aria-controls`, add wording to `strings.yml`.
- **Dock sizes are in `px` on purpose.** If it scaled with the Size buttons, they would move out from under the pointer while clicking.

## Side panels (left navigation, right outline)
Just the Docs' sidebar is replaced by two panels of our own.

- **Markup:** `components/sidebar.html` builds them. `panel.html` is the reusable panel (params: `side`, `title`, `href`, `body`, optional `footer`, optional `menu`). `panel-toggles.html` adds the hide/show buttons. `outline.html` fills the right panel.
- **Left panel:** site title (links home), the theme's navigation (`components/site_nav.html`), and the `nav_footer` line. From the md breakpoint up it is a fixed box beside the content. Below md it is the top bar, and the `menu` button (`#menu-button`) opens the navigation.
- **Right panel:** only on pages with an `outline` ([Writing Pages](Writing-Pages)). `head_custom.html` adds `has-right` to `<html>` before paint. It shows only when the window fits sidebar + content + panel (`toc-fits` in `_helpers.scss`); narrower windows hide it and its button. `outline.html` finds each title as the text of a heading in the rendered content and links to that heading's `id`. A title with no match shows red with a tooltip (`outline_missing`).
- **Hide and show:** each panel has a round button (`data-panel-toggle="left"` / `"right"`). `panel-toggle.js` toggles `left-collapsed` / `right-collapsed` on `<html>` and saves each as its own `localStorage` key. On load it re-applies saved keys before paint, so no flash. A collapsed panel slides under the content (`panel-under-main`) and is hidden after the slide.
- **Layout:** `_panels.scss` keeps one number, `--main-left`, where the content column starts. It centers content between the panels (`--left-w` and `--right-w` are 0 when hidden) and never goes under the left panel or its button (`--left-min`). Each panel follows `--main-left`, registered with `@property` in `head_custom.html` so the browser can animate it.
- **Per-side settings:** the `$panels` map in `_helpers.scss` (`width`, `start`, `edge`, `clear`). `_panels.scss` loops over it, so a new side needs a map entry and a `panel.html` call, not new CSS. Sizes: `$toc-width`, `$toggle-size`, `$toggle-inset` in `_settings.scss`; the left width is Just the Docs' `$nav-width`.
- **Look:** `$sidebar-box-color` is the sidebar color, slightly see-through when the theme has a background (`$panel-opacity`). Titles use the theme's heading font and `$panel-title-size`.
- The vignette paints over each panel, and the stone crumble shake moves panels and buttons with the page.
- Panel scrolling uses the custom scrollbar when the animated cursor is on (`.panel-body` is in `scrollbar.js`'s `SCROLLERS`).
