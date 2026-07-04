# SANDSWORN — Game Design Document

> **Working title:** *SANDSWORN* &nbsp;•&nbsp; **Tagline:** *Win the tick. Win the sands.*
> **Doc owner:** Design Team &nbsp;•&nbsp; **Version:** 0.1 (Concept) &nbsp;•&nbsp; **Last updated:** 2026-07-03
> **Status:** Pre-production concept for review. Numbers are first-pass targets to be validated in prototype.

---

## 1. Title Page

| Field | Value |
|---|---|
| **Working Title** | SANDSWORN |
| **Genre** | Competitive PVP Arena Duelist — tick-based turn combat, RPG progression, roguelike extraction |
| **Platform(s)** | PC (Steam), iOS, Android — cross-platform with full cross-play and cross-progression |
| **Target Audience** | 16+; competitive PVP players, RuneScape PKers, Clash Royale ladder climbers, roguelike/extraction fans |
| **Team Size** | ~6 for prototype/vertical slice; ~30 for full production + a standing live-ops team |
| **Business Model** | Free-to-play; cosmetic + convenience monetization; strictly no pay-to-win |
| **One-line Pitch** | *A tick-timed gladiator duelist where victory is won by weapon-speed switches, food combos, and per-weapon talent trees — then proven on an equalized trophy ladder where only skill climbs.* |

**Elevator pitch:** *RuneScape's tick-perfect PKing combat, wearing Swords & Sandals' gladiator armor, structured like Clash Royale's trophy ladder and entry-fee tournaments — with a Slay-the-Spire-style roguelike extraction mode feeding the whole economy.*

---

## 2. Overview / Executive Summary

**SANDSWORN** is a competitive 1v1 gladiator duelist built on a deterministic **tick combat system** (one 0.6-second tick, RuneScape-style). Combat is not twitch-reflex; it is *timing and decision density*. Every swing, step, weapon-switch, sip, and bite resolves on tick boundaries, so mastery is expressed through **tick-perfect sequencing**: switching to a faster or heavier weapon to change your attack cadence, chaining a burst "Flourish" special into a finisher, and **combo-eating** food to out-heal an opponent's burst inside a single tick.

The game is organized around a deliberate **"Two Sands" model** that keeps *progression* and *competition* cleanly separated so both can be maximized without corrupting each other:

- **The Deep Sands — the progression world.** Gear, loot, per-weapon talent trees, and a **roguelike extraction** gauntlet (permadeath runs, choose-one-of-three reward screens, extract-or-press-on tension). This is where power grows and the economy is fed.
- **The Circuit — the competition world.** An equalized **trophy ladder** and **entry-fee tournament brackets** (Classic Games / Grand Games) where all combat power is normalized to a **Tournament Standard**, so the *best player wins on skill alone* — the Clash Royale ethos.

Sessions are short and mobile-friendly (a duel runs ~60–180 seconds). The long game is the ladder climb, the seasonal reset, the deepening of your Disciplines, and the chase for extraction loot and cosmetic glory.

> **The card-based combat variant referenced in the brief is documented as a clearly-labeled ALTERNATIVE COMBAT SYSTEM in Appendix 15.C — it is NOT the primary system.**

---

## 3. Game Concept & Core Pillars

Core design pillars — every feature is checked against these:

1. **The tick is the skill ceiling.** Depth comes from *when* and *in what order* you act on the 0.6s tick — weapon-speed switches, Flourish bursts, combo-eats, and Ward-flicking — not from reaction speed. If a feature doesn't create or reward tick-level decisions, question it.
2. **Skill wins the sands.** In competitive modes everyone is equalized to **Tournament Standard**. No player ever loses a ranked match because the other player paid more or grinded longer. Progression buys *breadth and cosmetics*, never *raw power*, inside The Circuit.
3. **Build identity is earned and expressive.** Deep, per-weapon-type **talent trees (Disciplines)** plus mixable techniques and Devotion loadouts make each gladiator feel personally authored — the RuneScape "no fixed class, build-your-own" feel.
4. **Risk is the reward.** The Deep Sands' **loot-extraction + permadeath** loop makes every won fight a decision: bank the spoils and walk, or press deeper for richer rewards and risk losing it all.
5. **Two Sands, cleanly separated.** Progression power lives in The Deep Sands; equalized skill lives in The Circuit. The wall between them is a feature, not a compromise — it is what lets the game be *both* a deep RPG and a fair esport.
6. **Legible, fair, and observable.** A visible tick metronome, readable combat-triangle iconography, deterministic server simulation, and full replays make the game learnable, watchable, and competitively trustworthy.

---

## 4. Gameplay Mechanics

### 4.1 Core Loop

```
                 ┌────────────────── THE DEEP SANDS (progression) ──────────────────┐
                 │  Enter run → Duel (AI + async ghosts) → Win → Pick 1 of 3 Spoils  │
                 │        → EXTRACT (bank loot) or PRESS ON (risk it) → repeat        │
                 └───────────────────────────┬───────────────────────────────────────┘
                                             │ feeds gold, loot, techniques, cosmetics
                                             ▼
   Spend spoils → Unlock/spec Disciplines → Build loadout → Enter THE CIRCUIT
                                             │
        ┌────────────────────────────────── THE CIRCUIT (equalized) ────────────────┐
        │  Ranked duel → Win/lose Trophies → Climb Arenas/Leagues → Seasonal reset   │
        │  Pay entry (gold/gems) → Games bracket → Win streak → Prize payout          │
        └────────────────────────────────────────────────────────────────────────────┘
```

