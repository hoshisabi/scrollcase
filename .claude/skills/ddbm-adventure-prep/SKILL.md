---
name: ddbm-adventure-prep
description: Prep a published adventure module (DMsGuild/AL PDF, any line: PS-DC-PUB, FR-DC, CCC, DDAL…) for running on D&D Beyond Maps. Builds the adventure folder under D:\FoundryVTT\Data\img\adventures (PDF copy, !Cover.webp, player maps ready to upload, grid measured) and writes a "Prep Doc.md" (overview, timing, maps, monsters with stock-token vs homebrew field sheets, scaling, tables, handouts, rewards, gold), all transcribed verbatim. Use when Dan hands over a module PDF or maps zip and says "prep today's adventure", "prep this", "get this ready for the VTT" or "for DDB/Maps", or names an adventure code he's about to run, even without saying "skill". If he explicitly says Foundry, use foundry-adventure-prep instead.
---

# D&D Beyond Maps adventure prep

Dan runs AL one-shots on **D&D Beyond Maps** (DDBM), usually at the **Wednesday 7pm PandoDnD** drop-in game and often prepped the same day. "Prepping an adventure" means turning a DMsGuild download into an on-disk folder of maps ready to upload, plus a `Prep Doc.md` he works from while setting up Maps and running the game.

This replaced Foundry VTT on 2026-11-17. The Foundry workflow is kept, retired, in `foundry-adventure-prep`, which uses this skill's steps and scripts plus a Foundry tail. Folders still live under the Foundry data path, so either VTT can use them.

This is **mechanical extraction, not creative planning.** Don't ask about story, framing, series arcs, or AL tier and levels: characters are portable, and drop-in players bring whatever fits. Transcribe the module; don't redesign it. Flag oddities to Dan rather than fixing them.

## Where things live

