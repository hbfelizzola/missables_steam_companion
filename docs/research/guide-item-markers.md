# How each Abyss guide marks missable and optional items

Research for issue #3 (part of the map in #1). Research only: the parser is unchanged.

## Question

For the FFVII, FFIX and FFX guides by Abyss, how does each guide mark an **item** as **missable** or **optional**? How does that compare with what `scripts/guide_parser.py` and `scripts/parse_*_guide.py` write into `src/data/games/*.json`? Most items come out as neither (FFVII 196/238, FFIX 388/436, FFX 164/276), and FFVII and FFIX have no missables. Is the parser dropping markers, or do the guides leave items unmarked?

## Answer

**The parser drops no per-item markers.** Every per-item marker a guide defines ends up in the JSON:

- FFIX: 48 `+` entries in the guide, 48 `optional: true` items in the JSON.
- FFX: 15 `⚠` entries, plus the bold `⚠` warning about Durren, give 16 `missable: true` items.
- FFVII defines no per-item marker.

The "neither" bulk has two causes.

1. **Each guide marks only one side, and it is a different side in each guide.** All three guides open with the same premise: "Every missable in the game, bundled together with things I considered worth mentioning". Beyond that:
   - FFIX marks only *optional* items (`+`). Going by that premise, an unmarked item is missable.
   - FFX marks only *missable* items (`⚠`). An unmarked item is not missable.
   - FFVII marks neither. It conveys the difference through section titles (`Optional: …`, `Point of no Return: …`), an `Availability:` line per section, and sentences in the item text.

   The parser treats "no marker" as "neither" in all three games. So it cannot express the default each guide implies.
2. **Parser artifacts add entries that are not items in the author's sense.** Numbered walkthrough steps are flagged `optional: true` by the parser, not by the author. Nested sub-bullets become their own items. Some table rows are synthesized or duplicated. In FFVII, all 42 "optional" items are numbered steps. In FFX, 84 of the 96 are Cloister of Trials steps.

## Sources and method