**Session loop (per duel):** Read opponent's style → win the combat-triangle & Ward matchup → open with tempo (cadence control) → land a burst combo → survive their burst via combo-eat → close the kill before they stabilize.

### 4.2 The Tick System (primary, signature mechanic)

- **Tick length:** **0.6 s (600 ms)**, fixed and server-authoritative. The entire simulation advances in discrete ticks. A visible/audible **metronome** communicates the beat (see UI, §8).
- **One action per tick:** On each tick a gladiator may resolve exactly one primary action — **attack**, **move one tile**, **cast an invocation**, or **drink a draught** — plus *layered* consumption (see combo-eating). Actions issued mid-tick are **buffered** and resolve on the next tick boundary.
- **Weapon speed = attack interval in ticks.** Faster weapons swing more often for less per-hit; heavy weapons swing rarely for large hits. This is the core lever players manipulate.

| Weapon archetype | Speed (ticks) | Base hit (Tournament Standard) | Role |
|---|---|---|---|
| Twin Daggers / Dual Blades | 3 (1.8 s) | 4–13 | Fast pressure, poison, burst enabler |
| Gladius / Sica (short sword) | 4 (2.4 s) | 8–19 | Balanced all-rounder |
| Spear / Trident (reach) | 4 (2.4 s) | 7–17 | Poke, anti-gap-close |
| Retiarius Net-Trident | 4 (2.4 s) | 6–16 + root chance | Control, reach |
| Mace | 5 (3.0 s) | 12–24 | Armor pressure, Ward-break |
| Battleaxe / Cleaver | 6 (3.6 s) | 16–30 | Cleave, rage |
| Maul / Warhammer | 7 (4.2 s) | 22–40 | Burst finisher (slow) |
| Javelin / Sling (Ranged) | 4 (2.4 s) | 8–18 | Kiting, chip |
| War Bow (Ranged) | 5 (3.0 s) | 10–22 | Sustained ranged |
| Sand-Invocation Bolt (Magic) | 5 (3.0 s) | 8–20 + effect | Freeze/drain, triangle control |

- **Weapon switching:** Switching your equipped weapon is **instant (0-tick)** and can be **queued in the same tick as an attack**. This enables the signature **"switch combo"**: swap to a heavy spec weapon → fire its Flourish on that same tick for a huge burst, then swap back to a fast weapon to continue pressure. Loadouts hold **three quick-slots (A / B / C)** for hot-swapping.
- **Flourish specials (spec energy):** Each weapon has a signature **Flourish** funded by a **Flourish Energy** bar (0–100%; +3%/tick in combat, +5% on landing a hit, 50/100% cost tiers). Examples: Twin Daggers **"Gutter"** (50%: two rapid hits), Maul **"Sunder"** (100%: one 30–55 hit that partially ignores Wards), Sand **"Deep Freeze"** (50%: 8-tick root).

### 4.3 Eating, Combo-Eating & Draughts (consumable skill layer)

Healing is the counter to burst, and **how efficiently you heal within a tick is a core skill**:

- **Meals** (big heal, self-delay): e.g., *Roast Boar* **+22 HP**, adds a **3-tick attack delay** (you may still move while chewing). Eating a meal is your "oh no" button.
- **Quickbites** (combo food, no self-delay): e.g., *Salt Olives* **+9 HP**, adds **no attack delay of its own**.
- **The combo-eat:** You may consume **one Meal + one Quickbite on the same tick** — healing **~31 HP** while paying only the meal's 3-tick delay. Advanced players layer a **Draught sip** on the same tick as well (the **"one-tick trip"**): *Meal + Quickbite + Draught* = heal + heal + stat effect in a single tick — the maximum-value survival play.
- **Draughts** (potions, 0-tick sip that consumes the action): *Vigor* (+damage), *Keen* (+accuracy), *Bulwark* (+defense), *Reverent* (+Devotion restore), *Antidote* (cure poison/bleed). Draughts **boost/utility, they do not big-heal** — heals come from food, so the meal/quickbite economy stays central.
- **Status effects:** **Poison** (4 dmg / 2 ticks, 6 decaying stacks) and **Bleed** (3 dmg / tick for 6 ticks), applied by envenomed daggers and certain Flourishes; cured by *Antidote*.

> **Signature exchange:** A Maul **Sunder** (up to 55) into a fast-weapon follow-up can threaten ~65 across two ticks. The defender's *only* out is a well-timed **combo-eat (+31)** plus a Ward. Winning or losing that two-tick window is the heart of SANDSWORN PVP.

### 4.4 The Combat Triangle & Devotion (Wards / Zeals)

- **Combat triangle:** **Melee → Ranged → Magic → Melee.**
  - *Melee* beats *Ranged* (metal armor turns arrows).
  - *Ranged* beats *Magic* (hide armor resists invocations; range out-tempos casters).
  - *Magic* beats *Melee* (invocations pierce metal and can **freeze/root**).
