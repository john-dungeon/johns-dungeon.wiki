# Fields by Table

Field names go in `NAME/_entries.md`. Format rules are in [Entry Format](Entry-Format).

## Items (`item.md`)

`name`, `prefix_category`, `category`, `note_category`, `rarity`, `options_rarity`, `note_rarity`, `attunement`, `cost`, `options_cost`, `note_cost`, `weight`, `options_weight`, `note_weight`, `setting`, `note_setting`, `variant`, `note_variant`, `tags`, `description`.

- `prefix_category` goes before the category in the popup (`Martial Melee` + `Weapon`); not shown in the table column.
- Rarity: leave blank or `none` for mundane items. `Varies` shows "Rarity Varies". `attunement: true` adds "Requires Attunement". `note_rarity` is appended inside the same parentheses exactly as written.
- Cost is in gold: the tenths digit is silver and the hundredths digit is copper (`0.5` = 5 SP, `0.05` = 5 CP, `400.3` = 400 GP 3 SP). `cost: 0` shows "None"; `Varies` and `Priceless` are shown as written. Weight is in pounds (0.1 lb. or less shows in ounces); `0` shows "Weightless".
- `setting` is comma-separated. It auto-adds the Setting-Specific tag, the ☁ marker, and the "can only be found in…" note. Never hand-write any of those. `note_setting` adds a sentence to that note.
- `variant: true` auto-adds the Variant tag and the ⧨ marker. With `note_variant`, it also adds the "Variant." note in the popup.
- Magic items get the ✦ marker, colored by rarity, from the Magic Item tag.
- The Items page explains the Augment and Implant categories in dropdowns.

## Species (`species.md`)

`name`, `article` (optional; otherwise a/an is picked from the first letter), `description`, `age`, `type`, `size`, `speed`, `settings`, `tags`, `traits`.

Several `type` values join with "and", several `size` values with "or", in the order written. A size's parenthetical (`Medium (about 4–5 feet tall)`) shows in the popup but is hidden in the table column (`plain: true`).

## Spells (`spell.md`)

`name`, `level` (`Cantrip` or 1–9), `school`, `classes`, `casting_time`, `condition`, `ritual` (`true`), `range`, `area`, `components` (`V, S, M`), `material`, `duration`, `concentration_max`, `tags`, `description`.

- `condition` is appended to the casting time exactly as written, so start it with punctuation.
- `area` shows in the Range column as `(30-foot Emanation)`. `concentration_max` shows after Concentration (`, up to 1 minute`) and also sorts the column. `ritual: true` adds "or Ritual" to the casting time.
- `Esoteric` is a tag; the Spells page explains it in a dropdown.

## Monsters (`monster.md`)

`name` (also the stat block title), `size`, `type`, `note_type`, `alignment`, `ac`, `initiative`, `hp`, `speed`, `str` to `cha`, `saves`, `skills`, `resistances`, `vulnerabilities`, `immunities`, `gear`, `senses`, `languages`, `cr`, `settings`, `tags`, `flavor`, and the sections below.

**Sections**, in display order: `traits`, `actions`, `bonus_actions`, `reactions`, `charged_actions`, `legendary_actions`, `regional_effects`. Each is a named list.

**Section intro and outro.** Each section can have an optional intro paragraph `intro_KEY` (like `intro_charged_actions`) shown between the heading and the list, and an optional outro `outro_KEY` (like `outro_regional_effects`) shown right after the list. Both accept Markdown and `[[links]]`. **Neither is styled automatically**: wrap italics in asterisks yourself, one pair per paragraph. An intro or outro with no matching list shows nothing. They are not searched by the sidebar search.

**Subtype.** `note_type` is shown in parentheses after the type in the summary line: `size: Large`, `type: Beast`, `note_type: Dinosaur` reads "Large Beast (Dinosaur)". Write only the words; omit the field when there is no subtype. It appears on the stat block only; the table's Creature Type column, search, and filters do not see it, so use a tag (like `Skith`) to filter.

**`cr` is required.** Plain number (fractions as decimals: `0.125`, `0.25`, `0.5`; search `cr:0.5`, not `1/2`), or `None` (any capitalization). PB and XP come from `challenge.yml`.
- **Normal CR:** shows `CR 8 (XP 3,900; PB +3)`. Saves with proficiency get the PB added automatically.
- **Lair XP is automatic.** A monster with a `regional_effects` section is worth the XP of the next row of `challenge.yml`, shown as `CR 8 (XP 3,900, or 5,000 in lair; PB +3)`. CR 30 has no next row and shows no lair XP. Do not type it by hand.
- **`cr: None` is for summons.** Shows `CR None (XP 0; PB equals your Proficiency Bonus)`. Each proficient save shows the modifier plus `+ PB`. Type attack bonuses and DCs in terms of PB (`PB + 4`). No lair XP is ever shown.
- In the table, `None` sorts first, searches as `cr:none`, and is skipped by a Min/Max CR filter.

**Other rules**
- Scores give modifiers and saves automatically; `saves: Dex, Wis` adds the PB to those.
- `initiative` is optional and replaces the computed value. `skills`, `resistances`, `vulnerabilities`, `immunities`, `gear`, `senses`, `languages` are free text and show only if present.
- Passive Perception is added to Senses automatically for every monster (including `cr: None`): 10 plus the listed Perception bonus, otherwise 10 plus the Wisdom modifier. Do not type it. Write negative bonuses with a plain hyphen (`Perception -1`) and a listed bonus as a plain number.
- A blank `settings` shows as "Any" in the table.
- Tag `Swarm` and the heading becomes "Swarm of" + size + plural type ("Swarm of Tiny Beasts"). A `note_type` goes after the plural type and is not pluralized. Irregular plurals live in `plurals.yml`.
- Summary line order: size, type, subtype in parentheses, then a comma and the alignment ("Large Monstrosity (Welterbeast), Chaotic Evil").
- Auto tags: Legendary (`legendary_actions`), Boss (`charged_actions`), Lair (`regional_effects`), Spellcaster (an action named "Spellcasting"). Do not hand-write them.
- `flavor` is one optional italic paragraph at the bottom.
- The Monsters page explains Charged Actions in a dropdown.

## Feats (`feat.md`)

`name`, `category`, `prerequisite`, `repeatable` (`true`/`false`, blank is false), `tags`, `description`. The popup shows the category, prerequisite, and description; `repeatable` is only for searching and filtering.
