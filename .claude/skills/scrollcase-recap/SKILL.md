---
name: scrollcase-recap
description: >-
  Generate the player-facing session recap page for a scrollcase campaign. Reads the context
  file and transcript produced by `/scrollcase-prep`, drafts the session page, shows it to the
  user for review and correction, then writes it.
---

Generate the player-facing session recap page for a scrollcase campaign. Reads the context file and transcript produced by `/scrollcase-prep`, drafts the session page, shows it to the user for review and correction, then writes it.

`$ARGUMENTS` may contain a campaign name (`pandodnd`, `icewind-dale`, `log`) and/or a date (`YYYY-MM-DD`). If either is omitted, Step 1 asks for it — with a fallback to auto-detecting the most recent context file that has no published page.

## Paths

| Thing | Path |
|---|---|
| pandodnd campaign dir | `C:\Users\decha\dev\hoshisabi.github.io\rpg\pandodnd` |
| icewind-dale campaign dir | `C:\Users\decha\dev\hoshisabi.github.io\rpg\icewind-dale` |
| log campaign dir | `C:\Users\decha\dev\hoshisabi.github.io\rpg\log` |
| pandodnd DM dir | `C:\Users\decha\dev\hoshisabi-dm\pandodnd` |
| icewind-dale DM dir | `C:\Users\decha\dev\hoshisabi-dm\icewind-dale` |
| log DM dir | `C:\Users\decha\dev\hoshisabi-dm\log` |

## Step 1 — Find the context file

Resolve the **campaign** and **date**, asking for whatever `$ARGUMENTS` didn't supply:
- **Campaign** — if named in `$ARGUMENTS`, use it; otherwise AskUserQuestion, header **Campaign**, options: `pandodnd`, `icewind-dale`, `log` (AskUserQuestion adds *Other* automatically).
- **Date** — if given in `$ARGUMENTS`, use it; otherwise AskUserQuestion, header **Date**, options: **Today** (the current date), **Yesterday** (current date − 1 day), **Enter a date** (`YYYY-MM-DD`). Resolve Today/Yesterday to a concrete `YYYY-MM-DD` using the current system date.

Then load `<dm-dir>/sessions/<date>-context.md` for the chosen campaign. If no context file exists for that campaign/date, say so and fall back to the most recent context file that has **no** corresponding `public/sessions/YYYY-MM-DD.md` (offer it before proceeding).

## Step 2 — Read all the inputs

Read these in parallel:

- The context file (`<dm-dir>/sessions/YYYY-MM-DD-context.md`) — date, adventure code/title, roster, transcript path
- The full transcript at the path listed in the context file
- `campaign.yaml` — `name`, `dm`, `default_portrait`
- All `public/characters/*.md` files — collect the `image:` field from each character's frontmatter, keyed by character name and slug
- All existing `public/sessions/*.md` files — count them to determine the session number for the new page's `title`

## Step 3 — Draft the session page

Produce a complete session page matching the established format exactly. Study `public/sessions/2026-05-13.md` and `public/sessions/2026-05-20.md` as canonical references — every structural and formatting convention comes from those files, not from general intuition.

### Frontmatter

```yaml
---
campaign_url: /rpg/<campaign-slug>/public/
campaign_name: <campaign.yaml name>
layout: session
title: "Session <N> (<Month> <D>, <YYYY>)"
session_title: "<adventure title from context file>"
adventure: <adventure code from context file>
description: "<one evocative paragraph teaser — not a summary, a hook>"
players:
  - player: <registry display_name — see Step 7>
    character: <character name>
    class: <Race Class Level — use Foundry data if available, else transcript>
image_prompt:
  - "<filled in last — see Achievements section>"
---
```

Session number N = count of existing session pages + 1.

The `description` field is a teaser written in second person or atmospheric present tense — what the session *felt like*, not what happened step by step. Keep it under 50 words.

**`image_prompt` is filled in last**, after all achievement blocks are written in the body. Copy the prompts from the achievements in the exact order they appear on the page. Do not write this list before the body is complete — writing it early is what causes image/achievement mismatches.

### Body narrative

