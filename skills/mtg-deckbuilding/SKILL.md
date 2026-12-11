---
name: mtg-deckbuilding
description: "Use when building, tuning, auditing, or upgrading Magic: The Gathering decks—especially from a fixed card collection CSV—across 60-card, 100-card Commander, Limited, and variant formats."
license: MIT
---

# MTG Deckbuilding

Build coherent, mathematically sound Magic: The Gathering decks across formats, with a focus on getting maximum power out of a fixed personal collection ("cards on hand").

## Read by task

Read only the reference files needed for the job:

| Task | Read |
|---|---|
| Building from a collection CSV (ManaBox, Moxfield, Archidekt), enriching via Scryfall, building multiple decks from one pool, or listing upgrades | [references/pool-constrained.md](references/pool-constrained.md) |
| Building 100-card Commander, 60-card Commander / Brawl, Oathbreaker, Pauper EDH, or Tiny Leaders; checking Brackets or color identity | [references/commander.md](references/commander.md) |
| Calculating land counts, colored mana sources, curve shape, MDFC/rock weights, or splash odds | [references/mana-math.md](references/mana-math.md) |
| Building 60-card Constructed (Standard, Pioneer, Modern, Legacy, Pauper, Kitchen Table) or 40-card Limited (Draft, Sealed, Cube) | [references/constructed-and-limited.md](references/constructed-and-limited.md) |

## Core workflow

Follow this order whenever building from cards on hand:

1. **Confirm format and constraints.** Lock exact deck size (60, 100, 40, etc.), singleton vs. 4-of rules, format legality (or kitchen-table), target power level / Commander Bracket, number of decks to build from the shared pool, and whether basic lands are assumed unlimited.
2. **Parse and enrich the card pool.** Never guess oracle text, mana costs, or color identity from card names alone. Parse the CSV with a proper CSV parser, enrich via Scryfall (bulk JSONL or batched `/cards/collection`), and aggregate owned copies by `oracle_id`.
3. **Invert normal deckbuilding: audit the pool first.** Measure playable density, mana fixing, interaction ("vegetables"), and synergy clusters by color *before* picking a commander or archetype.
4. **Build around synergy and curve, not disconnected goodstuff.** A constrained pool runs out of standalone staples quickly. Cards that trigger your commander, curve out on turns 1–4, or fill two template roles beat isolated high-MV bombs.
5. **Lock the mana base with math.** Compute land count from average mana value and cheap ramp/draw, then verify colored source counts against the deck's actual pip costs. Cut a color rather than ship an uncastable mana base.
6. **Validate programmatically before presenting.** Verify exact card count, owned quantity limits across all built decks, format legality, color identity (using Scryfall's `color_identity`), singleton/playset limits, mana curve, and turn 1–5 goldfish playability.
7. **Deliver the deck plus its bottleneck upgrades.** Present the deck grouped by role (or type), mana/curve diagnostics, gameplay plan, and the top 5–10 highest-impact budget swaps if the user later wants to buy singles.

## Always

- **Never invent cards the user does not own** when building strictly from a collection. Keep owned cards and optional upgrade suggestions strictly separate.
- **Count basic lands explicitly** and state whether basics beyond the CSV are assumed available.
- **Trust Scryfall's `color_identity` array** rather than hand-parsing mana symbols—it handles hybrid, Phyrexian, double-faced cards, Adventures, basic land types, and reminder text.
- **Check `card_faces`** on multi-faced cards (`mana_cost` and `oracle_text` live on faces, not the top-level object).
- **Avoid double-allocating cards** when building multiple decks from one collection: track remaining owned quantity by `oracle_id` across every deck built.

## Pre-delivery checklist

- [ ] Exact deck size matches format (e.g., 100 incl. commander, 60 incl. commander, 60 constructed, 40 limited)
- [ ] Every card exists in the user's pool within owned quantity (basics noted if assumed unlimited)
- [ ] Format legality and copy limits (singleton or ≤4 copies) verified
- [ ] Color identity verified for every card in Commander/Brawl formats
- [ ] Land count matches the mana-math target for the deck's actual average MV
- [ ] Colored sources support the deck's early and double-pip spells (or gaps are flagged)
- [ ] Roles balanced: ramp, true card advantage (2+ cards, not cantrips), targeted removal, wipes/hate, and clear win conditions
- [ ] Curve avoids bloat at the commander's own MV and minimizes dead early draws
- [ ] Top 5–10 upgrade bottlenecks listed separately from the owned decklist
