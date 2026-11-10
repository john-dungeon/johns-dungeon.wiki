# Gotchas

## Liquid and includes
- **Liquid runs in every normal `.md` page and included file**, even inside backticks. Wrap documentation examples in raw tags. (This wiki is not built by Jekyll, so it does not need them.)
- **Never put `}` inside a `{{ }}` tag.** Assign the value first with `{% assign %}`, then print it.
- **Includes share variables with their caller.** A variable an include creates is visible to the page and every later include, so two files using one name silently overwrite each other. Give every include its own prefix (`mk_`, `cl_`, `cat_`, `lk_`, `pe_`, `jw_`, `ni_`, `fm_`, `ms_`, `sps_`, `sp_`, `it_`, `ft_`, `tx_`, `qt_`, `tt_`, `tg_`, `th_`, `gt_`, `bl_`, `pl_`, `in_`, `st_`, `sx_`, `sb_`, `pnl_`, `pt_`, `ol_`, `fld_`, `lst_`, `val_`, `se_`...) and pass what it needs as a parameter. When renaming variables for a prefix, do **not** rename parameter names left of `key=value` in an include call (`packed=`, `cols=`, `col=`, `cell=`, `note=`); other includes read those as `include.packed` and so on.
- **Reset flags and running totals before using them.** A template like `monster.md` runs once per entry in the same page, so a leftover value carries into the next entry. Start every flag (`ms_no_cr`, `ms_found`) and accumulator (`ms_lair_xp`, `ms_props`) with an `assign` to `false` or `""`.
- **Include parameters must be plain values or dotted names** (`key=col.key`). Brackets like `list[0]` break the tag; assign to a variable first.
- **`where_exp` takes one condition only.** `and` / `or` inside it fails with "Expected end_of_string but found id". Filter with one condition, then test the second with an `if` in the loop.
- **`include_relative` is relative to the page being rendered**, not the file holding the tag, and cannot contain `..`. That is why entries can only be read from a page in the table's own folder, and why the search index sits at the repo root ([Site Search](Site-Search)).
- **`theme.scss.liquid` must assign every `th_` variable it prints and must not hide a missing one with `| default:`.** A missing one should break the build, not silently drop a font, background, cursor, or the clickable selector.
- **A Liquid error names the including file, not the broken one** ([Getting Started](Getting-Started)).

## Load order
- **Saved settings are read in the head**, so `session.js` must load before `theme-switcher.js` and `text-size.js`, and `effects-snapshot.js` after `theme-switcher.js`. Keep that order in `head_custom.html`. The `SITE_*` globals must be written before the module scripts that read them.

## CSS and Sass
- **A dialog's `::backdrop` ignores the dialog's `opacity`.** To fade a modal dialog, make its backdrop transparent.
- **Heading size uses `zoom`**, because Just the Docs sets heading sizes with `!important` in `rem`. Just the Docs also sets `th`, `td`, and heading font sizes with `!important`, so a custom `font-size` there needs `!important` too.
- **Sass cannot read data files.** `_settings.scss` holds defaults and `theme.scss.liquid` writes each theme's fonts, background, cursor, and clickable selector. Just the Docs builds extra stylesheets that load `custom.scss`, which is why every setting has `!default`.
- **Sass compatibility:** halve with `* 0.5`, not `/ 2`. Avoid `@use` and `math.div`: the theme loads this folder with `@import`.
- **Before deleting a CSS class**, search the whole repo for its name.

## Files and data
- **Entry files are named `_entries.md`** so Jekyll does not publish them. They load with `include_relative`, so they must sit in the same folder as the page showing the table.
- **YAML (`.yml` files and front matter):** quote values containing a colon followed by a space, or starting with `,`, `#`, or `[`. Quote the keys `"true"` and `"false"`. Spaces only, never tabs.
- **GitHub Pages file names are case-sensitive.** A wrong capital in a font, image, or audio name gives the fallback with no error.

## Editing habits
- **After changing a script,** hard refresh (Ctrl+Shift+R). A mix of old and new script files stops every table working.
- **When something breaks, open the console first** (F12). A script error stops the rest of that script, and the message names the file and line.
- **When pasting code into a script,** check which function it goes inside. A line a level too high can run before its variables exist.
- **Bulk edits:** use github.dev (press `.` on the repository page) for multi-file Search and Replace.
