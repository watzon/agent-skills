# Mana Base, Land Counts, and Colored-Source Math

Core formulas and tables are based on Frank Karsten's analyses ([How Many Lands, Feb 2025 update](https://www.tcgplayer.com/content/article/How-Many-Lands-Do-You-Need-in-Your-Deck-An-Updated-Analysis/cd1c1a24-d439-4a8e-b369-b936edb0b38a/), [How Many Sources, 2022 update](https://www.tcgplayer.com/content/article/How-Many-Sources-Do-You-Need-to-Consistently-Cast-Your-Spells-A-2022-Update/dc23a7d2-0a16-4c0b-ad36-586fcca03ad8/), via [ScrollVault](https://scrollvault.net/guides/how-many-lands.html), [Moxgate](https://www.moxgate.com/guides/play-better/color-sources/), and [MTGDeckAnalyzer](https://mtgdeckanalyzer.com/mtg-commander-land-calculator)).

## 1. Land-count formulas

Let `avgMV` = average mana value of **nonland** cards (excluding the commander), and `cheap` = count of cheap draw/cantrip or ramp cards castable for **MV ≤2** (e.g., `Consider`, `Llanowar Elves`, `Arcane Signet`; do **not** count 3-mana rocks).

| Format | Formula |
|---|---|
| **60-card Constructed** | `Lands = 19.59 + 1.90 × avgMV − 0.28 × cheap` |
| **60-card Commander / Brawl** *(inferred: free mulligan)* | `Lands = 19.59 + 1.90 × avgMV − 0.28 × cheap − 1.35` (round up +1–2 for safety) |
| **99-card Commander** *(includes −1.35 free mulligan + T1 draw)* | `Lands = 31.42 + 3.13 × avgMV − 0.28 × cheap` |
| **40-card Limited** | Start at **17 lands** (16 for MV ≤4 hyper-aggro; 18 if short on playables or heavy top-end). |

### Adjustments & rules of thumb
- **Fast mana (`Sol Ring`, `Chrome Mox`):** ~`−1.0` land each (approximate in Commander).
- **MDFC spell/lands** (per ScrollVault citing Karsten):
  - Untapped MDFC: counts as ~`0.74` land (`−0.74` basic/regular lands).
  - Tapped MDFC: counts as ~`0.38` land (`−0.38` regular lands).
- **Cheap draw/ramp equivalence:** 1 land ≈ **3.5** cheap ramp/cantrip pieces (`0.28` each). Cantrips are weak land substitutes.
- **Hard floors:** In 99-card Commander, almost never drop below **33 lands** (typical healthy range: 36–40). In 60-card Constructed, healthy range is 20–26 (format-dependent).

### Worked examples
- **99-card Commander** (`avgMV = 3.10`, 10 cheap ramp/draw): `31.42 + 9.70 − 2.80 = 38.3` → **38–39 lands**.
- **60-card Commander / Brawl** (`avgMV = 2.90`, 6 cheap ramp/draw): `19.59 + 5.51 − 1.68 − 1.35 = 22.1` → **23–24 lands** (rounded up since commander MV is excluded).
- **60-card Constructed** (`avgMV = 2.50`, 0 cheap draw/ramp): `19.59 + 4.75 = 24.3` → **24 lands**.

## 2. Odds of hitting every land drop on the play

