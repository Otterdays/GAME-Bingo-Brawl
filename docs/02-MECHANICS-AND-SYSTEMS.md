# 02 — Mechanics & Systems Specification

This document defines the exact simulation rules, formulas, tables, and progression systems for **BINGO BRAWL**. Every number here serves as the tuning baseline for `src/content/` and `src/sim/`.

---

## 1. The Bingo Engine

### 1.1 Standard 75-Ball Configuration & Card Rules
- **Ball Pool:** Standard 75 balls (`1–75`) mapped across columns:
  - `B`: `1–15`
  - `I`: `16–30`
  - `N`: `31–45`
  - `G`: `46–60`
  - `O`: `61–75`
- **Card Layout:** `5×5` grid per NPC; center square `(2,2)` is `FREE` (pre-daubed).
- **Valid Win Patterns:** Any complete row (5), complete column (5), or either main diagonal (5). *(Late-game Venue mutators may optionally enable 4-Corners.)*

### 1.2 Caller Crank Cadence & Combo Hype
At the stage podium, holding/cranking spins the brass ball cage and calls the next ball:
- **Normal Cadence (`1 ball / 2.6s`):** `+1` Hype per ball; baseline NPC mishear chance (`4%`).
- **Combo Crank (`1 ball / 1.5s`, sustained 4+ balls):** Builds **Combo Hype** (`×1.5` → `×2.0` → `×2.5` Tips on round cashout), *but* raises **Mishear Rate (`+10%`)** and adds `+2` Room Temperature per hurried ball as seniors struggle to keep up.
- **Idle Stall Penalty:** Pausing calling for `>6.0s` outside an audit triggers impatience grumbles (`+3` Room Temp every `2s`).

### 1.3 NPC Daubing & Physical Tells
Each active NPC tracks:
- `card`: true 5×5 numbers + visible daubs (may diverge from reality if cheated/misheard).
- `patience`: `0–100` (modified by archetype & grudges).
- `tellState`: visible 3D animation + overhead micro-cue when an error/fraud occurs:
  - **Cupping Ear & Squinting** → Innocent Mishear risk.
  - **Sneaky Side-Glance & Hand Slide** → Bottlecap or Card Swap.
  - **Turning Card 180°** → Upside-Down `6`/`9` Flip.
  - **Rapid Elbow Scrub** → Counterfeit Neon Ink Smudge.

---

## 2. False-Bingo & Fraud Taxonomy (6 Distinct Types)

When an NPC yells *"BINGO!"*, their claim is either **LEGIT** or one of **6 concrete false/fraud types**:

| # | Type | Nature | Floor Tell (Before Call) | Audit Clipboard Evidence | Correct Action | False-Accusation Penalty* | Base Rage Delta |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **1** | **Innocent Mishear** (`B-14` vs `B-4`) | Honest Blunder | Cups ear, leans forward blinking | Daubed square shows uncalled off-by-10/phonetic sibling (e.g., `B-14` circled when `B-4` was called) | Click uncalled square → **FRAUD!** (or **FORGIVE** toggle if gentle perk) | `-$25` Tips, `+12` Temp | `+8` (grumbles unless Temp high) |
| **2** | **Upside-Down `6`/`9` Flip** | Sneaky / Confused | Rotates paper card 180° under chin | Card orientation arrow is inverted; a `6`/`9`/`66`/`69` square reads backward against the called list | Click inverted square or flip-corner badge → **FRAUD!** | `-$30` Tips, `+15` Temp | `+16` |
| **3** | **Borrowed Bottlecap Cover** | Blatant Fraud | Furtive side-glance, slides metallic cap from pocket | Square has a shiny **bottlecap** sitting over an uncalled number | Click bottlecap square → **FRAUD!** | `-$35` Tips, `+18` Temp | `+26` |
| **4** | **Counterfeit Neon Ink Smudge** | Blatant Fraud | Heavy frantic thumping, neon smear on sleeve | Square shows messy off-color/over-sized ink blot covering an uncalled number | Click smudged square → **FRAUD!** | `-$35` Tips, `+18` Temp | `+28` |
| **5** | **Free-Space Misunderstanding** | Honest Blunder | Nervous sweating, double-tapping table | Usually a **Clueless Newbie** claiming a 4-square line that skips `FREE` or treats an edge square as a second Free Space | Click bogus missing/extra free square → **FRAUD!** | `-$20` Tips, `+10` Temp | `+10` (high panic) |
| **6** | **Sleight-of-Hand Card Swap** | Master Fraud | Swaps cards with neighboring knocked-out/distracted table | Serial/card-color ID on clipboard header mismatches seat color, OR shows impossible pre-daubed numbers | Click mismatched Card Serial Header → **FRAUD!** | `-$45` Tips, `+22` Temp | `+36` |