- **Devotion system (the "prayer" layer):** A **Devotion pool (100)** funds overhead **Wards** and offensive/defensive **Zeals**:
  - **Wards** (damage-type protection): *Ward of Iron* (protect vs Melee), *Ward of Wind* (vs Ranged), *Ward of Sand* (vs Magic). Each drains **1 Devotion/tick** while active.
  - **Zeals** (boosts): *Zeal of the Bull/Hawk/Adder* (+Melee/Ranged/Magic power), *Zeal of the Turtle* (+defense), *Zeal of Fury* (large multi-stat, drains 3/tick).
- **Ward-flicking:** Toggling a Ward on for only the tick an attack lands (then off) spends near-zero Devotion — the SANDSWORN analog of prayer-flicking, a defining high-skill technique.
- **Freeze/root & immunity:** Roots (net, Deep Freeze) lock movement for N ticks; when a root expires the target gains a **5-tick root immunity** so no one is perma-locked. This creates the classic *freeze-kite vs. gap-close* dance between Magic/Ranged and Melee.

### 4.5 Movement, Positioning & Run Energy

- Duels take place on a **tiled arena floor**; moving one tile costs the tick's action. Positioning matters for reach weapons, ranged kiting, line-of-sight blockers, and arena hazards (§7).
- **Run Energy (100):** Sprinting (2 tiles/tick effective via run) drains 2/tick and regenerates 1/tick; walking is free. Kiting a frozen opponent, baiting out a combo-eat, or stalling for Flourish energy all spend positioning and stamina resources.

### 4.6 Character Progression — Disciplines (per-weapon talent trees)

There are **no hard classes**. Instead, each **weapon type has its own talent tree — a Discipline** — and players unlock and mix techniques across Disciplines to author a personal build (RuneScape-style freedom + Swords & Sandals gladiator identity). Node = **Technique**. Trees have **5 tiers**; deeper tiers gate on points spent in that Discipline.

**Example — Twin Daggers, "The Venom Path" (fully specced):**

| Tier | Technique | Effect |
|---|---|---|
| 1 | *Quickened Grip* | −1 tick to the first attack after a weapon switch (enables tighter switch combos) |
| 1 | *Coated Edge* | Basic hits apply 1 poison stack |
| 2 | *Twin Fangs* | Off-hand adds a 1-tick mini-jab on every third swing |
| 2 | *Deep Cut* | Poison stacks deal +1 and last +1 tick |
| 3 | *Gutter (Flourish, 50%)* | Two rapid hits (6–16 each); refunds 10% energy on kill |
| 3 | *Slippery* | 25% dodge on the tick after a weapon switch |
| 4 | *Hemorrhage* | Critical hits apply Bleed |
| 4 | *Venomancer* | Poison ignores 30% of target defense |
| 5 (capstone) | *Assassinate (Flourish, 100%)* | Massive burst vs. targets below 50% HP; executes at very low HP in The Deep Sands |

**Discipline set (each with its own tree, summarized):**

| Discipline | Fantasy / gladiator style | Tree identity |
|---|---|---|
| **Twin Daggers** | *Dimachaerus* | Venom Path — poison, switch-combos, burst |
| **Gladius & Shield** | *Murmillo* | Bulwark Path — sustain, Ward-break, counters |
| **Sica (curved sword)** | *Thraex* | Duelist's Path — bleeds, aggression, tempo |
| **Sword (pursuer)** | *Secutor* | Relentless Path — anti-kite, gap-close, momentum |
| **Spear & Shield** | *Hoplomachus* | Phalanx Path — reach, poke, anti-charge |
| **Net & Trident** | *Retiarius* | Snare Path — roots, reach control, disengage |
| **Javelin / Sling / Bow** | *Iaculator / Sagittarius* | Skirmisher's Path — kiting, chip, ranged burst |
| **Sand-Invocations** | *Haruspex* | Sandcaller's Path — freezes, drains, triangle control |

Plus a shared cross-cutting tree — **"Conditioning"** — for HP, Devotion pool, eat/switch speed, and Run Energy, so any build can invest in fundamentals.

- **Respec:** Redistributing Discipline points costs **gold (Denarii)**; a full wipe scales with total points spent. Encourages experimentation without being free.
- **Technique unlocks** are earned via play, Deep Sands extraction, and **Scroll** drops from Spoils Crates — never bought for power (see monetization).

### 4.7 Roguelike Extraction — "The Deep Sands"

The PvE/roguelike pillar and primary economy engine:

- **Structure:** Descend an underground arena complex in escalating **tiers**. Each tier is a duel vs. **AI opponents and async "ghosts"** (recorded loadouts/decisions of real players; no live latency dependency).
- **Permadeath runs:** You enter with a run-scoped gladiator seeded from your account build. Death ends the run.
- **Spoils screen (choose 1 of 3):** After each win, pick one reward — a **Technique**, a **Boon of the Arena Gods** (run-only relic, e.g., *"Bloodthirst: heal 3 on kill"*), a **stat boon**, or a **consumable/loot cache**. Slay-the-Spire / Hades-style meaningful reward tension.
- **Loot extraction:** Won loot accumulates as **unbanked spoils**. At each tier gate you choose to **EXTRACT** (safely bank everything, end the run) or **PRESS ON** (deeper tiers = richer rewards, but **death forfeits all unbanked spoils**). The core risk/reward decision.
- **Champions & Editors' Beasts:** Mini-boss "Champion" duels every 3 tiers and boss "Beast" encounters (e.g., the *Sand Lion*, the *Iron Colossus*) at milestones, each dropping premium Spoils and cosmetic-cores.

