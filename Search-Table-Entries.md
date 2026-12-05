# Workflow
1. Open the table's `_entries.md`.
2. Add a line `---` after the last entry, then add the new entry's fields (see the Fields section). The spell table's entries and fields are used as an example, but all search tables follow the same basic structure.

```text
name: Example Spell
level: 1
school: Transmutation
classes: Cleric, Druid, Warlock
casting_time: Action
range: 60 feet
components: S, M
material: a material component
duration: Concentration
concentration_max: 1 minute
tags: Tag 1, Tag 2
description: Example description.

A second paragraph is fine; it just continues the field above.

---

name: Next Entry...
```

3. Use only listed values for `order`ed fields (category, settings, rarity, etc.). Unlisted values show in red. New values can be added to `_data/lists.yml` or directly to `order` in the table's `.yml` file (`_data/tables/`).
4. Use only listed tags from the table's `tags` list. Do not include auto-tags; they will apply automatically if their conditions are met. New tags and auto-tags can be added to `tags` and `auto_tags`, respectively, in the table's `.yml` file (`_data/tables/`). Most tags are part of tag groups, which are configured in `_data/lists.yml`. If an entry has subtags, format the tags like `PARENT[SUBTAG_1,SUBTAG_2]`.
5. If a field is appended to other text (`condition`, `note_rarity`), start it with its own punctuation (i.e., ", which you take when you are hit by an attack roll or targeted by the Magic Missile spell").

