# Commander, 60-Card Commander / Brawl, and Variants

## 1. 100-Card Commander (EDH: 1 Commander + 99)

### Command Zone 2025 Template
From Command Zone Ep. 658 ([podcast](https://podcasts.apple.com/ca/podcast/commander-deckbuilding-template-for-the-new-era-658/id898023861?i=1000693689243); [Budget Bauble](https://budgetbauble.com/command-zone-template), [viewer notes](https://www.alanwsmith.com/en/38/z9/2w/vi/)):

| Slot | Target | Notes |
|---|---:|---|
| **Lands** | 38 | Includes MDFCs. Drop to 36–37 with low curve + extra cheap ramp; raise to 39–40 for MV 6+ commanders or landfall. |
| **Ramp** | 10 | Minimum floor; many decks run 12–14. 10 ramp = ~54% in opener / ~63% by turn 2; 12 ramp = ~61% / ~70%. |
| **Card advantage** | 12 | Must net 2+ cards. Cantrips (`Ponder`, `Brainstorm`) are card *selection*, not advantage. |
| **Targeted disruption** | 12 | Spot removal, counterspells, bounce, phasing. Include answers to artifacts, enchantments, and planeswalkers—not just creatures. |
| **Mass disruption** | 6 | Board wipes, artifact/enchantment sweeps, graveyard hate, and pillowfort/stax disruption. |
| **Plan** | 30 | Core enablers, synergy payoffs, and win conditions. |

- **Intentional overlap (totals 108):** Good decks compress roles—e.g., an MDFC land that doubles as removal, a ramp piece that triggers your commander, or a draw engine stapled to an on-theme creature.
- **Sample curve (Command Zone):** MV 1 / 2 / 3 / 4 / 5 / 6+ ≈ `9 / 18 / 15 / 10 / 5 / 5`. Keep 6-mana permanents sparse unless cheated/reanimated; reserve 7+ MV for genuine finishers.

### Alternative frameworks & baselines
- **Precon reality check** ([Mana Grove](https://themanagrove.com/articles/commander-deck-template), medians across 129 precons): 38 lands (avg MV 3.61), 11 ramp (12 in 2023+ precons), 9 card draw, 7 removal, 2 wipes. Card draw is the #1 slot to upgrade first.
- **8x8 Theory** ([original](https://the8x8theory.tumblr.com/what-is-the-8x8-theory)): 1 commander + 35 lands + eight 8-card packages (e.g., ramp, draw, removal, wipes/protection, and four strategy packages). Fast first-draft tool, though 35 lands is light for modern decks.
- **Karsten's curve optimizer** ([CFB archive](https://web.archive.org/web/20230315090726/https://strategy.channelfireball.com/all-strategy/home/whats-an-optimal-mana-curve-and-land-ramp-count-for-commander/)):
  - Put the bulk of the curve at **MV 2–4**.
  - **Minimize spells at your commander's exact MV** so your commander turn is not competing with other spells.
  - Cheap commanders (MV 2–3) want more lands and fewer rocks; expensive commanders (MV 5–6) want more 2-mana rocks.
  - Below 38 lands, avoid running more than 9 mana rocks.
- **Salubrious Snail principles** ([digest](https://7onething1.github.io/salubrioussnail-2026-principles/)):
  - Think in **pre-engine vs. post-engine**: early turns are about hitting land drops and deploying your draw/synergy engine reliably.
  - Budget **situational cards** (protection spells, narrow hate, combo-only pieces): ~5 rarely clog hands; **>10 situational cards risks dead opening hands**.
  - 37 lands with zero early card selection/filtering is risky; prioritize untapped lands early.

## 2. Commander Brackets (WotC)

Per WotC's [Feb 9, 2026 update](https://magic.wizards.com/en/news/announcements/commander-brackets-beta-update-february-9-2026) and [TabletopMeta](https://www.tabletopmeta.com/blog/mtg-game-changers-list-commander-brackets):

| Bracket | Name | Game Changers | Expected Game Length | Key Restrictions |
|---:|---|---|---:|---|
| **1** | Exhibition | 0 | 9+ turns | No intentional 2-card infinites, no mass land denial, no extra turns. Theme-first. |
| **2** | Core | 0 | 8+ turns | No intentional 2-card infinites, no mass land denial, low-quantity non-chained extra turns. |
| **3** | Upgraded | ≤3 | 6+ turns | No early-game 2-card infinites, no mass land denial, low-quantity extra turns. Expect turn 6+ wins. |
| **4** | Optimized | Unlimited | 4+ turns | Banned list only. High-power casual. |
| **5** | cEDH | Unlimited | Any | Banned list only. Tournament meta. |

- **Game Changers list:** 53 cards as of Feb 2026 (Scryfall query: `is:gamechanger`; Scryfall card JSON field `game_changer: true`). `Sol Ring` is **not** a Game Changer. Efficient tutors are governed via the Game Changers list rather than a separate tutor cap.
- Brackets frame pregame expectations—always state the target bracket and Game Changer count when presenting a Commander list.

## 3. Scaling to 60-Card Commander & Standard Brawl

### Official Standard Brawl rules (CR 903.12, [mtg.wiki](https://mtg.wiki/page/Standard_Brawl))
- **Deck size:** Exactly 60 cards (1 commander + 59 singleton cards, basic lands exempt).
- **Eligible commanders:** Any legendary creature, legendary planeswalker, legendary Vehicle, or legendary Spacecraft.
- **Color identity:** Applies identically to 100-card Commander.
- **Starting life:** **25** in 1v1; **30** in multiplayer. **No commander damage.**
- **Mulligan:** Free first mulligan (CR 103.5c); starting player draws on turn 1 in multiplayer.
- **Card pool:** Standard-legal sets plus `Arcane Signet` and `Command Tower` (for kitchen-table 60-card Commander, use whatever card pool the group agrees on).

### 60-Card Commander / Brawl slot scaling (inferred from 59/99 ≈ 0.6× scaling + Karsten 60-card math)

| Slot | 100-Card EDH | 60-Card Commander / Brawl | Notes |
|---|---:|---:|---|
| **Lands** | 38 | **23–25** | Use Karsten 60-card formula minus ~1.35 for the free mulligan, then round up to 23–25 (22–23 for low-curve MV ≤2.5; 25–26 for MV 3.5+ or control). |
| **Ramp** | 10 | **6–7** | Prioritize MV 1–2 ramp (`Sol Ring` if legal, `Arcane Signet`, dorks, 2-mana rocks/land ramp). |
| **Card advantage** | 12 | **7–8** | True 2+ card engines; fewer turns exist in 1v1, so favor efficient draw. |
| **Targeted removal** | 12 | **7–9** | Crucial in 1v1 Brawl (25 life punishes unanswered threats fast). |
| **Mass disruption / wipes** | 6 | **2–4** | Lean toward 2 in 1v1; 3–4 in multiplayer pods. Include artifact/enchantment/graveyard answers. |
| **Plan (enablers/payoffs/finishers)** | 30 | **16–18** | Overlap slots aggressively; skew curve lower (peak at MV 2–3). |

- For colored mana sources in 60-card Commander/Brawl, use the **60-card column** of Karsten's table in [references/mana-math.md](mana-math.md).

## 4. Other Commander Variants

- **Oathbreaker** ([rules](https://oathbreakermtg.org/rules/)): 60 cards total = 1 planeswalker Oathbreaker + 1 instant/sorcery Signature Spell + 58 singleton. 20 life, 3+ players, color identity applies, no commander damage. Signature Spell can only be cast while Oathbreaker is on the battlefield and always returns to the command zone. Run ~23–24 lands, extra planeswalker protection, and low-MV interaction.
- **Pauper EDH (PDH)** ([Convoke](https://convoke.games/en/pauper-commander)): 100 cards = 1 uncommon creature/Vehicle/Spacecraft commander (need not be legendary) + 99 commons. 30 life, 16 commander damage, singleton, color identity applies (`Rhystic Study` and `Mystic Remora` banned). Run 36–38 lands + strong ramp; games run longer with fewer sweepers.
- **Tiny Leaders** ([intothe99](https://www.intothe99.com/tiny-leaders-rules)): 50 cards incl. commander, singleton, color identity applies, **every card MV ≤3**, 25 life, no commander damage, 10-card sideboard (mostly 1v1). Very low curve means lower land counts (~18–20, inferred) and minimal ramp.

## 5. Exact Color Identity Rules (CR 903.4)

Never recompute this by hand when Scryfall is available—use Scryfall's `color_identity` array (`id<=<colors>`). Rules reference ([mtgcommander.net](https://mtgcommander.net/index.php/rules/), [BASE](https://www.basemtg.com/blog/mtg-color-identity-explained)):

- **Definition:** Card's color (from mana cost, color indicator, or characteristic-defining ability) + every colored mana symbol in its **rules text**.
- **Hybrid mana** (`{W/B}`, `{2/U}`) counts as **all** of its colors (CR 107.4e / 903.5c). (WotC shelved the hybrid-as-"or" proposal in Feb 2026.)
- **Phyrexian mana** (`{B/P}`) counts as its color (`Dismember` is black).
- **Reminder text does NOT count** (CR 903.4c): `Extort` (`{W/B}` in italics) does not add black to a mono-white card.
- **Double-faced cards, MDFCs, and Adventures:** **Both faces / alternative characteristics count** (CR 903.4d–e).
- **Basic land types** (`Mountain Plains`, `Island Swamp`, etc.) carry the identity of those types even when `{T}: Add` is reminder text. Spells merely *naming* basic land types (like `Farseek`) do not gain those colors.
- **Devoid** makes a card colorless in play, *not* colorless in color identity (mana cost still applies).
- **Partner family** (CR 702.124): Combined color identity of both commanders; deck stays exactly 100 cards total. Distinct partner variants cannot be mixed (`Partner`, `Partner with`, `Friends forever`, `Choose a Background`, `Doctor's companion`, etc.). Max 2 commanders; tax and commander damage tracked separately.

## 6. Top 10 Commander Deckbuilding Mistakes

1. **Too few lands** (EDHREC average ~36 is too low for most curves; start at 38 and use Karsten's formula).
2. **Counting cantrips as card advantage** (`Brainstorm`/`Ponder` are selection, worth only ~0.28 of a land each).
3. **Crowding the commander's own MV** (creates turn-sequence bottlenecks).
4. **Curve bloat** (too many 5–7 drops; keep the bulk at MV 2–4).
5. **Forcing 3+ colors without fixing** (double-pip spells become uncastable on curve).
6. **Win-more cards and no actual win condition** (cards that only work when ahead, or big boards that cannot close).
7. **Too many situational cards** (>10 narrow protection/hate/combo-only pieces create dead draws).
8. **Slow or narrow interaction** (sorcery-speed creature-only removal leaves artifacts, enchantments, and graveyards unchecked).
9. **Overcounting rocks/dorks as land replacements** (3-mana rocks don't replace early land drops; <38 lands shouldn't run >9 rocks).
10. **Ignoring the target Bracket** (accidentally sneaking in Game Changers, mass land denial, or early 2-card combos).