### 4.8 Game Modes & Competitive Structure (The Circuit)

All Circuit modes run under **Tournament Standard** normalization: **HP 100**, standardized food/draught stacks, fixed weapon base stats, and a capped **Technique Budget** so raw power is equal and *skill + build knowledge decides*.

**a) Ranked Ladder — the Trophy Road & Leagues** (Clash Royale-style)

Win a ranked duel → **gain Trophies**; lose → **lose Trophies** (matchmaking by a Glicko-derived rating; trophies are the visible ladder). Crossing thresholds unlocks **Arenas** (which also gate which Disciplines/content you've progressed toward in the wider game). In Ladder you play with the techniques **you have unlocked** (breadth is your mild edge, exactly like owning more cards), while power stays normalized.

| # | Arena / League | Trophies | Notable unlock |
|---|---|---|---|
| 1 | Training Yard | 0 | Tutorial, wooden cosmetics |
| 2 | The Dust Pits | 400 | Twin Daggers & Gladius Disciplines |
| 3 | Wooden Ring | 800 | **Classic Games** unlocked |
| 4 | Bronze Colosseum | 1,300 | Spear / Retiarius; arena hazards introduced |
| 5 | Iron Colosseum | 1,900 | Ranged (Iaculator) Discipline |
| 6 | Silver Colosseum | 2,600 | **Grand Games** unlocked |
| 7 | Golden Colosseum | 3,400 | Sand-Invocations (Haruspex) |
| 8 | Marble Arena | 4,300 | Draughts tier 2 |
| 9 | Imperial Arena | 5,300 | Seasonal reward tier up |
| 10 | Champion's Sands | 6,400 | **Legend track begins** |
| — | Contender League | 6,400–6,999 | Seasonal League ladder |
| — | Gladiator League | 7,000–7,599 | — |
| — | Praetorian League | 7,600–8,199 | — |
| — | **Elysian League** (Legend) | 8,200+ | Global leaderboard; season Top-N rewards |

- **Seasonal reset:** Each **~8-week season** ends with a soft reset. Trophy Road players above the Champion's Sands floor are pulled back toward it; **League** players reset to the League entry track and re-climb (Clash Royale Path-of-Legends style). Season rewards scale with peak League and finishing rank.

**b) Entry-fee Tournaments — the Games** (Clash Royale Grand/Classic Challenge structure)

Bracket format: **play until 3 losses**, rewards scale with **wins**. Under Tournament Standard **AND full technique access** (or a draft), so this is the purest "best player wins" mode.

| | **Classic Games** | **Grand Games** |
|---|---|---|
| **Entry** | 100 Gold *(or 10 Gems)* | 1,000 Gold *(or 100 Gems)* |
| **Format** | Win until 3 losses (max **8** wins) | Win until 3 losses (max **12** wins) |
| **Access requirement** | Wooden Ring (800 trophies) | Silver Colosseum (2,600 trophies) |
| **Prize curve** | Gold + Spoils Crates | Big Gold + Gems + premium Crates + exclusive cosmetic at max |

*Classic Games payout (illustrative):* 0 wins → 20 Gold consolation • 4 wins → 300 Gold + Bronze Crate • 6 wins → 700 Gold + Silver Crate • **8 wins → 1,200 Gold + Gold Crate + 50 Gems.**

*Grand Games payout (illustrative):* 3 wins → entry refunded in Gold • 5 wins → 1,000 Gold + 50 Gems • 9 wins → 5,000 Gold + 200 Gems + Champion Crate • **12 wins → 20,000 Gold + 500 Gems + season-exclusive "12-Win" cosmetic + Legendary Crate.**

**c) Other modes**
- **Free Duels (unranked):** casual PVP using your **real, non-normalized gear** — the one place Deep Sands power is felt directly in PVP, for players who want it.
- **Tag Sands (2v2):** normalized doubles for variety and social play.
- **Custom Games:** player-created bracket lobbies with a shareable passcode (community/creator tournaments), Tournament Standard by default.
- **Bloodmoon Games (seasonal LTM):** rotating rule-twist events (e.g., "Heavy Weapons Only," "No Wards," "Double Poison") for freshness.

### 4.9 Controls

SANDSWORN is click/tap-driven (RuneScape-style) rather than twitch, which keeps it fair across PC and mobile and latency-tolerant on the 0.6s tick.

| Input (PC / Mobile) | Action |
|---|---|
| Left-click / Tap enemy | Attack current target |
| Left-click / Tap tile | Move one tile toward target tile |
| Right-click / Long-press | Context menu (examine, target-info, alt-actions) |
| `1`–`8` / Consumable tray tap | Eat meal / quickbite / drink draught (supports same-tick combo-eat) |
| `Q` `E` / Weapon-slot tap (A·B·C) | Quick weapon switch |
| `Space` / Flourish button | Activate equipped weapon's Flourish |
| `F1`–`F3` / Overhead tray | Toggle Wards & Zeals (flicking) |
| `Tab` / Target button | Cycle/lock target (mostly 1v1) |