# Fields
| Search Table | Fields | Options |
| :---: | :--- | :--- |
| Feats | `name` (required)<br> `category` (required)<br> `prerequisite`<br> `repeatable`<br> `tags`<br> `description` (required) | `prose`<br> `prose`<br> `prose`<br> `true`/`false` (default)<br> `prose`<br> `prose` |
| Items | `name` (required)<br> `prefix_category`<br> `category` (required)<br> `note_category`<br> `rarity`<br> `options_rarity`<br> `note_rarity`<br> `attunement`<br> `cost`<br> `options_cost`<br> `note_cost`<br> `weight`<br> `options_weight`<br> `note_weight`<br> `settings`<br> `note_settings`<br> `variant`<br> `note_variant`<br> `tags`<br> `description` (required) | `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `true`/`false` (default)<br> `0` (default)/`#`/`Varies`/`Priceless`<br> `#`, `#-#`<br> `prose`<br> `0` (default)/`#`/`Varies`<br> `#`, `#-#`<br> `prose`<br> `prose`<br> `prose`<br> `true`/`false` (default)<br> `prose`<br> `prose`<br> `prose` |
| Monsters | `name` (required)<br> `size` (required)<br> `swarm`<br> `rename_swarm`<br> `type` (required)<br> `note_type`<br> `alignment` (required)<br> `ac` (required)<br> `initiative`<br> `hp` (required)<br> `speed` (required)<br> `str` (required)<br> `dex` (required)<br> `con` (required)<br> `int` (required)<br> `wis` (required)<br> `cha` (required)<br> `saves`<br> `skills`<br> `resistances`<br> `vulnerabilities`<br> `immunities`<br> `gear`<br> `senses`<br> `languages` (required)<br> `cr` (required)<br> `settings`<br> `tags`<br> `flavor`<br> `traits`<br> &emsp;`- trait_#`<br> &emsp;`description`<br> `actions`<br> &emsp;`- action_#`<br> &emsp;`description`<br> `bonus_actions`<br> &emsp;`- bonus_action_#`<br> &emsp;`description`<br> `reactions`<br> &emsp;`- reaction_#`<br> &emsp;`description`<br> `intro_charged_actions`<br> `charged_actions`<br> &emsp;`- charged_action_#`<br> &emsp;`description`<br> `intro_legendary_actions`<br> `legendary_actions`<br> &emsp;`- legendary_action_#`<br> &emsp;`description`<br> `intro_regional_effects`<br> `regional_effects`<br> &emsp;`- regional_effect_#`<br> &emsp;`description`<br> `outro_regional_effects` | `prose`<br> `prose`<br> `true`/`false` (default)<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `#`<br> `prose`, `+/-# (#)`<br> `prose`, `+/-# (#d# +/- #)`<br> `prose`<br> `#`<br> `#`<br> `#`<br> `#`<br> `#`<br> `#`<br> `Str`, `Dex`, `Con`, `Int`, `Wis`, `Cha`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `None`, `#`<br> `prose`<br> `prose`<br> `prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> `prose` |
| Species | `name` (required)<br> `article`<br> `description` (required)<br> `age` (required)<br> `type` (required)<br> `size` (required)<br> `speed` (required)<br> `parent`<br> `evolution`<br> `note_evolution`<br> `alteration`<br> `settings`<br> `tags`<br> `traits`<br> &emsp;`- trait_#`<br> &emsp;`description` | `prose`<br> `a`/`an` (defaults to either based on `name`'s first letter)<br> `prose`<br> `prose`<br> `prose`<br> `prose`, `SIZE (about #–# feet tall)`<br> `prose`, `SPEED feet`, `SPECIAL_SPEED equal to your Speed`<br> `prose`<br> `true`/`false` (default)<br> `prose`<br> `true`/`false` (default)<br> `prose`<br> `prose`<br> `—`<br> &emsp;`prose`<br> &emsp;`prose`<br> |
| Spells | `name` (required)<br> `level` (required)<br> `school` (required)<br> `esoteric`<br> `classes` (required)<br> `casting_time` (required)<br> `condition`<br> `ritual`<br> `range` (required)<br> `components` (required)<br> `material`<br> `duration` (required)<br> `concentration_max`<br> `settings`<br> `note_settings`<br> `tags`<br> `description` (required) | `prose`<br> `Cantrip`/`#`<br> `prose`<br> `true`/`false`<br> `prose`<br> `prose`<br> `prose`<br> `true`/`false` (default)<br> `prose`<br> `V`, `S`, `M`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose` |

# Rules
- Entries are separated by a line that is exactly `---`. To include a horizontal line in a description, use `***`; never use `---`.
- One `key: value` per line. Field names are all lowercase (letters, numbers, underscores). Every other line continues the field above, so a description line starting with a lowercase word and a colon (i.e., `note: ...`) unintentionally becomes a new field; capitalized words (i.e., `Resistances: ...`) circumvent this.
- Values are whitespace-trimmed, so a leading space is lost. A field glued onto other text (`condition`, `note_rarity`) must supply its own leading punctuation whenever necessary.
- Do not write `{{` or `{%` in entries. Those are processed as Liquid and will break the template reader.
- Lists and tags are comma-separated. Do not put a comma inside parentheses in such a field (i.e., `Components: V, S` breaks into two items).
- Write cost and weight as plain numbers (no commas).
- Having at least one `options_KEY` (i.e.,  `options_rarity`) field produces an entry on a search table, though any other missing keys are shown in red.
- `options_cost` and `options_weight` list amounts or ranges (i.e., `50, 200, 3-36`). A Min/Max filter keeps the entry if any amount or range overlaps.
- Entry names must be unique within a search table. Each row's `id` is its slugified name, and links, deep links, and search results rely on it. Two names that slugify the same break these functions.

## Appended Fields
Some fields are added to the end of other text exactly as written, with no automatic space, comma, or semicolon.

| Field | Example |
| :---: | :--- |
| `condition` (for spells) | `condition: , which you take when you are hit by an attack roll` |
| `note_rarity` (for items) | `note_rarity: ; See table` |

If an item has `attunement: true` and a `note_rarity`, begin the note with its own punctuation (`; See table`), giving `(Requires Attunement; See table)`. Without the punctuation, you get `Requires AttunementSee table`. When `attunement: false`, the note stands alone (`See table`, giving `(See table)`).

Not every `note_KEY` field works this way. `note_category` (items) and `note_type` (monsters) get their parentheses from the template, so write only the words (`note_type: Welterbeast`, not `note_type: (Welterbeast)`).

## Links
Links can be included in entries by writing `[[NAME|DISPLAY_NAME]]`. To link to entries on different search tables, use `[[TABLE_NAME:NAME|DISPLAY_NAME]]`.

## Named Lists
Species `traits` and monster `traits`, `actions`, etc. use indented list items. The first key's value is the item's title.

```text
actions:
- action_1: Multiattack
  description: The creature makes two Claw attacks.
- action_2: Claw
  description: *Melee Attack Roll:* +4, reach 5 ft. *Hit:* 6 (1d6 + 3) Slashing damage.

  A second paragraph can follow after a blank line.
```

Indent anything starting with `- ` inside a description by two spaces, or it is read as a new item.

## Plurals
If a word (like a creature type) has a plural that isn't just "-s", add the unique plural to `_data/plurals.yml`, so it can render as that in an entry.

## Searchable Text
To make its text searchable from the search bar, add the key to `search_fields` (prose fields only) in the table's `.yml` file (`_data/tables/`). `name` and `description` are searchable by default, so don't add those.

## Stat Block Sections
1. Add `key|Heading` to `ms_section_defs` in `_includes/table/templates/monster.md`.
2. In the entries, use a named list under that key.
3. Add the key to `search_fields` in `_data/tables/monsters.yml`.