Computed via [Moxgate](https://www.moxgate.com/guides/play-better/lands-in-60-card-decks/):

| 60-Card Lands | T2 | T3 | T4 | T5 | | 40-Card Lands | T2 | T3 | T4 | T5 |
|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|
| **22** | 87% | 72% | 54% | 37% | | **15** | 89% | 75% | 57% | 39% |
| **24** | 91% | 79% | 63% | 47% | | **16** | 92% | 80% | 64% | 47% |
| **25** | 93% | 82% | 68% | 52% | | **17** | 94% | 84% | 71% | 55% |
| **26** | 94% | 85% | 72% | 57% | | **18** | 96% | 88% | 77% | 62% |

## 3. Karsten colored-source table (2022 Update)

Minimum sources of color `C` needed to cast a spell **on curve** with ≥90% reliability on the play for a 1-drop, scaling +1% per MV (93% for a 4-drop), assuming reasonable London mulligans (and free mulligan in 99-card). Baseline assumptions: **17 lands** (40-card), **25 lands** (60-card), **41 lands** (99-card).

| Mana Cost | Example | 40-Card | 60-Card | 99-Card |
|---|---|---:|---:|---:|
| `C` | Turn-1 1-drop | 9 | 14 | 19 |
| `1C` | Turn-2 1-pip | 9 | 13 | 19 |
| `2C` | Turn-3 1-pip | 8 | 12 | 18 |
| `3C` | Turn-4 1-pip | 7 | 10 | 16 |
| `4C` | Turn-5 1-pip | 6 | 9 | 15 |
| `5C` | Turn-6 1-pip | 6 | 9 | 14 |
| `CC` | Turn-2 double-pip | 14 | 21 | 30 |
| `1CC` | Turn-3 double-pip | 12 | 18 | 28 |
| `2CC` | Turn-4 double-pip | 11 | 16 | 26 |
| `3CC` | Turn-5 double-pip | 10 | 15 | 23 |
| `4CC` | Turn-6 double-pip | 9 | 13 | 22 |
| `5CC` | Turn-7 double-pip | 8 | 12 | 20 |
| `CCC` | Turn-3 triple-pip | 16 | 23 | 36 |
| `1CCC` | Turn-4 triple-pip | 14 | 21 | 33 |
| `2CCC` | Turn-5 triple-pip | 13 | 19 | 30 |
| `3CCC` | Turn-6 triple-pip | 11 | 17 | 28 |
| `4CCC` | Turn-7 triple-pip | 10 | 16 | 26 |
| `CCCC` | Turn-4 quad-pip | 17 | 24 | 39 |
| `1CCCC` | Turn-5 quad-pip | 15 | 22 | — |

### Shifting land counts (60-card)
If a 60-card deck runs fewer or more than 25 lands, source needs shift modestly (e.g., `CC` needs 18 at 20 lands, 21 at 25, 23 at 30; `1CC` needs 15 at 20 lands, 18 at 25, 21 at 30).

### Multicolor, hybrid, and partial sources (Karsten estimates)
- **Gold (multicolor) spells:** Look up each color's pip requirement separately, then **add +1 to each** (rough rule of thumb). Example: `1WU` in 60 cards needs ~13 W sources, ~13 U sources, and ~19 W-or-U sources.
- **Hybrid spells:** Count sources of **either** color combined.
- **Fetch lands:** Full `1.0` source for each color they can fetch.
- **`Fabled Passage` & Pathways:** `1.0` source of each color in 2-color decks; `~0.67` source of each color in 3+ color decks.
- **Mana dorks (`Llanowar Elves`, `Birds of Paradise`):** `0.5` source of each color they produce, for spells of **MV ≥2** only.
- **2-mana color rocks (`Arcane Signet`, Signets, Talismans):** `0.75` source of each color they produce, for spells of **MV ≥3** only.
- **`Exotic Orchard` / `Fellwar Stone`:** `~0.75` and `~0.5` respectively in an unknown pod.
- **Secondary & splash scaling** (ScrollVault heuristic, not Karsten): A secondary color (12–40% of pips) can often tolerate ~85% of full target; a light splash (<12% of pips, late-game single-pip cards only) ~70%.

## 4. Practical mana-base checks
1. **Flag extreme pip demands** (`CC` on turn 2 or `CCC` on turn 3) in multicolor decks—either bias the mana base heavily toward that color or cut the card from a budget/collection mana base.
2. **Count untapped turn 1–3 sources.** Entering tapped on turns 1–3 costs a full turn of tempo; keep tapped lands bounded when building aggressive or low-curve decks.
3. **Cut colorless utility lands first** whenever colored-source counts fall short of the table above ([Reid Duke](https://magic.wizards.com/en/news/feature/building-mana-base-2014-11-24)).