*\*False-Accusation Penalty applies when the player marks **FRAUD!** on a **LEGIT** Bingo, or misses the audit timer (`6.0s`).*

### Audit Verdict Outcomes
- **Correct LEGIT Call:** Base pot payout (`+$60`–`$120`), crowd claps (`-8` Room Temp), round advances cleanly.
- **Correct FRAUD! Exposure:** Fraud payout (`$75` base × **Standoff Multiplier** × **Combo Hype**), claimant exposed under courtroom spotlight, **Verdict Fuse** begins.
- **Wrong / Missed Audit:** Fraud gets away with prize pot (loses round payout), `-$25` to `-$45` Tips penalty, `+10` to `+22` Room Temp spike, crowd boos.

---

## 3. The Instigator's Standoff (Risk-Reward Greed Mechanic)

When an NPC yells *"BINGO!"*, they stand up and walk down the aisle toward the stage podium over `4.5s`. The player can yell **"CHECK THE CARD!"** at any point before they reach the stage:

| Zone | Time Elapsed | Payout Multiplier | Added Rage Delta | Instant First-Punch Chance |
| :--- | :---: | :---: | :---: | :---: |
| **Instant Table Callout** | `0.0s – 1.5s` | `1.0×` | `+0` | `5%` |
| **Mid-Aisle Strut** | `1.5s – 3.2s` | `1.75×` | `+12` | `25%` |
| **Stage Steps Standoff** | `3.2s – 4.5s` | `2.75×` | `+25` | `60%` |
| **Reached Stage Unchallenged** | `> 4.5s` | `0×` (Stole Prize!) | `+15` | `0%` (Crowd riots if blatant!) |

**Design Intent:** Skilled players intentionally stall known frauds into the **Stage Steps** zone to farm `2.75×` payouts—accepting that exposing them right next to the **Weaponized Stage Prize** almost guarantees they grab it and swing!

---

## 4. Room Temperature, Verdict Fuse & Faction Grudges

### 4.1 Room Temperature (`0–100`)
A persistent hall-wide tension meter across the night (only cools `-15` between rounds unless mitigated by upgrades):
- `+2` per hurried combo ball; `+3` per stall tick.
- `+8` to `+36` on exposed fraud (per Fraud Table + Standoff Delta).
- `+15` whenever two rival faction members sit adjacent or are hit by the **Swap Ball**.
- `-12` on a **Legit Winner**, `-18` from **Warm Cocoa Pitchers** or **Chamomile Ball**.

### 4.2 The 1.5s Verdict Fuse Formula
When a fraud is exposed, calculate **Trigger Score**:
$$\text{TriggerScore} = \text{RoomTemp} + \text{FraudRageDelta} + \text{StandoffDelta} + \text{RivalAdjacencyBonus} - \text{CallerComposureBonus}$$

- **Score `< 35` (Deflated Grumble):** Eyebrows pop, fraud stiffens, mutters an excuse, sits down embarrassed. No brawl (`+5` Temp).
- **Score `35 – 69` (Local Table Scuffle):** Fraud flips *their* table; only their tablemates + immediate faction rivals brawl for `10s`.
- **Score `>= 70` (All-Out Hall Riot!):** Record scratch → sirens/organ chord → **every active NPC grabs the nearest prop or stage prize** for `15s` (up to `18s` in late venues).