Three to four paragraphs, DM voice, past tense. Cover the full session arc — setup, complications, resolution. Be specific: name dice rolls, name NPCs, name the actual decisions the party made. Do not flatten twists — but also do not guess at things not in the transcript. Where something is unclear, write around it rather than inventing detail.

### Player Highlights

One `<div class="highlight">` per player.

> **Portraits MUST be served from a local copy.** Every portrait `src` (and every character-page `image:`) must point at a file committed under `public/images/portraits/`. **Never** reference an external host — a D&D Beyond avatar URL, a Forge-VTT asset, etc. — directly in a published page. External hosts go down: D&D Beyond periodically drops the entire site into maintenance and every `www.dndbeyond.com/avatars/...` URL 302-redirects to a maintenance page, silently breaking every hotlinked portrait on the live site. Download once, serve our own copy.

Resolve each character's portrait with this priority order:

1. **Local copy already exists** — if `public/images/portraits/<slug>.webp` is present, use `/rpg/<campaign-slug>/public/images/portraits/<slug>.webp`. If only a stray non-WebP copy exists (`<slug>.png`/`.jpg`/`.jpeg`), convert it per step 5 and repoint any references.
2. **Existing character page `image:`** — if `public/characters/<slug>.md` has an `image:` that is already a local `/rpg/.../images/portraits/...` path, use it as-is. If it is an external URL, treat it as a **source to download** (step 5), not a value to reuse.
3. **`dnd_beyond:` on the character page** — extract the character ID and query the DDB proxy (`http://blueglow:3000`, falling back to `http://localhost:3000` if blueglow doesn't answer `/ping`; `POST /proxy/character` with `characterId` **and `cobalt`**) for `.ddb.character.decorations.avatarUrl`; that URL is a download source. Always send the cobalt cookie (`COBALT_COOKIE` in `C:\Users\decha\dev\ddb-proxy\.env`): private sheets answer "Character must be set to public" without it and resolve with it. Never call a sheet unreachable, or ask the user to make it public, before the cookie has been tried.
4. **Roster / context DDB link** — for characters with no page yet, take the `dnd_beyond:` URL from the context file or roster and query the proxy the same way.
5. **Download and convert to WebP** — once a source URL is resolved, download it to a temp file, then convert it into `public/images/portraits/<slug>.webp`. **Every portrait is WebP, capped at 512px on the long edge**, whatever the source format. DDB avatar URLs end in `.jpeg?...&auto=webp` but return PNG, JPEG or WebP unpredictably, so don't trust the extension; convert unconditionally:

   ```
   magick "<temp-download>" -auto-orient -strip -resize "512x512>" -quality 85 "public/images/portraits/<slug>.webp"
   ```

   Strip the query string (`?width=150&height=150&fit=crop...`) from DDB avatar URLs before downloading, so you get the full-size original rather than a 150px thumbnail. The page shows portraits at 72px, but clicking one opens it full size in a lightbox. The `512x512>` cap only shrinks, never enlarges. Delete the temp file afterward, and reference the local `.webp` path everywhere; never the source URL.
6. **Ask the user** — if no source resolves, ask: "No portrait found for <Character>. Do you have a DDB character link or portrait URL?" Do not fall back to the default portrait without asking first.
7. **Default portrait** — only after the user explicitly declines: campaign `default_portrait` from `campaign.yaml`, or the local `/rpg/<campaign>/public/images/default-portrait.png`.

Do the download **before** writing the page, so every `src` you write is already local. If the DDB proxy or D&D Beyond is unreachable when you need a source image, tell the user and pause — do not hotlink as a stopgap.

```html
<div class="highlight">
<img class="highlight-portrait" src="<portrait-url>" alt="<Character> portrait">
<p><strong><a href="../characters/<slug>"><Character></a></strong> (<Player>) — [2–4 sentences. Specific moment, specific roll or quote, specific consequence. No generalities.]</p>
</div>
```

**Always link the highlight name**, even for a character's first appearance: `<strong><a href="../characters/<slug>"><Character></a></strong>`, where `<slug>` is the character name slugified (e.g. `keno-ichikawa`, `zeli-vantel`). Step 5 creates a page for **every** character on the roster — new or returning — so the link target is guaranteed to exist by the time the page is published. Never leave a first-appearance character unlinked; that only happens if you link based on whether the page exists *now* instead of the slug it *will* have.

### Achievements

One `<div class="achievement">` per achievement (3–5 total). Each achievement is a specific moment, quote, or decision from the session — not a general trait. The badge image filename follows the session date and list order.

**Write all achievement blocks here first.** Once they are finalised, go back and fill the `image_prompt` frontmatter list with one entry per achievement, in the same top-to-bottom order as the blocks below. Achievement 1 → image_prompt[0], achievement 2 → image_prompt[1], etc.

```html
<div class="achievement">
<img class="achievement-badge" src="images/<YYYY-MM-DD>-<N>.png" alt="<Achievement Title>">
<p><strong><Achievement Title></strong> — [2–3 sentences describing the exact moment, with any relevant quote or roll.]</p>
</div>
```

### Rewards

Bullet list of gold, downtime, advancement note, streaming hours, and any magic items. Item descriptions should include rarity, attunement requirement if any, and a flavour sentence. Extract from the transcript — do not invent rewards.

## Step 4 — Show the draft and ask for review

Present the full draft to the user. Then say:

"Please review — especially the narrative and achievements. The AI will flatten plot twists and miss things only you know. Tell me anything to correct, add, or cut. Type 'ok' when it's ready to write."

Apply all corrections before proceeding. Re-show only the changed sections, not the full page, unless the user asks.

## Step 5 — Write the session page

Write the approved draft to `public/sessions/YYYY-MM-DD.md`.

## Step 6 — Update site _data/ files

The site root is two levels up from the campaign dir (e.g. `rpg\pandodnd` → `hoshisabi.github.io`). All three known campaign dirs have this layout.

### _data/recent_session.yml

Rewrite the file completely using data from the session page just written:

```yaml
# The "Latest session" teaser on the landing page.
# Update this after each session you want to highlight.
campaign: <campaign.yaml name>
session_label: Session <N>
date: <Month D, YYYY>
title: <session_title frontmatter from session page>
adventure_code: <adventure frontmatter from session page>
href: /rpg/<campaign-slug>/public/sessions/<YYYY-MM-DD>
excerpt: >-
  <description frontmatter from session page, reflowed to ~80 chars>
```

- `campaign-slug` comes from `campaign.yaml slug` (e.g. `icewind-dale`, `pandodnd`)
- `session_label` uses the same N computed in Step 2
- `date` is the human-readable form of the session date: `Month D, YYYY`

### _data/campaigns.yml

Read the file, find the entry in `running:` whose `href` contains the campaign slug, increment its `sessions:` count by 1, then recompute `stats.sessions_logged` as the sum of `sessions:` across all entries in `running:`. Write the file back.

If no matching entry is found, print a warning and skip the update rather than modifying the wrong entry.

## Step 7 — Create or update character pages

Character pages are **per character**, not per player. A player who has appeared before with a different character still gets a fresh page for the new one. Link characters to players with both `player:` (display name) and `player_slug:` (stable id from `dm/player-registry.yaml`). Player pages under `public/players/<player_slug>.md` are thin stubs — the site layout lists every character with a matching `player_slug` automatically.

### Resolve `player_slug` (do this before writing any character page)

Read `<dm-dir>/player-registry.yaml`. For each roster player, resolve a slug:

1. **Exact match** on a registry `display_name` (case-insensitive) → use that entry's `slug`.
2. **Exact match** on a registry `slug` or one of an entry's `discord_aliases` → use that entry's `slug`.
3. **Existing character page** for this character already has `player_slug:` → reuse it, but if the registry resolves to a *different* slug, **ask the user** before changing anything (drift).
4. **Ambiguous or no match** — e.g. nickname vs registry name, two plausible entries, or a new player — **ask the user**. Offer the closest registry candidates when you have them. Do not guess when two players could share a similar name.

Use the resolved entry's registry `display_name` wherever a player is named: `player:` on the session page and on character pages, and the name in parentheses in Player Highlights. This holds even when the roster, the transcript or an existing character page has another spelling (`MarkD` → `Mark`). If an existing character page's `player:` differs from the `display_name`, tell the user and offer to correct it. If two registry entries share a `slug`, ask the user which `display_name` to keep.

After resolving, ensure `public/players/<player_slug>.md` exists. If missing, create it:

```yaml
---
campaign_url: /rpg/<campaign>/public/
campaign_name: <campaign name>
layout: player
title: <registry display_name — same as player: on character pages>
player_slug: <registry slug>
---
```

No body required. Do not hand-maintain a character list on the player page — Liquid gathers characters by `player_slug`. If the player page already exists, leave it alone unless `title:` is wrong and the user asked to fix it.

For each player character in the roster:

**New character** (no `public/characters/<slug>.md` exists): create the file. The slug is the character name slugified (e.g. `therion-starblade`, `pal-go-lucky`).

Before creating new character pages, resolve DDB links for each new character: check the context file and roster for a `dnd_beyond:` URL; if not present, ask the user: "New characters found — do you have D&D Beyond character links for any of them?" (list the new characters). If the user provides links, use them. If they decline, omit the field. Once you have a `dnd_beyond:` URL, query the DDB proxy for the portrait and **download and convert it to a local WebP** as described in the Player Highlights portrait rule — the `image:` field must be the local `/rpg/.../images/portraits/<slug>.webp` path, never the DDB/Forge source URL.

```yaml
---
campaign_url: /rpg/<campaign>/public/
campaign_name: <campaign name>
layout: character
title: <Character Name>
player: <registry display_name>
player_slug: <registry slug — required>
class: <Race Class Level>
dnd_beyond: <https://www.dndbeyond.com/characters/<ID> — omit if unknown>
image: </rpg/<campaign>/public/images/portraits/<slug>.webp — the LOCAL WebP copy made per the portrait rule, never a DDB/Forge URL; omit only if no portrait exists>
last_seen: "YYYY-MM-DD"
---

## Appearances

- **YYYY-MM-DD** — [Session N (Month D, YYYY)](../sessions/YYYY-MM-DD) (*<session_title>*)

_Note: drop-in roster; this page grows when the character appears in recaps._
```

**Returning character** (page exists): append to its `## Appearances` list:
```
- **YYYY-MM-DD** — [Session N (Month D, YYYY)](../sessions/YYYY-MM-DD) (*<session_title>*)
```

and set `last_seen:` in its front matter to this session's date (add the field if missing; leave it alone if it already holds a later date).

`last_seen` is always a **quoted** `"YYYY-MM-DD"` string. The campaign index sorts on it to show recently seen characters, and Jekyll's sort fails when some pages hold a quoted string and others an unquoted YAML date.

If a returning character page is missing `player_slug:`, add it (same resolution rules as above). Do not change an existing `player_slug:` without asking when it disagrees with the registry.

Do not touch any other content in an existing character page beyond the Appearances line, `last_seen:`, and a missing `player_slug:`. Do not update pages for characters who did **not** appear in this session.

## Step 8 — Hand off

List the files written.

**Art generation runs in a fresh conversation.** It only needs the session page file, and this conversation is already full of transcript, so don't run it here. How depends on the host:

- **T3 Code** (the `mcp__t3-code__*` tools are available): use AskUserQuestion:
  - question: "Start art generation in a new thread?"
  - header: "Artgen"
  - options:
    - "Yes, launch it" (Recommended) — load `mcp__t3-code__t3_thread_launch` with ToolSearch, call it with no `projectId`, model or modes (so it inherits this thread's), `title` like "LoG 2026-12-05 artgen", and `message` exactly `/scrollcase-artgen <campaign> <date>`. Reply with the thread's `link`.
    - "Not now" — mention `/scrollcase-artgen <campaign> <date>` for later
- **Anywhere else** (CLI, desktop app): no launching. Tell the user to run `/scrollcase-artgen <campaign> <date>` in a fresh conversation.

Then close with the remaining steps:

- DM debrief: `/scrollcase-debrief <campaign> <date>`, unless it's already running or written (`<dm-dir>/sessions/YYYY-MM-DD-debrief.md` exists, or prep launched it)
- When recap and art are done, commit and push. Include both `rpg/<campaign>/` and `_data/`.
