---
name: foundry-adventure-prep
description: RETIRED 2026-11-17. Dan now runs adventures on D&D Beyond Maps; use ddbm-adventure-prep for adventure prep. Use this skill ONLY when Dan explicitly says the adventure is for Foundry VTT ("prep this for Foundry", "Foundry bundle"). It layers the Foundry-specific steps (grid settings, compendium actors, journals, Adventure Bundler export) on top of ddbm-adventure-prep's shared workflow and scripts.
---

# Foundry adventure prep (retired)

**Retired 2026-11-17.** Dan moved his games to D&D Beyond Maps, so the default is `ddbm-adventure-prep`. This skill is kept in case Foundry comes back. Use it only when Dan names Foundry.

## How this skill works now

The shared workflow lives in `ddbm-adventure-prep`: Read its `SKILL.md` (`../ddbm-adventure-prep/SKILL.md` from this directory) and follow Steps 1–6 there. The scripts live there too (`../ddbm-adventure-prep/scripts/`); wherever that skill says `<skill>\scripts\`, use its directory. Adventure folders are the same (`D:\FoundryVTT\Data\img\adventures\<CODE> <Title>\`), so one folder serves both VTTs.

Then apply the Foundry differences below in place of the DDBM-specific parts.

| Thing | Path | Notes |
|---|---|---|
| Foundry data root | `D:\FoundryVTT` | Authoritative: `dataPath` in `D:\FoundryVTT\Config\options.json`. Contains `Data\`, `Backups\`, `Logs\` |
| Local working worlds | `D:\FoundryVTT\Data\worlds\` | Dan builds scenes, actors, and journals here by hand |
| **Finished bundles** | `D:\Downloads\Foundry Transfer\` | Adventure Bundler exports, one `.zip` per completed adventure. A zip here means the adventure is done, past prep |
| Stale docs | `C:\Users\decha\AppData\Local\FoundryVTT\PREP-NOTES.md` | An older write-up. Its transfer path `D:\downloads\FoundryTransfer\` is wrong (the real folder has a space) |

**Two stages, don't conflate them:** *prepped* means the folder exists with its Prep Doc. *Finished* means Dan built it in Foundry and exported a bundle to `Foundry Transfer`.

## Foundry differences, by step

**Step 2 (folder).** The `.webp` copies are what Foundry scenes use. Upload limits don't apply. The `(GM)` copies are fine in the folder; scenes use the player copies.

**Step 3 (grids).** The only numbers Foundry needs are **Grid Size (px)** and the **Offset (H/V px)**. Everything else is constant: Square, 5 ft, padding 0.25. When the measured size isn't a whole number, give the nearest Grid Size plus an image scale (GAMEJAM-01's `TC_ItW Forest` maps: 70 px with the image scaled to 0.971; LOOSE series: 50 px scaled about 1.004). "Confirmed" means Dan lined it up with Foundry's ruler tool: SHIFT+wheel scales the image, ALT+wheel changes grid size, arrow keys shift the offset.

**Step 4c (stock vs homebrew)** doesn't apply. Dan drags actors from the DDB Monsters compendium and edits them in Foundry.

**Step 5 (Prep Doc).** Same sections, with these swaps:
- **Overview:** the blurb seeds the Bundler export (it becomes the adventure description, and the "A Two-Hour…" line becomes the caption).
- **Maps:** the column is `Foundry file` (the `.webp`); the Grid column gives Grid Size, scale and offset.
- **Base blocks:** the last column says "Drag from the compendium" (plus any edits) instead of stock token / homebrew.
- **Stat blocks (importer text):** module-custom blocks as plain text in ```text blocks, for pasting into an importer. No homebrew field sheet.
- **Rolltable: <Name>:** note that the table *could* be a Foundry Rolltable, but don't build one unless asked.
- **Reward: <Item Name>:** the heading matches the Foundry journal-page name.

**Step 6 (hand-off).** What Dan does in Foundry (don't do it for him, but know it so the Prep Doc serves it). He works in a **local** working world, because the DDB Monsters compendium is local-only and Bundler doesn't embed assets from Forge-hosted worlds.
- **Scenes:** a `!Cover` scene set active (the player landing screen), plus the battle-map scenes. Walls and vision only for complex maps; simple ones stay fully visible.
- **Actors:** dragged from the DDB Monsters compendium into an adventure folder, tweaked per the modifications, with Tokenizer tokens.
- **Journals:** a GM journal named after the adventure (with `Reward: <item>` pages), plus an **empty-by-design** `<Adventure> (player)` journal (Observer for everyone). He drags entries into the player journal during play, so an empty player journal isn't a gap.
- **Pasting:** Foundry's default journal editor strips Markdown `*`/`**` on paste; he re-applies them or sets the page format to Markdown.
- **Export:** Adventure Bundler (v0.2.5) to `D:\Downloads\Foundry Transfer\<CODE> <Title>.zip`, then import on the server.
- **After export:** in `C:\Users\decha\dev\P4ND0-bot`, run `uv run python scripts/update_prepped.py` and commit `prepped_adventures.json`, so `/wishlist` knows the adventure is ready to run. Add the zip to its `SKIP` or `BUNDLES` map if it's a one-off or a multi-adventure bundle.