### 4.3 Cross-Round Grudges & Persistent States
- Knocked-out frauds are dragged to the **Timeout Corner** (skipping the next round, thinning rival tables).
- Any NPC struck by another NPC during a brawl gains a persistent **Grudge Link** (`+15` aggression toward that attacker next round + visibly mean-mugs them across the floor).
- Spilled coffee / broken tables create messy floor zones that turn adjacent squares into accidental `FREE` smudges or slow movement.

---

## 5. Playable Brawl Mechanics & Prop Physics Catalog

During a brawl, **the player has agency and purpose**: protect high-value venue items, stun rampaging NPCs before they smash furniture (preserving your Insurance Budget), steer brawlers into rivals, and charge the **Referee Whistle**.

### 5.1 Offensive & Chaos Props (NPCs & Player Can Use)
| Prop | Physics Behavior & Comedy Effect | Insurance Repair Cost (If Broken) |
| :--- | :--- | :---: |
| **Aluminum Folding Chair** | Heavy melee swing or boomerang toss; folds *around* NPC heads on impact (`2.5s` stun + *CLANG!*). | `$35` |
| **Jumbo Neon Dauber** | Thrown projectile or close-range splat; paints victim's face neon pink/green (`3.0s` blind wander) + wall decal. | `$10` |
| **Stainless Steel Soup Thermos** | High-knockback swing by Thermos Syndicate; spills hot soup puddle (slip hazard `5s`). | `$25` |
| **Brass Ball Cage** | If tipped/tackled, spills up to **75 bouncy balls** across the linoleum—turning the floor into a slapstick slip-and-slide! | `$90` |
| **Weaponized Stage Prize** | Venue-unique centerpiece on stage pedestal; strongest knockback weapon in the hall (e.g., Rotisserie Chicken, Waffle Iron, Mobility Scooter!). | `$60–$140` |

### 5.2 Player Peacekeeper Tools (Spawned / Upgraded in Hall)
| Tool | Mechanic |
| :--- | :--- |
| **Referee Whistle** | Hold `Q` / `LB` (`1.6s` charge, slowed while moving) to unleash a shockwave blast. **Ends the brawl early** once at least `6s` have elapsed or `>= 50%` of brawlers are stunned/calm. |
| **Warm Cocoa Pitcher** | Splashes a calming puddle/arc; instantly calms 1–2 NPCs (`-15` rage) and washes off neon ink blinds. |
| **Decoy Bingo Chip Bag** | Toss onto floor; nearby greedy NPCs stop fighting for `3s` to scramble for "lucky chips." |
| **Compressed Airhorn** | Point-blank cone interrupts mid-swing windups (`1.5s` freeze + eyebrows pop), great for saving a fragile neon sign or ball cage. |

---

## 6. Rigged Hopper Deckbuilding & Back-Room Shop (Between Nights)

Between nights, after paying **Rent**, spend remaining Cash on **3 randomized shop slots** (with rerolls) across three categories:

### 6.1 Rigged Hopper Balls (Loaded Into Next Night's Cage)
| Special Ball | Cost | Effect When Drawn During Call Phase | Synergy Note |
| :--- | :---: | :--- | :--- |
| **Swap Ball** | `$65` | Forces two random adjacent NPCs to trade bingo cards mid-round; sparks instant suspicion (`+10` Temp). | Triggers Card Swap tells & faction rivalries! |
| **Gaslight Ball** | `$75` | Announces a slightly shifted number (`±10`) to one side of the hall, inducing harmless Mishears on demand. | Free Standoff Cash farming without massive rage! |
| **Riot Ball** | `$80` | Doubles Room Temp gain *and* Tabloid Virality Score Multiplier (`×2.0`) for the rest of the round. | High-risk cash printer when paired with Bolted Tables. |
| **Espresso Ball** | `$70` | Nearest 3 NPCs gain `+50%` daub & brawl movement speed (`+12` Temp). | Turns friendly NPCs into flying chaos missiles. |
| **Golden Tip Ball** | `$85` | Calling this ball drops shiny `$35` tip chips onto two tables—which NPCs fight over if a brawl triggers. | Rewards diving into the brawl to scoop cash! |
| **Denture Magnet Ball** | `$60` | Pops dentures out of 2 random seniors on draw; stuns them briefly (`-1` competitor) + hilarious *ding*. | Thinning crowded late-game halls. |
| **Decoy 6/9 Ball** | `$70` | Makes all `6`/`9` numbers glow ambiguously on NPC cards for 20s, spiking Flip frauds. | Easy audit reads for skilled spotters. |
| **Chamomile Peace Ball** | `$55` | Instantly cools Room Temp by `-25` and calms one furious table. | Emergency brake when Insurance Budget is near `$0`. |

