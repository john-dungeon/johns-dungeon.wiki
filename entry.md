# Search Table Entries

## Primary Workflow
1. Open the table's `_entries.md`.
2. Add a line `---` after the last entry, then add the new entry's fields. The spell table's entries and fields are used as an example, but all search tables follow the same basic structure.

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
4. Use only listed tags from the table's `tags` list. Do not include auto-tags; they will apply automatically if their conditions are met. New tags and auto-tags can be added to `tags` and `auto_tags`, respectively, in the table's `.yml` file (`_data/tables/`).
5. If a field is appended to other text (`condition`, `note_rarity`), start it with its own punctuation (i.e., ", which you take when you are hit by an attack roll or targeted by the Magic Missile spell").

## Fields
| Search Table | Fields | Options |
| :---: | :--- | :--- |
| Feats | `name`<br> `category`<br> `prerequisite`<br> `repeatable`<br> `tags`<br> `description` | `prose`<br> `prose`<br> `prose`<br> `true`/`false`<br> `prose`<br> `prose` |
| Items | `name`<br> `prefix_category`<br> `category`<br> `note_category`<br> `rarity`<br> `options_rarity`<br> `note_rarity`<br> `attunement`<br> `cost`<br> `options_cost`<br> `note_cost`<br> `weight`<br> `options_weight`<br> `note_weight`<br> `settings`<br> `note_settings`<br> `variant`<br> `note_variant`<br> `tags`<br> `description` | `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `prose`<br> `true`/`false`<br> `None`/`#`/`Varies`/`Priceless`<br> `#`/`#-#`<br> `prose`<br> `#`/`Varies`<br> `#`/`#-#`<br> `prose`<br> `prose`<br> `prose`<br> `true`/`false`<br> `prose`<br> `prose`<br> `prose` |
| Monsters |  |  |
| Species |  |  |
| Spells |  |  |

## Rules
- Entries are separated by a line that is exactly `---`. To include a horizontal line in a description, use `***`; never use `---`.
- One `key: value` per line. Field names are all lowercase (letters, numbers, underscores). Every other line continues the field above, so a description line starting with a lowercase word and a colon (i.e., `note: ...`) unintentionally becomes a new field; capitalized words (i.e., `Resistances: ...`) circumvent this.
- Values are whitespace-trimmed, so a leading space is lost. A field glued onto other text (`condition`, `note_rarity`) must supply its own leading punctuation whenever necessary.
- Do not write `{{` or `{%` in entries. Those are processed as Liquid and will break the template reader.
- Lists and tags are comma-separated. Do not put a comma inside parentheses in such a field (i.e., `Components: V, S` breaks into two items).
- Write cost and weight as plain numbers (no commas).
- Having at least one `options_KEY` (i.e.,  `options_rarity`) field produces an entry on a search table, though any other missing keys are shown in red.
- `options_cost` and `options_weight` list amounts or ranges (i.e., `50, 200, 3-36`). A Min/Max filter keeps the entry if any amount or range overlaps.
- Entry names must be unique within a search table. Each row's `id` is its slugified name, and links, deep links, and search results rely on it. Two names that slugify the same break these functions.

### Appended Fields
Some fields are added to the end of other text exactly as written, with no automatic space, comma, or semicolon.

| Field | Example |
| :---: | :--- |
| `condition` (for spells) | `condition: , which you take when you are hit by an attack roll` |
| `note_rarity` (for items) | `note_rarity: ; See table` |

If an item has `attunement: true` and a `note_rarity`, begin the note with its own punctuation (`; See table`), giving `(Requires Attunement; See table)`. Without the punctuation, you get `Requires AttunementSee table`. When `attunement: false`, the note stands alone (`See table`, giving `(See table)`).

Not every `note_KEY` field works this way. `note_category` (items) and `note_type` (monsters) get their parentheses from the template, so write only the words (`note_type: Welterbeast`, not `note_type: (Welterbeast)`).

### Named Lists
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

### Plurals
If a word (like a creature type) has a plural that isn't just "-s", add the unique plural to `_data/plurals.yml`, so it can render as that in an entry.

### Searchable Text
To make its text searchable from the search bar, add the key to `search_fields` (prose fields only) in the table's `.yml` file (`_data/tables/`). `name` and `description` are searchable by default, so don't add those.

### Stat Block Sections
1. Add `key|Heading` to `ms_section_defs` in `_includes/table/templates/monster.md`.
2. In the entries, use a named list under that key.
3. Add the key to `search_fields` in `_data/tables/monsters.yml`.