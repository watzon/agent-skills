# Building Decks from Cards on Hand (Collection-Constrained)

When building from a finite personal collection, standard deckbuilding advice breaks down because you cannot simply buy the missing staples or fetch/shock mana base. Invert the process: let the pool dictate the archetype and colors.

## 1. Pool-first methodology

### Invert the starting point
- **Scan the pool before picking a commander or archetype.** Group owned playable cards by color and by mechanical function (ETB creatures, sacrifice outlets, tokens, spellslinger payoffs, artifact synergies, +1/+1 counters, graveyard recursion)—not just by card name ([Eldwyn](https://eldwyn.app/blog/commander-deck-from-collection/), [EDHREC](https://edhrec.com/articles/how-to-choose-your-commander)).
- If a collection has 40 strong red cards and 8 white cards, forcing Boros produces a weak pile even if the Boros commander looks exciting.

### Commander / archetype viability screen
Score every serious candidate against the real pool before committing (heuristic synthesis):

1. **Color depth:** Count playable nonland cards in the candidate's identity *and per color separately*. Check that no required color is hollow.
2. **Mana fixing:** Count owned dual/tri lands, tapped/untapped color-fixing lands, Signets, Talismans, Arcane Signet, Command Tower, Fellwar Stone, and green land ramp. Without fetches/shocks, 3+ colors needs deliberate fixing. A 15-basics + 8-tap-lands 2-color mana base functions, though you feel the tempo loss ([Eldwyn](https://eldwyn.app/blog/commander-deck-from-collection/)).
3. **Enabler & payoff density:** Count cards that directly advance the strategy. Practical floor before filler: ~20–25 on-plan cards for 100-card Commander, or ~12–15 for 60-card Commander/Brawl (heuristic).
4. **"Vegetables" availability:** Check ramp, true card draw, targeted removal (including artifact/enchantment answers), and sweepers in those colors. Collections built from precons usually have adequate ramp (Sol Ring, Signets) and fall short on card draw and untapped fixing ([Mana Grove](https://themanagrove.com/articles/commander-deck-template)).
5. **Commander resilience:** Check whether the commander is castable on curve with the real mana base and whether the deck still functions if the commander is removed twice.

### Synergy and curve beat goodstuff
- A finite pool runs out of individually overpowered staples quickly. Modest commons and uncommons that curve smoothly on turns 1–4 and trigger your engine outperform disconnected expensive rares (community consensus).
- **Real-deck threshold:** In 100-card Commander, if ~60 cards (including lands) come cleanly from the collection on-plan, the shell is viable ([Eldwyn](https://eldwyn.app/blog/commander-deck-from-collection/)).
- **Flex/filler evaluation checklist:**
  1. Does it fill an unmet template role (ramp, draw, removal, wipe) or duplicate an already-crowded slot?
  2. Is it reliably castable on curve with the deck's real colored sources?
  3. Does it trigger or benefit from the commander/archetype?
  4. Is it better in another deck you are building from the same pool?

### 2 colors vs. 3+ colors without premium lands
- **Cut to 2 colors** (or 2 colors + light splash) if the third color would have fewer than ~7–8 sources in 100-card (or ~5–6 in 60-card) or relies on double-pip costs (`CC`).
- A splash color with minimal fixing should carry only **single-pip, late-game, non-essential cards**—never turn 1–3 plays.
- Avoid colorless utility lands and tap-lands with weak payoffs when color demands are tight.

## 2. Building multiple decks from one collection

When building 2+ decks simultaneously from one CSV, treat staples as a constrained allocation problem (practical heuristics):

1. **Prefer non-overlapping color identities.** Pair e.g. Golgari + Azorius, or Gruul + Dimir, so decks do not cannibalize the same removal, draw, and dual lands.
2. **Track remaining copies by `oracle_id`.** If a user owns 2 copies of `Swords to Plowshares` across two printings, both decks can have one; if they own 1 copy, assign it once.
3. **Allocate by dependency, not build order.** Give a contested staple to the deck that *needs* its effect to function, not whichever deck you draft first.
4. **Meet role minimums across every deck first.** Ensure every deck hits its land, ramp, draw, and removal floors before giving any single deck extra upgrades.
5. **Flag a "floating staples" option** for universal colorless cards (e.g., `Sol Ring`, `Arcane Signet`, `Command Tower`) if the user prefers swapping sleeves between games instead of locking them to one list.

## 3. Goldfishing and bottleneck upgrade list

After assembling the deck strictly from owned cards:

1. **Simulate turns 1–5** across 10–20 random opening hands (with format-legal mulligans). Check:
   - Keepable hand rate (2–5 lands, at least one source of primary colors, a play by turn 2–3).
   - Color screw frequency (spells stuck in hand due to missing pips).
   - Dead draws (situational cards or 6+ MV spells clogging early hands).
2. **List the top 5–10 bottlenecks** separately as an optional budget upgrade path, ranked by impact per dollar. Common bottlenecks in collection builds:
   - Untapped color fixing (pain lands, check lands, fast lands, pathways, bond lands)
   - True card advantage engines (drawing 2+ cards per spell/turn)
   - Versatile instant-speed removal that hits artifacts/enchantments, not just creatures
   - One clean board wipe or graveyard hate piece
   - A reliable closer / win condition so the deck does not stall with a full board

## 4. Collection CSV schemas

Always use a proper CSV parser (card names frequently contain commas and quotes) and strip a UTF-8 BOM (`utf-8-sig`). Look up columns by header name rather than fixed index.

### ManaBox CSV
Header ([scryme docs](https://docs.scryme.app/import/formats/), [ManaBox import/export guide](https://manabox.app/guides/collection/import-export/)):
```text
Binder Name,Binder Type,Name,Set code,Set name,Collector number,Foil,Rarity,Quantity,ManaBox ID,Scryfall ID,Purchase price,Misprint,Altered,Condition,Language,Purchase price currency,Added
```
- **Required fields for enrichment:** `Name`, `Quantity`, and `Scryfall ID` (preferred join key; `Set code` + `Collector number` as fallback).
- `Foil` values: `normal`, `foil`, `etched`.
- **Same card across multiple rows:** A card can appear on several rows (different binders, printings, or finishes). Always aggregate quantities by Scryfall `oracle_id` after enrichment.

### Moxfield collection CSV
Header ([scryme docs](https://docs.scryme.app/import/formats/)):
```text
Count,Tradelist Count,Name,Edition,Condition,Language,Foil,Tags,Last Modified,Collector Number,Alter,Proxy,Purchase Price
```
- **No Scryfall ID column.** Match via `Edition` (set code) + `Collector Number`, falling back to `Name`.

### Archidekt collection CSV
Header ([scryme docs](https://docs.scryme.app/import/formats/)):
```text
Quantity,Name,Finish,Condition,Date Added,Language,Purchase Price,Tags,Edition Name,Edition Code,Multiverse Id,Scryfall ID,MTGO ID,Collector Number
```
- Includes `Scryfall ID`. `Finish` is `Normal`, `Foil`, or `Etched`.

## 5. Scryfall API & bulk enrichment

Rules from [Scryfall API docs](https://scryfall.com/docs/api), [rate limits](https://scryfall.com/docs/api/rate-limits), [/cards/collection](https://scryfall.com/docs/api/cards/collection), and [bulk data](https://scryfall.com/docs/api/bulk-data) (verified Dec 2026):

### Choosing bulk vs. `/cards/collection`
- **≤ ~400 unique printings:** Use `POST https://api.scryfall.com/cards/collection` (up to **75 identifiers** per request).
- **> ~400 unique printings (or repeated work):** Download the **Default Cards** bulk file (~78 MB compressed) once and join locally on `id` (`Scryfall ID`). Bulk files on `*.scryfall.io` have no API rate limit and are now **gzipped JSONL (`.jsonl.gz`)**—one JSON card object per line, not a single JSON array. Fetch the current `download_uri` from `GET https://api.scryfall.com/bulk-data`.

### API requirements & gotchas
- **Required headers:** Send both a custom `User-Agent` (e.g., `CollectionDeckbuilder/1.0`) and `Accept: application/json` (or `*/*`).
- **Rate limits:** `/cards/collection`, `/cards/search`, `/cards/named`, and `/cards/random` are limited to **2 requests/second (≥500 ms delay; use 600 ms to be safe)**. Other endpoints allow 10 req/s (100 ms). A `429` imposes a 30-second lockout; always respect backoff.
- **Identifier matching:** Supported keys include `{"id": uuid}`, `{"set": code, "collector_number": str}`, `{"name": str}`, and `{"oracle_id": uuid}`. Unmatched items return in `not_found`, which shifts array positions—**never map by index**; always key results by the identifier field.
- **Cache responses ≥24 hours** (Scryfall updates prices daily).

### Key card object fields
Extract from each Scryfall card object ([docs](https://scryfall.com/docs/api/cards)):
- `oracle_id` — canonical identity across all printings (aggregate owned quantity here!)
- `name`, `cmc`, `color_identity`, `colors`, `type_line`, `keywords`, `produced_mana`, `layout`
- `mana_cost` & `oracle_text` — **on multi-faced cards (DFCs, MDFCs, split, Adventure), top-level `mana_cost` is `""` and `oracle_text` may be absent; always read `card_faces` when present**
- `legalities` — check `legalities.commander`, `legalities.standardbrawl`, `legalities.standard`, `legalities.pioneer`, `legalities.modern`, `legalities.pauper`, etc. (`legal`, `not_legal`, `restricted`, `banned`)
- `game_changer` — boolean flag for the official Commander Game Changers list (useful for Bracket checks)
- `edhrec_rank` — popularity proxy (lower = more widely played; helpful for spotting staples, never a substitute for synergy)
- `prices.usd` / `prices.usd_foil` — string or `null`
- `digital` — filter out `digital: true` if checking paper legality