- **Input buffering:** Multiple queued inputs within one tick (e.g., *switch → attack → combo-eat*) all resolve together on the next tick boundary — this is *the* execution skill and must feel crisp and honest.

---

## 5. Story & Setting

*Deliberately lore-light — SANDSWORN is competition-first. Setting exists to justify systems and give cosmetics a home, not to gate play behind narrative.*

- **Setting:** The eternal-summer city-state of **Colossa**, a Mediterranean arena-metropolis where disputes, debts, and ambitions are all settled in the sand. The games are run by **the Editorial** (the games-masters who host, seed, and profit from the brackets) under the patronage of the **Arena Gods**, whose favor gladiators invoke as **Devotion**.
- **The player** is a **Sandsworn** — a gladiator (freeborn volunteer or debt-bound) fighting for coin, freedom, glory, and a place among the champions of the **Elysian League**.
- **Tone:** Grounded, sun-bleached, brutal-but-honorable. Bronze, blood, dust, and laurels. Occasional dark comedy from the Editorial's showmanship.
- **Narrative delivery:** Environmental and cosmetic storytelling; a light **"Road to the Sands"** onboarding arc via the Lanista; seasonal flavor themes (e.g., a "Bloodmoon" season). No branching campaign; no mandatory cutscenes.

---

## 6. Characters

Since there are **no hard classes**, "characters" are (a) the **archetypal gladiator styles** that emerge from Discipline builds, and (b) the framing **NPCs**.

**Archetypal builds (gladiator styles):**

| Style | Anchor Discipline | Plays like |
|---|---|---|
| **Murmillo** | Gladius & Shield | Tanky bruiser; sustain, Ward-break, punishes overextension |
| **Thraex** | Sica | Aggressive bleeder; tempo and pressure |
| **Dimachaerus** | Twin Daggers | Glass-cannon burst; poison and switch-combos |
| **Secutor** | Sword (pursuer) | Relentless anti-kite; hunts rangers and casters |
| **Hoplomachus** | Spear & Shield | Reach control; poke and spacing |
| **Retiarius** | Net & Trident | Snare/control specialist; reach + roots |
| **Sagittarius / Iaculator** | Bow / Javelin | Ranged kiter; chip and burst from distance |
| **Haruspex** | Sand-Invocations | Freeze-mage; triangle control, drains |

**Framing NPCs:**

| Character | Role | Notes |
|---|---|---|
| **Lanista Varro** | Trainer / menu guide | Runs your **Ludus** (home hub); teaches tick fundamentals and Disciplines |
| **The Editor** | Tournament host | Announces Games brackets, prize payouts, and seasonal events; the showman voice of The Circuit |
| **Champion NPCs** | Leaderboard bosses / Deep Sands Champions | Named recurring rivals (e.g., *Draba the Unbeaten*, *Kael of the Iron Gate*) used as skill benchmarks and boss ghosts |
| **The Arena Gods** | Flavor for Devotion | The *Bull*, *Hawk*, *Adder*, *Turtle* — patron icons behind Zeals/Wards |

---

## 7. Level / Arena Design

- **Structure:** Discrete **arena stages** (not an open world). Each arena is a tiled combat floor; layout meaningfully changes the tick meta (kiting range, line-of-sight, forced approaches).
- **Home hub — "The Ludus":** Your training school and menu space: loadout/Discipline screens, consumable crafting, Spoils Crates, tournament board, cosmetics/Ludus decoration, and the entrance to The Deep Sands.

**Circuit arena set (rotating in ranked/Games):**

| Arena | Layout twist | Meta effect |
|---|---|---|
| **The Open Pit** | Bare circular sand (neutral) | Pure duel; no cover — favors no one |
| **Pillared Hall** | Line-of-sight-blocking columns | Buffs kiters/casters (break LoS on freezes) |
| **The Flooded Cella** | Water tiles slow movement | Punishes kiting; helps gap-closers |
| **The Trapfloor** | Timed spike tiles / opening pits | Positioning hazard; zone control |
| **Beast Gates** | A neutral **Sand Lion** released mid-duel | Shared threat; forces re-positioning and tempo swings |
| **The Narrow Bridge** | Single-file choke over a drop | Extreme spacing/reach premium; ring-out risk |

- **Deep Sands (roguelike):** Procedurally themed **descending tiers** — Dust Pits → Iron Gates → Marble Vaults → the Deep Colosseum — with escalating hazards, Champion arenas every 3 tiers, and Beast boss chambers at milestones.
- **Pacing rule:** A duel should reach its first meaningful burst-exchange within ~20–30 seconds; arenas are tuned so no matchup can stall indefinitely (hazards, Run Energy drain, and Beast Gates all break stalemates).

---

## 8. UI/UX

- **Combat HUD (the signature screen):**
  - **Tick metronome** — a pulsing beat bar (visual + optional audio) so players can *see* the 0.6s tick and time switches/eats/flicks. Adjustable prominence; core teaching tool.
  - **Vitality (HP)**, **Devotion**, **Flourish Energy**, and **Run Energy** bars.
  - **Weapon quick-slots (A·B·C)** with speed/tick readout and switch-ready indicator.
  - **Consumable tray** with combo-eat affordance (meal + quickbite + draught stacking clearly shown).
  - **Overhead tray** for Wards/Zeals with flick-friendly toggles.
  - **Opponent panel:** HP, active Ward (damage-type icon), status effects (poison/bleed/root), and their weapon speed — the combat-triangle read at a glance.
  - **Attack-delay / cooldown pip** showing exactly when your next action lands (removes ambiguity; makes execution honest).