| Thing | Path | Notes |
|---|---|---|
| **Adventure asset folders** | `D:\FoundryVTT\Data\img\adventures\<CODE> <Title>\` | One per adventure, flat (no subfolders). Siblings show the naming convention across every line. The path is from the Foundry era and stays put |
| Downloads (PDFs, map zips) | `D:\Downloads\` | DMsGuild files carry a numeric prefix (`1533714-`, `2571479-`) that is a download/vendor id, **not** the product id |
| **AL module library** | `H:\My Drive\AL\Adventures-FR-Official\<Season>\` (DDAL, DDEP, DDIA by season), `H:\My Drive\AL\Adventures-FR-Community\` (DC, CCC) | Check here as well as Downloads. File names drop the zero (`DDAL6-01 - <Title>.pdf`) where the module prints `DDAL06-01` |
| Old download archive | `\\blueglow\mondo\Users\decha\Downloads\Adventure League\` | A 2019 archive by season with map packs and certs. blueglow is usually powered off, so ask Dan. Copy anything H: is missing into the matching H: folder |
| DDB proxy | `http://blueglow:3000`, falling back to `http://localhost:3000` (`C:\Users\decha\dev\ddb-proxy`, `node index.js`); `ddb_client.py` picks whichever answers `/ping` | For stat-block lookups (Step 4b) and checking homebrew templates. Cobalt token: scrollcase `.env` |
| Foundry-era bundles | `D:\Downloads\Foundry Transfer\` | Adventure Bundler exports, one `.zip` per adventure built in Foundry. A zip here means it was already built (and likely run) in Foundry |
| Adventure catalog (rich) | `C:\Users\decha\dev\al_adventure_catalog\maintaindb\_dc\*.json` | `code`, `title`, `authors`, `level_range`, `apl`, `tiers`, `season`, `hours`, `url` (affiliate link already included) |
| Adventure catalog (flat) | `C:\Users\decha\dev\al_adventure_catalog\assets\data\catalog.json` | `{adventures:[{c: code, n: title, i: product id, a: authors, …}]}`; URL = `https://www.dmsguild.com/product/{i}/?affiliate_id=171040` |
| Scripts | `<this skill dir>\scripts\` | Run via `uv run --with …` (never bare `python`) |

**Check before starting:** an existing folder means update it rather than rewrite. A Foundry-era folder's Prep Doc is retargeted in place: swap the Foundry wording for the DDBM sections below and keep the rest (FR-DC-LOOSE-003 was the first, 2026-11-17). An existing bundle zip means it was built in Foundry; ask whether it's being re-run.

## Step 1: Identify the module and its files

- Find the PDF and companions in `D:\Downloads` and the AL library on H:. Glob by code (with and without the zero: `DDAL6-01`, `DDAL06-01`) or title fragments. Expect some mix of:
  - the adventure PDF, sometimes `(FULL_VERSION)` alongside a `(DM_Guide_Maps_Print-Friendly)` PDF
  - map zip(s), e.g. `…PS-DC-PUB-13_to_16_Maps_etc.zip` covering several adventures, or `…MAPS_A-D.zip` **plus** a `…(DM_Copy).zip`
  - official DDAL: a `(Digital Map Pack).zip` of one-map **PDFs** and/or a `Deluxe Maps.pdf` (usually the same maps), a `(CERT).pdf`, and Fantasy Grounds `.mod` files (ignore)
  - loose map JPGs/PNGs, VTT token assets (e.g. `…(Token_Asset_for_VTT_25x25).png`), and regional handout maps
- Catalog lookup for the header line: grep `maintaindb\_dc` for the code **or the title** (codes drift: the catalog has `FR-DC-LOOSE-01` where the PDF says `-001`), then read the record with `jq`. Fall back to `catalog.json`. **The PDF's printed code wins** for the folder name; note any catalog mismatch.
- Folder name: `<CODE> <Title>`, both as printed in the module (e.g. `PS-DC-PUB-15 Spider Hunt`, `FR-DC-GAMEJAM-01 Only (Peacock) Fans`).

## Step 2: Build the folder

```
uv run --with pymupdf --with pillow python "<skill>\scripts\prep_adventure.py" --pdf "<pdf>" [--name "<CODE> <Title>"] [--zip "<zip>" ...] [--zip-match "<regex>"] [--maps "<img>" ...] [--cover pdf|<image>|none] [--dry-run]
```

- It copies the PDF (never moves it), extracts or copies maps flat, writes a `.webp` beside each original (quality 80, about 4× smaller), and renders `!Cover.webp`. It's idempotent.
- PS-DC-PUB filenames parse automatically, and the multi-adventure zip is filtered to that number. **Every other line needs `--name`.**
- **Upload limits:** Maps takes JPG, PNG or WebP up to about 10 MB per file; custom map uploads need Master Tier. Very large pixel dimensions can fail even under 10 MB (a forum report: 17664 × 22784 uploaded, 20480 × 25600 didn't). Flag any map file over 10 MB and point to its `.webp`, or make a downscaled copy.
- **Pass the clean/player map zip, not the `(DM_Copy)` one.** DM copies have area labels and "ADD VTT TOKEN" notes burned into the art, and players see everything on the uploaded map. Keep DM copies in the folder as `(GM)` references for Dan to open locally; never mark them for upload.
- Include token assets and regional or handout maps via `--maps`.
- **No map download at all?** As a last resort, rip maps from the PDF:
  `uv run --with pymupdf --with pillow --with numpy python "<skill>\scripts\pdf_assets.py" images "<pdf>" "%TEMP%\<code>-imgs"`
  Look at the candidates, then feed the keepers in via `--maps`, renamed to display names (`Luskan Market.png`).
- **Maps supplied as PDFs** (official DDAL map packs, `Deluxe Maps.pdf`): the script only takes images, so run `pdf_assets.py images` on the map PDF the same way. Name keyed versions `<Map> (GM)` and B&W versions `<Map> (B&W)`. Dan likes the map-pack PDF copied into the folder too, via `--pdf`.
- **GM markers printed on a map** (room letters, spawn letters, "Party Start" boxes): make a player copy with the markers painted over and the grid redrawn in the sampled line colour and width (Pillow). Keep the marked one as `<Name> (GM)`, and record marker positions as grid squares in the Prep Doc for token placement.
- **Map transforms the text asks for:** read the adventure's map notes. It may call for a rotation to match the printed appendix, or a doubled grid ("34 × 44"), which is a grid setting at upload, not a resize. For tall portrait battle maps, offer a landscape `(Rotated)` variant, since landscape reads better on a monitor.
- **Cover:** always **Read `!Cover.webp` to confirm it's really the cover.** Sources, in order: the PDF front page (the default, usually right), then the DMsGuild product page, then ask Dan. Official DDAL front pages are the AL-logo title page with no art. That page is the cover. **Never scrape DMsGuild.** Open the product page in the browser, have Dan save the image, then rerun with `--cover "<that image>"`. On DDBM the cover is optional, uploaded as an ungridded landing map.
- **Verify, don't trust:** list the folder with sizes and webp dimensions (the script prints this).

## Step 3: Grids (a toolbox; Dan finishes by eye)

```
uv run --with pymupdf --with pillow --with numpy python "<skill>\scripts\pdf_assets.py" grid --preview "%TEMP%\grid" "<map.webp>" ...
```

- It measures **X and Y independently** (rectangular grids exist) and reports px/square, offset, square count, and signal strength. `--preview` writes an overlay PNG; **look at it** before reporting.
- Maps doesn't draw a grid onto the art; its upload flow has a **grid-alignment step** that matches Maps' grid to the one printed on the map. So the number that matters most is the **square count** (columns × rows), then px/square and offset as a cross-check.
- **Grid scale is per map pack, not per adventure.** Never extrapolate a confirmed value from one map to another in the same zip. In GAMEJAM-01 the Docks were 140 px/square, but the `TC_ItW Forest` maps measured about 71.6.
- The PS-DC-PUB series is about **70 px/5 ft**, even when the image isn't an exact multiple (Spider Hunt is 1118 × 1538).
- Alternating cell widths (50/51 px, as on the LOOSE series) mean a fixed grid drifts slightly across the map. Say so, so Dan aligns from the middle.
- **Read the map's own scale legend.** Hand-drawn graph-paper maps (Season 6) can print `□ = 10 feet` on one map and 5 ft on another in the same adventure. On a 10-ft map the VTT grid is half the paper square.
- For weak signal (painted or gridless maps), use the filename or credits (`16x22`, `22x17`, `72 DPI`) or a square count from the text. Overview and town maps with scale bars (200 ft) aren't gridded: say so.
- Report values as **measured, not confirmed**. Write "confirmed" only after Dan has lined the grid up in Maps.

## Step 4: Read the module (layout analysis before vision)

- Text: `pdf_assets.py text "<pdf>" "%TEMP%\<code>.txt"`, then read it fully. Use PyMuPDF, not pypdf, which breaks DMsGuild PDFs into one word per line.
- Layout manifest: `uv run --with pymupdf python "<skill>\scripts\analyze_layout.py" "<pdf>"` (`--json` is also available). It finds shaded sidebars (labelled `npc`, `callout`, `modifier`, or `boilerplate`, with body text and the nearest heading), lists which pages actually need vision (cover, map, modifier boxes beside stat blocks), cross-checks creatures named in "Adjusting the Scene" against stat blocks, and flags player-handout appendices and "Roll a dX" tables.
  - **It's tuned to the PS-DC-PUB template and fails safe elsewhere.** "0 boxes" on an unfamiliar template means the template wasn't scanned, not that nothing is there. GAMEJAM-01's coral `<Creature> (<Flavor>) MODIFICATIONS` boxes, one per stat block in a Creature Statistics appendix, were missed entirely at first. On a new template, page through the stat-block appendix by vision.
  - Treat each QA "missing stat block" flag as something to **verify**: it may be a reflavoured block, a plain Monster Manual lookup, or a genuine omission to prep.
- **Official DDAL template (seen in Season 6; earlier seasons are likely the same or harder to parse):** every heading, stat-block name, and sidebar title is drawn as graphics, so the text layer has none of them. Stat blocks extract nameless (just "Small humanoid (kobold), lawful evil"), and `analyze_layout.py` finds the sidebars but no headings. Render every page (`pdf_assets.py render "<pdf>" "%TEMP%\<code>-pages"`, 75 dpi reads fine) and read headings and names from the images, with the extracted text alongside for the verbatim wording.
- Vision-read only the pages that need it: render with PyMuPDF (`page.get_pixmap(dpi=…)`) and Read the PNG. The cover is usually a flattened image with no text layer, so transcribe the Overview from the rendered cover.
- A sidebar is often **repeated beside each affected stat block with different scope wording**. Take the union (Spider Hunt: "drow and driders" on one page, "the drow" on the next, so all three drow blocks). Ask Dan only when the instances genuinely conflict. If you can't attribute a sidebar, include it near the monster list anyway.

## Step 4b: 2014 stat blocks → 2024

Dan runs 2014-era modules with 2024 rules. Early modules often reskin a stock block: they rename it, change the size and HP dice, adjust a score or two, swap a weapon, and add race traits. The module's "Winged Kobold (Urd) Spy" is the Spy made Small, winged, and kobold.

- **Find the base.** `uv run --project C:\Users\decha\dev\scrollcase python "<skill>\scripts\ddb_monsters.py" search <likely base names>` lists DDB matches with source, legacy flag, and ability scores. A matching or nearly matching score array is the tell. Then `show <id> ...` for the 2014 block (legacy) and the 2024 one (source "Monster Manual", not legacy).
- **Reskin of a stock block:** write a **2024 conversion**. Start from the 2024 base block and carry over the module's changes, plus what follows from them: AC, initiative, attack and damage bonuses, skills, passive Perception. Added traits take their 2024 wording (Sunlight Sensitivity now covers all ability checks). Note what the 2024 base changes compared with the module's version (the 2024 Spy trades Multiattack and Sneak Attack for poison damage on every hit; the 2024 Scout loses Keen Hearing and Sight).
- **Custom NPCs with no 2024 base** stay as printed. Sik'garuk, for example, is a *Volo's* scale sorcerer raised to CR 3, and 2014-format spellcasting still runs fine at a 2024 table.
- ***Volo's* and *Mordenkainen's* creatures** were updated in *Monsters of the Multiverse*, and those versions can differ from what the module uses (Kobold Inventor's INT, the scale sorcerer's spell list). When module text depends on a specific ability, such as the inventor's rot grub pot, use the module's block.
- **Stock creatures with a 2024 Monster Manual version** (dire wolf, giant weasel, insect swarms): use DDB's 2024 block, with no conversion needed.
- Conversions aren't module text. Label each one `(2024 conversion)`, keep the verbatim 2014 block too, and put a base-block table first (module creature | 2014 base | 2024 base | module's changes carried over).

## Step 4c: Stock token or homebrew

Every creature in the encounter is either a **stock token** (Dan picks it from the Maps Token Browser as is) or **homebrew** (Dan builds it in DDB first; homebrew monsters need Master Tier and then show up in the Token Browser).

- **Stock token:** the DDB block matches the module's closely enough to run. Small printed differences (a dropped skill, an odd passive Perception) go in the base-block table and Errata, not homebrew.
- **Homebrew:** the module changes something that matters at the table: a new action or trait, different damage, different AC/HP. Reskins (Step 4b) and module-custom blocks land here.
- DDB builds homebrew from a template: Homebrew → Monsters → **Create a Monster**, choosing a stock monster; DDB saves the copy right away as `COPY_OF_<name>`. **Copying needs the template's source owned on DDB.** Check with `ddb_monsters.py show <id>`: full text back with Dan's cobalt token points to access. Say it's unconfirmed in the UI, and if a template isn't accessible, fall back to a creature-type template with the full block typed in.
- Say which homebrew each party strength needs, so Dan builds only what tonight's table uses.

## Step 5: Write `Prep Doc.md`

### Verbatim rule: fix the presentation, never the words
Reproduce game text exactly. **Don't** reword, paraphrase, drop or add words, "fix" typos, or change inline capitalization. Spider Hunt's "When spell is copied in this way", "monsterous", and "Optimised" all stay as printed. The only allowed changes:
- ALL-CAPS titles become Title Case headings
- hard-wrapped lines are rejoined into paragraphs (keeping real paragraph breaks)
- the type/rarity line goes in italics, keeping its printed capitalization
- named minor-property labels are bolded (`**Harmonious.**`)
- a pure-flavor paragraph may optionally be italicized

If something looks wrong, leave it and flag it (Errata section, or tell Dan). Dan pastes this text into DDB homebrew fields and reads it at the table, so it must match the book.

**Leave out read-aloud boxed text and scene-by-scene walkthroughs**, since Dan runs those from the PDF.

### Sections, in order (include only what the module has)

```markdown
# <CODE>: <Title> — Prep Doc

