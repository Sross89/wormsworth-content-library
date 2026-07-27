# Wormsworth's Content Library

Shared content for Wormsworth's suite of Foundry VTT modules. This module ships no code
of its own -- just three compendium packs that other modules (starting with
[npc-generator](https://github.com/Sross89/npc-generator)) can point at.

## What's inside

- **Humanoid Templates** (Actor pack, 21 documents) -- role/profession NPC stat blocks
  adapted from the D&D 5e SRD 5.1 (Commoner, Bandit, Guard, Mage, Acolyte, and 16 more).
  See `NOTICE.md` for the required CC-BY-4.0 attribution.
- **Trinkets & Oddities** (Item pack, 112 documents) -- small flavorful objects meant as
  DM improv hooks, not mechanical loot.
- **Flavor & Name Tables** (RollTable pack, 20 tables) -- quirks, ideals, bonds, flaws,
  15 race-specific name lists plus a generic fallback, and the trinket-drawing table.

## Using this in your own module

Any module can link to these packs the same way it would link to any other installed
compendium -- there's nothing library-specific about how Foundry reads them. Look up
compendium documents by pack collection id (`wormsworth-content-library.templates`,
`.items`, `.tables`) and by document name within a pack, the same way you'd reference any
other compendium.

## Editing content

Everything here is authored as plain JSON under `packs/_source/`, compiled into the
shippable LevelDB packs under `packs/` via `@foundryvtt/foundryvtt-cli`:

1. Edit the relevant JSON file(s) under `packs/_source/<pack-name>/`.
2. Run `npm run build:packs`.
3. Reload the world in Foundry (or reopen the compendium) to see the change.

**If you add or copy in a new Actor/Item with embedded items or effects**: every embedded
document needs a `_key` field consistent with its *current* `_id` (e.g.
`!actors.items!<actorId>.<itemId>`), not a stale one left over from wherever the JSON
originally came from. The compiler trusts `_key` literally as the storage location and
silently corrupts the hierarchy if it's stale or missing -- see the git history for
`scripts/build-packs.mjs`'s neighboring source for the exact bug this caused during
development, if you want the full story.

## License

Code and original authored content (tables, trinkets): MIT, see `LICENSE`. The 21
SRD-derived template actors: CC-BY-4.0, see `NOTICE.md`.