- Guide text bundled in the repo:
  - `scripts/ffvii-guide-source.md`: scrape of [Steam guide 2836675266](https://steamcommunity.com/sharedfiles/filedetails/?id=2836675266)
  - `scripts/ffix-guide-source.md`: scrape of [Steam guide 2988011418](https://steamcommunity.com/sharedfiles/filedetails/?id=2988011418)
  - `scripts/ffx-guide-source.md`: scrape of [Steam guide 3044396628](https://steamcommunity.com/sharedfiles/filedetails/?id=3044396628)
- The live Steam pages were checked on 2026-12-08 and agree with the scrapes:
  - FFVII: no `⚠` or `+` anywhere, and no legend.
  - FFIX: only the `+` (optional) and `M` (mandatory ATE) legends. No missable symbol.
  - FFX: only the `⚠` (missable) legend. No optional symbol.

  The scrape did not lose any icon or image markers.
- Parser: `scripts/guide_parser.py`, mainly `GuideConfig.optional_prefixes`, `flush_bullet()` and `parse_session_body()`, plus the three `scripts/parse_*_guide.py` configs.
  - FFVII and FFIX use the default `optional_prefixes=("+", "⚠")`. FFX overrides it to `("+",)`.
  - In every game, `missable` is set only when the raw text starts with `⚠`, except for a hard-coded `missable` on the Blitzball "Durren" item.
- Counts come from the committed JSON. They were cross-checked against a line-level count of bullet markers in each source, using the parser's own section spans (`find_session_spans`).
  - Re-running the parsers into a scratch directory reproduces FFVII and FFX byte for byte.
  - The committed FFIX JSON is stale: see "Parser artifacts" below.

## FFVII: no per-item marker

**The guide's convention.** There is no legend and no symbol. Signals sit at three levels:

- **Section title.** Three sections are named `Optional: …`: `Sunken Gelnika & Stat Maxing`, `Return to Midgar` and `Wutai Village` (source lines 775, 819, 837). One section is `Point of no Return: Northern Cave` (line 929).
- **Section `Availability:` line.** 36 sections open with one, for example line 291, `Availability:After recruiting Aerith.` The line gives when the window opens, not when it closes.
- **Prose in or after the item**, for example:
  - "If you miss this now you can get it much later in the game." (line 293, after the Sector 5 item)
  - "Strictly speaking the Batteries are not missable…" (line 352)
  - "…they wont be sold later in the game." (line 626)
  - "can't miss it" (Northern Cave items)
  - `**This is a one time area.**` (lines 676 and 879)

**What the parser captures.** Every bullet starts as neither.

| Source (line) | JSON item |
| --- | --- |
| `* Sidequest: Read the Turtle Paradise News No.1 on the second floor…` (292), followed by "If you miss this now you can get it much later…" (293) | `sector-5-001` "Sidequest", `optional:false, missable:false`. The qualifier sentence becomes a separate `note` block. |
| `* Item (Battery x3): Buy them from the NPC…` (351), followed by "Strictly speaking the Batteries are not missable…" | `wall-market-revisit-001`, neither. The qualifier is a separate `note`. |
| `* Gear (Mythril Clip): Buy as many … as they wont be sold later in the game.` (626) | `overworld-sidequest-003`, neither |
| Bullets under `Optional: Return to Midgar` (819) | `optional-return-to-midgar-001…007`, all neither. The section title is not used. |
| `   1. Use the Tiny Bronco and land…` (numbered step) | `overworld-sidequest-007`, **`optional:true`**, `category:"Step"`. This is a parser default, not an author marker. |
| `   * Beat the ♥♥♥♥ out of her.` (377, a nested dialogue choice) | `overworld-yuffie-kisaragi-002`, a separate item, neither |

**Counts for the 238 FFVII items.**

| Reading | Missable | Optional | Unmarked or not a real item |
| --- | --- | --- | --- |
| Per-item markers (what exists) | 0 | 0 | 238 |
| Section and prose reading (estimate) | ~131 bullets in story sections, Northern Cave included. At least 5 of them carry author prose saying they can be done later or aren't strictly missable. | 16 (bullets in the three `Optional:` sections) | 91: 4 Introduction advice bullets, 12 Chocobo Racing and 17 Limit Breaks reference bullets, 9 Ultimate Weapons table rows, 7 nested dialogue choices, 42 numbered steps |

The parser's current 42 optional items are exactly the 42 numbered steps.

## FFIX: `+` = optional; unmarked = missable by premise; `M` = mandatory ATE

**The guide's convention**, from the Introduction:

- Line 316: "all optional content will be labeled with a + sign at the beginning of the entry."
- Line 302, for ATEs: 'The letter "M" indicates an ATE is mandatory.' Line 297 describes ATEs in general as "optional scenes … easy to miss". They are still unmarked by `+`.
- Line 283: "please just assume all areas of the game are unrevisitable".
- Section-level bold lines such as `**This is a one time area.**` (13 of these).

There is no missable symbol. Together with the "Every missable in the game" premise, the guide's implied rule is: unmarked means missable.

**What the parser captures.**

| Source (line) | JSON item |
| --- | --- |
| `* +Misc: Pull the rope at the chapel…` (320) | `alexandria-001` "Misc", **`optional:true`** ✓ |
| `* +Minigame (Jump Rope): …` (322) | `alexandria-002`, **`optional:true`** ✓ |
| `* Mognet (Kupo to Monty START): …` (336) | `alexandria-004`, neither. Missable by convention. |
| `* M01- The Forest Keeper.` (353) | `evil-forest-001` "ATE M01 - The Forest Keeper", neither. Mandatory. |
| `* 02- Time to Escape.` (355) | `evil-forest-002` "ATE 02 - Time to Escape", neither. Missable by convention: a non-mandatory ATE in a one-time area. |
| `   * Flame Saber.` (1162, nested under "Items (Several)") | `esto-gaza-002`, a separate item, neither |
| `* 09 - Silk Robe` (1691, a frog-catching reward tier) | `minigames-008`, mis-titled **"ATE 09 - Silk Robe"** by the ATE regex in `extract_title_from_bullet` |

**Counts for the 436 items in the committed FFIX JSON.**

| Group | Count | Value by guide convention |
| --- | --- | --- |
| `+` bullets | 48 | optional (already captured) |
| Unmarked top-level bullets in story sections (Alexandria → Pandemonium) | 129 | missable |
| Non-`M` ATE bullets | 61 | missable |
| Unmarked bullets in the endgame and reference sections: `Overworld: Sidequests (Post-Gulug)`, `Sidequests Part 1/2`, `Memoria`, `Point of No Return: Crystal World`, `Sidequests`, `Minigames` | 133 | missable if the convention is read literally. The author stops using `+` here, though most of these are plainly optional sidequests or reference lists (99). Only `Memoria` and `Crystal World` (34) are final-dungeon content before the last point of no return. |
| `M` ATE bullets | 20 | mandatory (neither) |
| Nested sub-bullets and frog-reward rows | 45 (37 + 8) | not standalone items |

- **Strict reading:** 323 missable, 48 optional, 20 mandatory, 45 not items.
- **Contextual reading:** about 224 missable, about 147 optional, 20 mandatory, 45 not items. Here the 99 endgame sidequest and reference bullets count as optional.

## FFX: `⚠` = missable; unmarked = not missable

**The guide's convention**, from the Introduction, line 221: "They are all marked with a ⚠ to at the beginning of the entry". There is no optional symbol. There are also bold section lines such as `**This is a one time area.**` (3 of these).

**What the parser captures.** Every `⚠` bullet comes out missable.

| Source (line) | JSON item |
| --- | --- |
| `* ⚠ Al Bhed Primer (vol. I): Top right corner of the ship…` (248) | `salvage-ship-001`, **`missable:true`** ✓ |
| `* ⚠ Sidequest (O'aka XXIII): …` (320), followed by "**IMPORTANT:** This is your last chance to do this." | `mi-ihen-highroad-006`, **`missable:true`** ✓. The follow-up line becomes a separate `note`. |
| `**⚠ DO NOT PICK "SIN" AT THE AIRSHIP IF YOU PLAN TO RECRUIT DURREN…**` (494, a bold note, not a bullet) | Not detected as an item. Durren still comes out missable through the hard-coded rule in the Blitzball section (`blitzball-023`). |
| `* Item (Moon Crest): Swim east of your starting point…` (252) | `besaid-001`, neither. Not missable by convention. |
| `* One Time Area: The small area you swim through with Wakka… cannot be revisited…` (253) | `besaid-002`, neither. The prose says it can be lost, but the author did not mark it `⚠`. |
| `* Item (Halberd): Speak to the purple guard on the bridge before leaving for Moonflow.` (333) | `djose-highroad-003`, neither. Also unmarked by the author. |
| `1. Examine the wall in front of you.` (Cloister of Trials) | `besaid-005`, **`optional:true`**, `category:"Step"`. Parser default. |

**Counts for the 276 FFX items.**

| Group | Count | Value by guide convention |
| --- | --- | --- |
| `⚠` bullets, plus Durren | 16 | missable (already captured) |
| Unmarked bullets | 154 (151 top-level + 3 nested) | optional, meaning not missable. At least 2 carry prose that hints they can be lost (`besaid-002`, `djose-highroad-003`). |
| Cloister of Trials numbered steps | 84 | not items. The parser flags them optional. |
| Blitzball table and promoted headings | 22 | parser-synthesized: 10 roster rows, 10 duplicate position-code items ("LF", "RF", …), "Refresh Prizes", "Recruit Busy Players" |

The `FFX-2: Introduction` section is "Work in Progress..." and has no items.

## Parser artifacts that affect the counts (not marker loss)

1. **Numbered steps become `optional:true` items** in `parse_session_body()`. That accounts for 42 items in FFVII and 84 in FFX. Re-running the FFIX parser today adds 23 more.
2. **Nested sub-bullets become their own items.** The bullet check runs on the stripped line, so the indented-continuation branch never sees them. Counts: FFVII 7, FFIX 37, FFX 3.
3. **Qualifier sentences are split off into `note` blocks.** In the scrape, the author's follow-up line ("If you miss this now…", "IMPORTANT: This is your last chance…") is not indented, so it is not attached to its item. This matters most for FFVII, where that prose is the only per-item signal.
4. **Bold section warnings are parsed as headings.** `**This is a one time area.**` matches the short-bold-line heading rule, so `session.warning` misses it:
   - FFIX: 9 of 13 missed.
   - FFX: 2 of 3 missed.
   - FFVII: both missed.

   Also, FFIX `Introduction` gets a false-positive warning from its "Unrevisitable Locations" paragraph.
5. **The committed FFIX JSON is stale.** Re-running `parse_ffix_guide.py` gives 459 items, not 436. The extra 23 are numbered steps.
6. **Mis-titled rows.** FFIX frog-catching reward rows `NN - Reward` are titled "ATE NN - …". In FFX, Blitzball items are duplicated as position-code entries.

## Open questions surfaced

- **Per-game default for unmarked items.** Should the data model encode the guide's implied default (FFIX unmarked → missable, FFX unmarked → optional) instead of "neither"? And what is the rule for FFVII, which has no per-item markers?
- **FFVII curation.** FFVII can only get missable/optional flags from section-level rules (`Optional:` titles, `Availability:` windows) plus hand-curation of prose exceptions. Is that in scope for v1, or does FFVII ship with all items unflagged?
- **FFIX endgame sections.** The author stops using `+` after Ipsen's Castle. Should unmarked items there be treated as optional?
- **FFIX ATEs.** Should non-`M` ATEs be missable items? Should `M` (mandatory) ATEs be tracked at all?
- **What counts as an item.** Numbered steps, nested sub-bullets and synthesized table rows inflate counts and distort the flags. Should they be items, details inside a parent item, or dropped?
- **Section warnings.** Bold "one time area" lines are being lost as headings.
- **Unmarked FFX items whose prose says they can be lost** (`besaid-002`, `djose-highroad-003`). Follow the author's markers strictly, or override?
