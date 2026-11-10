# Entry Format (`_entries.md`)

`_entries.md` is **not YAML**. A tiny Liquid parser (`parse-entry.html`) reads it, so YAML quoting rules do not apply.

```text
name: Bloodletting
level: 1
school: Evocation
classes: Cleric, Druid, Warlock
casting_time: Action
range: 60 feet
components: S, M
material: a metal knife and a bowl
duration: Concentration
concentration_max: 1 minute
tags: Damage, Esoteric, Upcast
description: You cause a bleeding cut to suddenly appear on a creature within range.

A second paragraph is fine; it just continues the field above.

---

name: Next Entry
...
```

## The rules

- Entries are separated by a line that is exactly `---`. Never use `---` inside a description; use `***`.
- One `key: value` per line. Field names are **all lowercase** (letters, digits, underscores). Every other line continues the field above. So a description line starting with a lowercase word and a colon (`note: ...`) silently becomes a new field. Capitalized `Resistances:` is fine.
- Values are whitespace-trimmed, so a leading space is lost. A field glued onto other text (`condition`, `note_rarity`) must supply its own leading punctuation (see below).
- Do not write `{{` or `{%` in entries. Includes are processed as Liquid.
- Lists are comma-separated. Do not put a comma inside parentheses in a list field (`Medium (4–5 ft, stocky)` breaks into two items).
- Write cost and weight as plain numbers (no thousands commas).
- `tags`: comma-separated, shown in the popup.
- `options_KEY` (like `options_rarity`): other values the entry counts as, for search and filters. Excluding hides the entry only if all its values are excluded.
- `options_cost` and `options_weight` list amounts or ranges, like `50, 200, 3-36`. A slider or Min/Max filter keeps the entry if any amount or range overlaps.
- Entry names must be **unique within a table**: each row's `id` is its slugified name, and links, deep links, and search results rely on it. Two names that slugify the same (`Bob's` and `Bob’s`) collide.

## Appended fields (you supply the punctuation)

Some fields are added to the end of other text exactly as written, with no automatic space, comma, or semicolon. The template cannot know what punctuation the sentence needs.

| Field | Appended to | Example |
|---|---|---|
| `condition` (spells) | the casting time | `condition: , which you take when you are hit by an attack roll` |
| `note_rarity` (items) | the parenthetical after the rarity | `note_rarity: ; See table` |

If an item has `attunement: true` and a `note_rarity`, begin the note with its own punctuation (`; See table`), giving `(Requires Attunement; See table)`. With no attunement the note stands alone (`See table`, giving `(See table)`). Without the punctuation you get `Requires AttunementSee table`.

Not every `note_` field works this way. `note_category` (items) and `note_type` (monsters) get their parentheses from the template, so write only the words (`note_type: Dinosaur`, not `note_type: (Dinosaur)`).

## Named lists (traits, actions, ...)

Species `traits` and monster `traits`, `actions`, and so on use indented list items. The first key's name is ignored (`trait_1`, anything); its value is the item's title.

```text
actions:
- action_1: Multiattack
  description: The creature makes two Claw attacks.
- action_2: Claw
  description: *Melee Attack Roll:* +4, reach 5 ft. *Hit:* 6 (1d6 + 3) Slashing damage.

  A second paragraph can follow after a blank line.
```

Indent anything starting with `- ` inside a description by two spaces, or it is read as a new item.