### 6.2 Caller Perks (Passive Run Modifiers)
| Perk | Cost | Effect |
| :--- | :---: | :--- |
| **Reading Glasses of Truth** | `$90` | Highlights Card Serial color & upside-down orientation arrows instantly in Audit Clipboard. |
| **Lung Capacity** | `$80` | Referee Whistle charges `40%` faster and pushes brawlers back 50% farther. |
| **Sympathy Ink Packet** | `$110` | Once per round during Call Phase, flick counterfeit ink onto an innocent rival's card to frame them! |
| **Asbestos Bowtie** | `$95` | Player takes `50%` shorter ragdoll stun from thrown folding chairs and thermoses. |
| **Tabloid Bribe** | `$105` | Increases Tabloid Virality payout multiplier by `+0.5×` per broken denture or stage-prize hit. |
| **Speed Crank Grease** | `$85` | Combo Hype maxes out at `×3.0` instead of `×2.5` with `25%` less stall-temp penalty. |

### 6.3 Venue Upgrades (Insurance & Infrastructure)
| Upgrade | Cost | Effect |
| :--- | :---: | :--- |
| **Bolted-Down Tables** | `$100` | Tables resist flipping until Trigger Score `>= 75` (cuts repair bills sharply). |
| **Velcro Carpet** | `$90` | Spilled bingo balls lose velocity `60%` faster, shrinking slip-and-slide zones. |
| **Cage Plexiglass Shield** | `$120` | Brass ball cage can absorb 2 direct chair hits before tipping over. |
| **Hire "Big Earl" (Bouncer)** | `$140` | Places 1 friendly low-poly bouncer by the stage who grabs & drags stunned cheaters to Timeout automatically. |
| **Duct-Tape Repair Crew** | `$75` | Halves repair costs for damaged chairs, lamps, and signs between rounds. |
| **Padded Folding Chairs** | `$85` | Chair impacts deal full comedic stun *without* breaking the chair (`$0` repair cost). |

---

## 7. Tabloid Front Page & Scoring System

At the end of every round involving a scuffle/riot (or dramatic expose), the renderer captures the **Peak Frame**—either the first folding chair launched or the highest physics-impulse impact during the brawl—and prints a diegetic **Local Tabloid Newspaper**:

- **Front-Page Photo:** Desaturated, high-contrast snapshot of the frozen ragdoll chaos with red circle callout around the offender.
- **Procedural Headline:** `[Count] [Adjective] OVER [Stage Prize / Absurd Cause]` (e.g., *"9 SENIORS CLASH OVER LUKEWARM CHICKEN"*).
- **Itemized Insurance Receipt:** Lists exact broken props (`2× Folding Chairs: -$70`, `3× Dentures: -$45`, `1× Load-Bearing Toupee: -$15`).
- **Tabloid Virality Score Formula:**
  $$\text{RoundScore} = (\text{AuditPayout} \times \text{StandoffMult} \times \text{ComboHype}) + (\text{ViralityBonus} - \text{DamageCost})$$
  Where `ViralityBonus` scales cleanly with unique prop interactions, stage-prize hits, and airborne ragdoll airtime—rewarding hilarious physical comedy *without* wrecking high-cost fixtures like the Brass Ball Cage.