- **Meta screens:** Trophy Road, League ladder & global leaderboard, Games bracket board with live prize curve, Discipline trees (visual skill-tree canvas), loadout builder, Spoils Crate & inventory, Ludus/cosmetics, seasonal Laurel Pass track.
- **Onboarding:** A **"tick trainer"** tutorial (learn a switch-combo and a combo-eat against a dummy), then guided first duels. Contextual tips surface the metronome and combo timing.
- **Accessibility:**
  - **Tick Assist:** independently adjustable visual and audio tick cues; optional "next-action-ready" chime.
  - **Colorblind-safe** combat-triangle and status icons (shape + color, never color alone).
  - Remappable quick-switch / flick keys; input-buffer sensitivity options; one-handed mobile layout.
  - Text scaling, full subtitles, screen-shake and flash reduction.

---

## 9. Art Direction & Style

- **Visual style:** Stylized, readable **"bronze-age brutalist"** — sun-bleached sand, patinated bronze and iron armor, blood and dust particulate, dramatic hard shadows under a hot sky. High silhouette clarity so weapon type and gladiator style read instantly at a glance (competitive legibility over noise).
- **Reference touchpoints:** *Swords & Sandals* (tonal/gladiator charm and readability), gladiator-film production design (armor, arena scale), *Clash Royale* (clean, characterful, mobile-legible UI-forward presentation), *RuneScape* (functional combat readability).
- **Character customization:** Deep cosmetic gladiator creator — body, face, skin, warpaint, armor sets per style, weapon skins, dyes, victory poses, and **entrance parades**. Cosmetics are the primary reward and monetization surface, so the pipeline must support broad, mix-and-match variety.
- **Key visual rules:**
  1. **Damage type is always readable** — Melee/Ranged/Magic and Wards have unmistakable, colorblind-safe visual language.
  2. **The active gladiator's weapon speed reads from silhouette + swing arc.**
  3. **Cosmetics never obscure competitive information** (e.g., a flashy skin can't hide a Ward or status icon).

---

## 10. Audio Direction

- **Signature audio identity: the tick.** A subtle, satisfying **tick pulse** underpins combat and doubles as the metronome. Successful switch-combos, combo-eats, and Ward-flicks have crisp, distinct confirmations — audio *is* a skill-feedback channel here.
- **SFX priorities:** Weapon-type-distinct impacts (the *thunk* of a Maul vs. the *hiss* of Twin Daggers), Ward "shimmer" on a flicked block, the *gulp* of a combo-eat, freeze "crack," and Beast Gate roars.
- **Music:** Percussive, Mediterranean-brutalist score; sparse and tense in duel neutral, swelling on burst exchanges and match point. Adaptive layering tied to HP and Flourish state (low HP / full-spec = rising tension sting). The Editor's crowd swells on kills and comebacks for spectacle.
- **VO:** Light but characterful — the **Editor's** showman announcements (bracket calls, "12 wins!" fanfare), the **Lanista's** tutorial coaching, and gladiator grunts/effort barks. Full subtitle parity.

---

## 11. Technical Requirements

| Category | Target |
|---|---|
| **Engine** | Unity (LTS) with a **custom deterministic tick-simulation** layer (server-authoritative) *(engine TBD in prototype; Unity assumed for cross-platform + mobile reach)* |
| **Netcode** | Server-authoritative, **deterministic 600 ms tick** simulation with client prediction for movement and server resolution for combat; the coarse tick makes play latency-tolerant (good for mobile) |
| **Fairness & anti-cheat** | Deterministic sim + **full replays** for every ranked/Games match; server validation of all actions; input-rate and anomaly detection; competitive integrity is a top-tier requirement |
| **Matchmaking** | Trophy-visible ladder backed by a Glicko-derived hidden rating; latency- and region-aware; smurf/rating-abuse mitigation |
| **Platforms** | PC (Steam) + iOS + Android, **cross-play and cross-progression** via a unified account |
| **Backend** | Live services for accounts, economy (gold/gems), inventory, Disciplines, tournaments/brackets, seasons, leaderboards, and Deep Sands ghost storage |
| **Target performance** | 60 FPS on mid-range PC and modern phones; graceful scaling to low-end mobile at 30 FPS floor |
| **Save/state** | Server-authoritative account state; Deep Sands run state persisted for interrupt-resume; permadeath resolved server-side to prevent loss-avoidance exploits |
| **Localization** | EN at launch; FR, DE, ES, PT-BR, RU, TR, JP, KR, ZH targeted for global rollout |

---

## 12. Monetization

**Model:** Free-to-play; **strictly cosmetic + convenience**, with **no pay-to-win** — protected structurally by Tournament Standard normalization and by the rule that **purchasable items never grant combat power** in The Circuit.

**Currencies (a gold + gem economy, per brief):**

| Currency | Name | Type | Earned from | Spent on |
|---|---|---|---|---|
| **Gold** | *Denarii* | Soft | Duels, ladder, Deep Sands extraction, quests, Laurel Pass | Classic Games entry, Discipline respec, consumable crafting, dyes, Ludus décor |
| **Gems** | *Favor* | Premium | Real money; slow earn via achievements, ladder milestones, Games top finishes, Laurel Pass | Grand Games entry, crate speed-ups, cosmetic bundles, Laurel Pass premium, gold conversion |

**Storefront & systems:**
- **The Laurel Pass** (seasonal battle pass): free + premium tracks; rewards are cosmetics, gold, Favor, crates, and technique **Scrolls** (breadth, not power).
- **Cosmetic bundles:** armor sets per gladiator style, weapon skins, dyes, victory poses, **entrance parades**, arena skins, Ludus décor, and profile/leaderboard flair.
- **Spoils Crates:** earned from ladder win-slots, Games, and Deep Sands. Contain **cosmetics, gold, consumables, and technique Scrolls — never competitive power.** **Odds are fully disclosed.** Gems may **speed up** crate unlock timers (convenience only).
- **Gem packs** and a launch **Founder's Pack** (exclusive cosmetic set + Favor + Laurel Pass).
- **Entry fees are a first-class sink, not a paywall:** Games entry can be paid in **gold** (fully F2P-reachable) or gems, and skilled play returns entry-plus, so the competitive economy is self-sustaining for good players.

**Guardrails:** No power in any purchase; disclosed crate odds; entry-fee modes always have a gold path; equalized competition is never touched by spend. Fairness is a marketing pillar, not just a policy.

---

## 13. Production Plan / Milestones

| Milestone | Target | Deliverable |
|---|---|---|
| **Prototype** | Month 3 | Core **tick combat** feel: 2 Disciplines, weapon-switch combos, combo-eat, Wards, 1 arena, hot-seat/basic online 1v1 |
| **Vertical Slice** | Month 6 | Ranked 1v1 loop, 4 Disciplines, 4 arenas, tick-trainer onboarding, first-pass art/audio identity, deterministic netcode spike validated |
| **Alpha** | Month 11 | All 8 Disciplines + Conditioning, full Trophy Road, Classic/Grand Games brackets, The Deep Sands v1 (extraction + Spoils), economy v1 |
| **Closed Beta** | Month 15 | Cross-play PC+mobile, matchmaking + anti-cheat + replays, seasons/leagues, monetization v1, live-ops tooling, load/latency hardening |
| **Soft Launch** | Month 18 | Region-limited mobile + Steam Early Access; tune retention, economy, matchmaking, and combat balance on real data |
| **Global Launch** | Month 22 | Full launch, Season 1, Laurel Pass, marketing beat, esports-ready replay/spectator support |
| **Live-ops** | Post-launch | ~8-week seasons: new Disciplines/arenas, Bloodmoon LTMs, balance passes, cosmetic drops, competitive circuit |

**Team roles (full production, ~30):** Design (combat/systems/economy/live-ops), Engineering (deterministic netcode, backend/services, client, tools, anti-cheat), Art (characters/cosmetics, environments/arenas, UI, VFX), Audio, Production, QA/competitive-integrity, and Community/live-ops. Prototype phase runs lean (~6) and is gated on *proving the tick combat is fun before anything else is built.*

---

## 14. Risks & Open Questions

| Risk / Question | Impact | Mitigation / Notes |
|---|---|---|
| Tick combat may feel opaque or slow to new/mobile players | **High** | Metronome UI, tick-trainer onboarding, attack-delay pips; validate learnability in vertical-slice playtests before scaling content |
| Competitive integrity on a deterministic sim (cheating, botting, ghost-loadout abuse) | **High** | Server-authoritative sim, full replays, action validation, anomaly detection; treat as a launch-gating requirement |
| **Two Sands** model may confuse players ("why is my gear ignored in ranked?") | Medium | Explicit, repeated messaging; separate hubs/entrances; make progression *feel* rewarding via cosmetics, Deep Sands, and Free Duels |
| Progression could feel pointless if ranked is equalized | Medium | Progression buys breadth + cosmetics + PvE power; Free Duels give a non-normalized PvP outlet; frame equalization as prestige, not restriction |
| Balancing per-weapon Disciplines under Tournament Standard | Medium | Data-driven live balance, replay analytics, seasonal patch cadence; keep technique budgets tunable |
| Monetization fairness perception | Medium | Strict no-power rule, disclosed odds, gold path for all entry fees; make fairness a marketing pillar |
| Latency/regional fairness for real-time PVP | Medium | 600 ms tick is forgiving; region-aware MM; Deep Sands uses async ghosts to avoid live-latency dependency |
| Toxicity / smurfing / rating abuse | Medium | Rating-based MM, seasonal soft resets, reporting, matchmaking safeguards |
| **Card-combat alternative (Appendix 15.C):** pursue, or keep as R&D? | Open | Keep as a labeled alternative; do **not** split prototype focus — decide after tick-combat fun is proven |
| Real-time vs. async for Deep Sands opponents | Open | Leaning **async ghosts** for reliability/latency; revisit for a possible live "invasion" LTM |
| Permadeath severity / extraction loss harshness | Open | Tune loss stakes in soft launch; consider a low-stakes "practice sands" and a high-stakes "true" ladder |
| 2v2 (Tag Sands) at launch or post-launch? | Open | Likely post-launch to protect launch focus on 1v1 integrity |

---

## 15. Appendix

### 15.A Glossary

- **Tick** — the 0.6 s simulation step on which all actions resolve.
- **Switch-combo** — swapping weapons and firing a Flourish on the same tick for burst.
- **Combo-eat** — meal + quickbite (+ optional draught) consumed on one tick to out-heal a burst.
- **Ward-flicking** — toggling a protection Ward only on the tick damage lands, to conserve Devotion.
- **Flourish** — a weapon's signature special, funded by Flourish Energy.
- **Discipline** — a per-weapon-type talent tree; **Technique** — a node within it.
- **Devotion / Wards / Zeals** — the prayer-analog: pool + protection overheads + boosts.
- **The Deep Sands** — roguelike permadeath extraction mode (progression/loot).
- **The Circuit** — equalized competitive world (trophies + Games).
- **Tournament Standard** — the normalization that equalizes power in The Circuit.
- **Spoils / Boons** — Deep Sands run rewards; **Spoils Crates** — meta reward chests.
- **Gold (Denarii) / Gems (Favor)** — soft / premium currencies.

### 15.B Reference Tables

**Combat triangle:** Melee → Ranged → Magic → Melee (each beats the next).

**Consumable quick-reference (Tournament Standard):**

| Item | Type | Effect | Tick cost |
|---|---|---|---|
| Roast Boar | Meal | +22 HP | 3-tick attack delay |
| Salt Olives | Quickbite | +9 HP | none (combo-eatable) |
| Vigor Draught | Draught | +damage (timed) | 0-tick sip (uses action) |
| Bulwark Draught | Draught | +defense (timed) | 0-tick sip |
| Reverent Draught | Draught | +Devotion restore | 0-tick sip |
| Antidote | Draught | Cure poison/bleed | 0-tick sip |

**Flourish examples:** Twin Daggers *Gutter* (50%, double hit) • Maul *Sunder* (100%, 30–55, part-Ward-ignoring) • Battleaxe *Rampage* (50%, cleave + rage) • Sand *Deep Freeze* (50%, 8-tick root).

**Currencies:** Gold *(Denarii)* — soft; Gems *(Favor)* — premium. Entry fees: Classic 100 Gold / 10 Gems; Grand 1,000 Gold / 100 Gems.

---

### 15.C ALTERNATIVE COMBAT SYSTEM — Card-Based Duel Variant *(NOT the primary system)*

> **This section documents a clearly-labeled alternative direction referenced in the concept brief. The primary, canonical combat system for SANDSWORN is the tick system described in §4. The card variant below is preserved as a design branch / R&D option and is explicitly out of scope for the initial prototype.**

**Concept:** Replace the real-time tick loop with a **turn-based card duel** (Hearthstone-style). A gladiator's **Disciplines, weapons, and consumables become a deck of cards**; duels are resolved by drawing and playing cards over alternating turns.

**Sketch of rules:**
- **Resource:** a per-turn **Tempo** pool (grows each turn, à la mana), spent to play attack, maneuver, Ward, and consumable cards.
- **Deck as build:** your Disciplines define the card pool; deck-building replaces the live talent loadout, preserving the "author your own gladiator" pillar in a different shape.
- **Weapon speed → card cost/tempo:** the tick-timing fantasy is re-expressed as **card cost and "swing again" tempo cards** — fast weapons are cheap, low-value cards; heavy weapons are expensive, high-value cards.
- **Combo-eat → burst-heal cards** played in response; **Ward-flicking → reactive/secret cards**.
- **Roguelike synergy:** a card model maps naturally onto Slay-the-Spire-style Deep Sands reward picks (add-a-card / upgrade-a-card).

**Trade-offs vs. the tick system:**

| | Tick system (primary) | Card system (alternative) |
|---|---|---|
| Skill expression | Execution + timing under pressure | Deckbuilding + sequencing + resource math |
| Latency tolerance | High (coarse tick) | Very high (fully turn-gated) |
| Spectator legibility | Good (needs tick literacy) | High (discrete, visible plays) |
| Fit to brief's core ("tick like RuneScape") | **Direct match** | Divergent (a different game) |
| Randomness | Low (deterministic) | Higher (draw variance) — a competitive-integrity concern |

**Recommendation:** Keep as a documented alternative only. Do **not** split prototype focus; revisit **after** the tick combat's fun is proven, potentially as a spin-off mode or LTM rather than a replacement.

---

### 15.D External References / Moodboard

- **Combat/tick model:** RuneScape (tick timing, weapon-switch specs, combo-eating, prayer-flicking).
- **Tone/aesthetic:** Swords & Sandals (gladiator charm, readability); gladiator-film production design.
- **Competitive structure:** Clash Royale (trophy road, seasonal leagues, Grand/Classic Challenge entry-fee brackets, disclosed-odds monetization).
- **Roguelike/reward loop:** Slay the Spire, Hades (choose-one reward screens); extraction-shooter risk/reward (extract-or-press-on).
- **Card alternative (15.C only):** Hearthstone.
- Concept art, arena moodboards, and UI mocks: *(folder placeholder — to be created in pre-production)*

---

*End of SANDSWORN Game Design Document (v0.1, Concept).*
