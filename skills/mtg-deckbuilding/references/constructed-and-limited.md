# 60-Card Constructed and 40-Card Limited Deckbuilding

## 1. 60-Card Constructed

Covers Standard, Pioneer, Modern, Legacy, Pauper, and Kitchen Table 60-card (non-singleton).

### Core structural discipline
- **Play exactly 60 cards.** Every card over 60 dilutes the odds of drawing your best spells and exact land ratio.
- **Copy-count heuristics** (standard constructed theory):
  - **4 copies:** Core engine pieces, primary threats, cheap interaction, and cards you want in every opening hand.
  - **3 copies:** Strong cards you want to draw once per game but not in multiples (legendaries, 4–5 drops, slightly situational spells).
  - **2 copies:** High-MV finishers, narrow answers, or secondary legendaries.
  - **1 copy:** Tutor targets, extreme top-end, or meta silver bullets.
- **Typical land counts by format** ([ScrollVault](https://scrollvault.net/guides/how-many-lands.html)):

| Format | Typical Lands |
|---|---:|
| Standard | 24–26 |
| Pioneer | 23–26 |
| Modern | 20–24 |
| Legacy | 18–22 |
| Pauper | 22–24 |

Use the exact Karsten 60-card formula and colored-source table in [references/mana-math.md](mana-math.md) once the spell list is drafted.

### Archetype frameworks
Core principles from Reid Duke's *Level One* ([Aggro](https://magic.wizards.com/en/news/feature/aggro-decks-2014-09-29), [Control](https://magic.wizards.com/en/news/feature/control-decks-2014-10-06), [Mana Base](https://magic.wizards.com/en/news/feature/building-mana-base-2014-11-24)) + Mike Flores ([Who's the Beatdown?](https://articles.starcitygames.com/articles/whos-the-beatdown/)); land counts inferred from Karsten's formula:

| Archetype | Primary Win Axis | Deckbuilding Rules | Typical Lands |
|---|---|---|---:|
| **Aggro** | Tempo: get ahead turns 1–3 and close before the opponent stabilizes. | Curve as low as possible (heavy 1–2 drops). Spend less mana deploying threats than opponents spend answering them. Minimal removal, focused on clearing blockers or dealing burn. Skip mana rocks. | 20–23 (avg MV ~1.8–2.0) |
| **Midrange** | Card quality + flexibility: out-value aggro, out-threat control. | Efficient creatures paired with versatile removal and 2-for-1s; strong turn 3–5 plays. | 24–25 |
| **Control** | Inevitability: survive early, bury opponent in card advantage, win late. | First priority is inevitability (card draw + resilient finishers). Enough cheap answers to reach turn 5, enough card draw not to lose to land flood. | 25–27 |
| **Tempo** | Early threat + cheap disruption to keep the opponent off balance. | Low-curve evasive threats backed by cheap counterspells, bounce, and cantrips. | 20–23 |
| **Combo** | Assemble a winning synergy or loop faster than disruption can stop it. | Redundancy, tutors/cantrips, protection, and mana acceleration. Minimize non-plan filler. | Varies (18–25) |

- **Role clarity ("Who's the Beatdown?"):** Know whether your deck is the aggressor or the control deck in a matchup—and build the main deck cleanly around one primary plan rather than mixing half-aggro and half-control.

### 15-Card Sideboard (Reid Duke, [The Sideboard](https://magic.wizards.com/en/news/feature/sideboard-2015-08-10))
Use sideboard slots for four jobs:
1. **Answering problems:** Artifact/enchantment removal, board wipes, cheap countermagic (`Negate`).
2. **Diversifying threats:** Resilient threats (e.g., planeswalkers or uncounterable creatures) against removal-heavy or control decks.
3. **Targeted hate:** 1–2 slots for high-impact silver bullets against extreme strategies (graveyard, artifacts, combo).
4. **Transformative plans:** Last resort only.

- Favor **versatile cards** that come in across multiple matchups; reserve narrow hate for 1–2 slots.
- Avoid over-sideboarding: never dilute your own core engine or mana curve just to bring in marginal answers.

## 2. 40-Card Limited (Draft & Sealed)

Sealed deckbuilding is directly analogous to building from a small personal collection—most of these principles transfer cleanly to collection-constrained play.

### Land counts & color splits
- **Baseline:** **17 lands** / 23 spells.
  - **16 lands:** Low-curve aggro with no cards above MV 4 ([Draftsim](https://draftsim.com/draft-sealed-lands-mtg/)).
  - **18 lands:** High curve, mana sinks, or short on playables (an 18th land beats an unplayable filler spell; Sealed pools often lean 17–18).
- **Color split:** Aim for **9/8** in 2-color decks (give 9 sources to the color with cheaper cards). Do **not** blindly match basic ratios to spell counts if both colors have early plays (e.g., avoid 11/6 when your secondary color has 2-drops).
- **Opening-hand odds of ≥1 source of a color** (40 cards, [Draftsim](https://draftsim.com/draft-sealed-lands-mtg/)): 5 sources = 63.9%, 7 = 77.1%, 8 = 81.9%, 9 = 85.9%, 10 = 89.1%, 11 = 91.6%.

### Splashing a 3rd color (Gavin Verhey, [Making a Splash](https://magic.wizards.com/en/news/feature/making-splash-2017-04-26))
- **Scope:** 1–3 late-game cards (bombs or premium removal only—never early drops).
- **Avoid double-pip splash costs** (`3RR`).
- **Sources:** ~**3 sources** for 1–2 splash cards (2 minimum for a single late card; ~4 for 3 cards, inferred), ideally using fixing lands (`Evolving Wilds`, duals, treasures) rather than wrecking your two main colors' basics.

### Ratios, CABS, and Quadrant Theory
- **CABS (Cards that Affect the Board State)** ([Marshall Sutcliffe](https://magic.wizards.com/en/news/feature/cabs-theory-2015-08-19)):
  - **15–18 creatures**; reserve 2-drop and 3-drop slots primarily for creatures.
  - Avoid 7+ drops without ramp; default to 2 colors with no splash unless fixing justifies it.
  - Baseline prioritizes creatures, removal, and combat tricks ("solid doubles") over situational life gain, clunky draw spells, or do-nothing build-arounds—deviate only when your pool has real synergy density.
- **Quadrant Theory** ([Brian Wong / Sutcliffe](https://magic.wizards.com/en/news/feature/quadrant-theory-2014-08-20)): Evaluate every card across four game states:
  1. **Developing** (turns 1–4): 2-drops, cheap removal, tempo.
  2. **Parity** (stalled board): evasion, card advantage, mana sinks.
  3. **Winning** (ahead): closers and reach.
  4. **Losing** (behind): removal, sweepers, blockers, life stabilization.
  - Cards strong in 3–4 quadrants are staples; cards good only when **Winning** are "win-more" traps.

### Sealed pool evaluation ([Reid Duke](https://magic.wizards.com/en/news/feature/sealed-deck-2014-09-15), [Gavin Verhey](https://magic.wizards.com/en/news/feature/five-tips-advanced-sealed-deck-building-2016-04-12))
1. **Check mana fixing first**—nonbasic lands and ramp determine whether you can splash bombs.
2. **Count playables and curve per color** before locking in a color pair.
3. **Prioritize bombs, patient removal, and card advantage** (Sealed games often reach turns 7–15).
4. **Build a coherent plan in context:** If your pool's raw card quality is high, play a safe 2-color mana base; if it is average, accept calculated risk (e.g., a supported splash) to raise your ceiling.

## 3. Other Formats (Quick Notes)

- **Cube:** Drafted into 40-card decks—apply Limited land/source math, adjusted down to 16 lands in powered/low-curve cubes with fast mana.
- **Jumpstart:** Combines two 20-card half-decks into 40 cards—verify the combined land count (~16–17) and curve if customizing.
- **Pauper:** 60-card constructed, commons only; typically 22–24 lands (lower with `Ponder`/`Preordain`/cycling).