<CODE> · <Setting (City/Plane)> · Tier N · APL N · by <Author> · [DM's Guild](<catalog url>)

## Overview
Front-page text verbatim: title lines, blurb, the "A Two-Hour Adventure for…" line, **Content Warning:**.
**Structure:** one bullet per part (what happens, what's a fight or puzzle, story objectives). Series or sequel notes if relevant.

## Timing
The module's per-part estimates ("Estimated Duration: 30 minutes") turned into clock times from the session start
(PandoDnD: Wednesday 7:00 PM, on D&D Beyond Maps; ask if it's a different game). Checkpoints to steer pace, not a script.
| Part | Est. | Start | Be here by |
If the module gives no per-part durations, split its total by part weight and say so.

## Maps
In this folder: `<full folder path>`
| Map | Type | Upload to DDB Maps | Pixels | Grid | Original |     <- Original LAST: long source filenames blow out the column width
GM-marked copies get their own row: "GM reference: keep open locally, don't upload".
Grid: square count first ("20 × 20 squares, ~50.2 px/square, offset ≈ 2/1 px").
Italic note: upload limits (any file over 10 MB?), measured vs confirmed grid values, covers vs battle maps vs overview maps,
rotations and doubled grids, token assets.
**Token placement** (column, row from the GM markers), when the module marks positions.

## Monsters
- <Creature> (<NPC name / flavor>) — CR N          (the module's stat-block names)
Mark sidebar-modified creatures with a trailing ` \*`, then a blockquote per sidebar with the modification text.
### <Creature> Modifications              (verbatim, when the module has a Creature Statistics appendix of them)
### Adjusting the Scene — by Party Strength   (strength table plus per-encounter bullets, verbatim)
### Base blocks (checked against DDB)    (Module creature | DDB match | On DDB Maps: **Stock token** or **Homebrew**),
                                          then a line on which homebrew each party strength needs
### Stat blocks (module text)            (module-custom blocks verbatim, in ```text blocks, standard 5e layout;
                                          fill in missing average damage such as "6 (1d6 + 3)" and say so)
### 2024 conversions                     (Step 4b: base-block table, then each converted block labelled "(2024 conversion)")
### D&D Beyond homebrew field sheet      (Step 4c: one entry per homebrew creature, see below)

## Table: <Name> (dX, <when>)            (verbatim table; Dan rolls in DDB's dice and reads the result from here)
## Group Checks / Puzzles               (outcome tables and puzzle answers Dan needs at hand, verbatim)

## Handout: <Appendix Title>           (ASK Dan before making each one. Pure text/table: transcribe as Markdown, blanking
                                        player-fill columns. Render to `Handout - <Title>.webp` only when the layout carries meaning)

## Rewards
### Advancement                        (XP-era modules print XP tables: keep them verbatim under a one-line note that current AL advancement replaces them)
### Reward: <Item Name>
*Type, Rarity (Attunement)*  then the full text verbatim: mechanics, minor properties, flavor, "This item is found in…"

## Gold
The "If found during the adventure the following items are converted to gold…" intro, verbatim if present.
| Item | Gold Value |  ending in **Maximum**, then an italic sanity check that the items sum to it.
If the module prints no total (official DDAL), add it up yourself and say so.
Odd rows are usually legitimate (Spider Hunt's "Reward — 500 gp" is an NPC bounty): keep them, and at most mention them.

**`/rewards` line** (P4ND0-bot): end the Gold section with the `rewards:` argument ready to paste, e.g.
`116.67gp each, ring of protection (guardian), scroll of tongues`. The bot adds the adventure name,
"10 downtime, level if you want it", streaming time, and player mentions itself, so give only gold per
player and the items. Show how to work out gold per player (maximum ÷ party size, or per-player amounts
as the module states them), since the actual amount depends on play.

## Errata                              (truncated tables, missing abilities, inconsistencies)
```

### Homebrew field sheet entries

One per homebrew creature, in this shape (worked example: FR-DC-LOOSE-003's Prep Doc):

````markdown
*How: Homebrew → Monsters → Create a Monster, choosing the listed stock monster as the template. DDB saves the copy
right away as `COPY_OF_<name>`; rename it and change only the fields listed. <access check result>. Homebrew monsters
show up in the Maps Token Browser for the DM. Without a Small Avatar image, the token uses the generic art for its creature type.*

**1. <Module name>:** template *<Stock monster>* (<source>). <Which party strengths use it.>

| Field | Set to |
|---|---|
| Name | <module name> |
| <each changed field> | <value> |

Unchanged from the template: <size, type, alignment, AC, HP, speed, scores, senses, CR…> (so Dan can spot a wrong template).

```text
<text to paste into each changed Traits / Actions / Bonus Actions / Reactions box, verbatim or the labelled 2024 conversion>
```
````

Field names follow the stat block. DDB's exact form labels and order haven't been checked; if Dan reports them, update this section.

AL reward convention: magic items go on **every** player's available list rather than to one owner. Don't write "unlock".

## Step 6: Hand off

Link `Prep Doc.md` in the report, and summarize:
- the folder contents (verified), and which file to upload per map
- grid values per map (square count, measured or confirmed), with preview paths
- the cover check result
- stock tokens vs homebrew, and the template access check
- handout and table candidates, **as questions**
- errata

**What Dan does in DDB (don't do it for him, but know it so the Prep Doc serves it):**
- **Maps:** uploads each player map (Master Tier) and lines up the grid in the upload flow.
- **Homebrew:** builds the creatures on the field sheet for tonight's party strength.
- **Tokens:** places stock and homebrew tokens from the Token Browser, using the token-placement grid squares.
- **Text:** runs read-aloud from the PDF and everything else from the Prep Doc.

**Open item, "ready to run" for P4ND0-bot:** `C:\Users\decha\dev\P4ND0-bot\scripts\update_prepped.py` builds `prepped_adventures.json` (what `/wishlist` treats as ready) from Foundry Transfer bundle zips. DDBM produces no bundle, and the replacement signal isn't decided yet. Don't change P4ND0-bot; mention in the hand-off that the adventure won't show as prepped there.

**At the table, P4ND0-bot already covers:** `/gotime-preview` then `/gotime` (logs the voice channel's players and their `/character play` picks, flags anyone with no character set, gives the OBS text) and `/rewards` at the end. Don't duplicate these in the Prep Doc; just feed `/rewards` its line.

The adventure folder isn't a git repo, so there's nothing to commit for the prep itself. After the session, `/scrollcase-prep` handles the transcript.
