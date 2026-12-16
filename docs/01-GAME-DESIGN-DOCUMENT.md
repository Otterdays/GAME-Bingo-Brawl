# 01 — Game Design Document (GDD): BINGO BRAWL

> *"Papers, Please meets Gang Beasts in a church basement full of furious retirees."*

---

## 1. Vision & Elevator Pitch

**BINGO BRAWL** is a crafted low-poly 3/4-diorama comedy roguelike where you manage escalating community Bingo nights as the **Caller / Floor Manager**. Crank the brass ball cage to drive crowd hype, lean across felt tables to audit suspicious *"BINGO!"* claims under spotlight pressure, and—when exposing a cheater lights the fuse—sprint through flying folding chairs, blinding neon daubers, and spilled bingo balls to steer the riot, protect your venue's insurance budget, and print tomorrow's tabloid front page.

Every clean night barely pays the bills. **Profit comes from dancing on the razor's edge of chaos**—egging on cheaters for bigger payouts, rigging the hopper between nights, and surviving the fallout long enough to Make Rent across five absurdly escalating venues.

---

## 2. Hit-Game DNA (What We Borrow & Why)

| Inspiration | What We Take | How It Lives in BINGO BRAWL |
| :--- | :--- | :--- |
| ***Papers, Please*** | Tactile document verification under ticking tension | 5-second Clipboard Card Audits matching called numbers, spotting 6 distinct fraud & blunder types, slamming **LEGIT** or **FRAUD!** |
| ***Overcooked / PlateUp!*** | Spatial juggling across a busy floor | Sprinting between the stage ball cage, ringing tables, knocked-over props, and post-round cleanup before the next round starts |
| ***Balatro*** | Synergistic rule-breaking deckbuilding | Drafting **Rigged Hopper Balls** (*Swap*, *Gaslight*, *Riot*, *Espresso*) and **Caller Perks** between nights to engineer wild scoring engines |
| ***Gang Beasts*** | Expressive physics slapstick & improvised weapons | Ragdoll folding-chair tackles, neon ink face-splats, runaway 75-ball floor hazards, and weaponized stage prizes |
| ***Untitled Goose Game*** | Affectionate small-town mischief & physical comedy | Whistle fakeouts, popping eyebrows, flying dentures, persistent wreckage, and NPCs holding petty grudges |

---

## 3. Design Pillars & Anti-Pillars

### Sacred Pillars
1. **Controlled Chaos Pays the Bills:** Safe play earns pocket change. Delaying a callout during the *Instigator's Standoff* or dropping rigged balls multiplies tips and hype—at the cost of Room Temperature and flying furniture.
2. **Readability Inside Slapstick:** No matter how many chairs fly, the player can always clearly read the called-number board, spotted tells, and audit clipboard in under two seconds.
3. **Every Prop Has a Punchline:** Everything bolted down on stage—including the grand prize itself—is either a physical clue, a projectile, a hazard, or a weapon once someone snaps.
4. **Consequences Carry Forward:** Scuffed tables, neon wall splatters, knocked-out cheaters, bruised foreheads, and faction rivalries persist across every round of a night, turning each shift into a rolling escalation story.

### Anti-Pillars (What BINGO BRAWL Is NOT)
- **Not a slow idle bingo simulator:** Waiting passively for numbers is dead air. Active cranking, floor tells, and standoff greed keep hands moving every second.
- **Not a pure luck slot machine:** Every false bingo is fair, readable, and deterministic from simulation state; skilled players spot tells early and play the crowd intentionally.
- **Not a stiff menu game:** Audits, score multipliers, wreckage, and prizes live inside the physical diorama whenever possible.
- **Not mean-spirited:** Comedy comes from petty competitive stubbornness, absurd small-town prizes, and cartoon ragdoll physics—never cruelty.

---

## 4. The 5-Phase Core Loop

Each **Night** takes place in one Venue and consists of **3–4 Rounds** (plus a post-night **Pay Rent & Back-Room Shop** phase).

```mermaid
stateDiagram-v2
    [*] --> CallPhase
    CallPhase --> ChallengeStandoff: NPC shouts BINGO!
    ChallengeStandoff --> CardAudit: Player engages table / Caller check
    CardAudit --> VerdictFuse: Verdict slammed (LEGIT or FRAUD!)
    VerdictFuse --> CallPhase: Fuse < 35 (Grumble & sit)
    VerdictFuse --> BrawlPhase: Fuse >= 35 (Scuffle or Riot!)
    BrawlPhase --> TabloidCleanup: Referee Whistle blown / timer ends
    TabloidCleanup --> CallPhase: Round < NightMaxRounds
    TabloidCleanup --> NightShop: Night complete & Rent Check
    NightShop --> CallPhase: Next Venue Night
    NightShop --> [*]: Run Won (Night 5 cleared) or Evicted
```

### Phase Breakdown
1. **Call Phase:** Stand at the stage podium and crank the brass cage (hold/mash or spin stick). Faster cranking builds your **Combo Hype** multiplier and speeds up round pacing, *but* makes noisy NPCs more likely to mishear numbers or sneak a cheat. Watch tables for physical tells while calling.
2. **"BINGO!" Challenge & Instigator's Standoff:** An NPC shoots upright yelling *"BINGO!"* and begins marching toward the stage.
   - Challenge **immediately** (`1.0x` honesty bonus), OR let them strut to **Mid-Aisle** (`1.75x`) or **Stage Steps** (`2.75x`) before yelling *"CHECK THE CARD!"*. The longer you let them gloat in front of the hall, the higher the payout—and the greater the odds they swing first.
3. **Card Audit Verdict (*Papers, Please*-Fast Overlay):** A spotlight snaps onto the table. Your Clipboard pops up showing the claimant's 5×5 bingo card beside the live Called Board. Inspect within 6 seconds:
   - Click **LEGIT** if a valid 5-in-a-row line matches called balls.
   - Or click the **exact bogus square** (or flipped card corner / smudge / bottlecap) and slam **FRAUD!**.
   - Misdiagnosing a legit winner humiliates *you*, drops Hype, and spikes Room Temp.
4. **Verdict Fuse (1.5s) & Playable Slapstick Brawl (12–18s):**
   - Record scratch! Eyebrows pop off. Depending on **Room Temperature (0–100)** + **Fraud Type** + **Faction Grudges**, the hall either laughs it off (`<35`), erupts in a local table scuffle (`35–69`), or explodes into an all-out hall riot (`>=70`).
   - During a brawl, you physically sprint through the diorama: grab/throw folding chairs, blind rampaging NPCs with neon daubers, dodge runaway bingo balls, toss **warm cocoa** or blast the **airhorn** to stall rioters, protect stage prizes, and **charge + blow the Referee Whistle** to end the brawl cleanly.
5. **Tabloid Front Page, Persistent Wreckage & Back-Room Shop:**
   - The round freezes on the most dramatic mid-air chair/prop frame and prints a local tabloid front page (*"7 INJURED OVER $14 ROTISSERIE CHICKEN"*) with an itemized insurance deduction and Hype Score Multiplier.
   - Knocked-out frauds sit in the **Timeout Corner** for the next round; broken furniture gets duct-taped; bruised NPCs carry grudges forward.
   - At the end of each Night, pay **Rent**, cover any over-budget **Insurance Damages**, and spend remaining **Tips & Cash** in the Back-Room Shop on **Rigged Hopper Balls**, **Caller Perks**, and **Venue Upgrades**.

---

## 5. Player Role, Camera & Controls

- **Player Role:** **The Caller / Floor Manager** — chunky, expressive low-poly avatar with bowtie, visor, headset mic, and Referee Whistle. You run the podium *and* patrol the floor.
- **Camera:** Fixed-angle **3/4 Toybox Diorama** (inspired by *Overcooked* and *Untitled Goose Game*) framing the stage, aisles, and all tables simultaneously. Gently tracks player movement with subtle edge framing; dynamically punches in with a **Courtroom Spotlight** during Verdict Audits and shakes on heavy prop impacts.
- **Controls (Full Parity Between Keyboard+Mouse & Gamepad):**

| Action | Keyboard + Mouse | Gamepad |
| :--- | :--- | :--- |
| **Move Floor Manager** | `WASD` / Arrow Keys | Left Stick |
| **Aim / Lean / Throw Target** | Mouse Cursor | Right Stick |
| **Crank Cage / Interact / Grab Prop** | `E` or `Left Click` (hold to crank) | `X` / `Square` (or Right Trigger to crank) |
| **Challenge *"BINGO!"* / Call Audit** | `Space` / Click claimant banner | `Y` / `Triangle` |
| **Audit: Mark Square / Slam FRAUD / LEGIT** | `Left Click` square + `F` / `R` buttons | D-Pad / Stick + `A` (Fraud) / `B` (Legit) |
| **Throw / Swing Held Prop / Fire Dauber** | `Left Click` (hold to charge throw) | `Right Trigger` |
| **Dodge Dash / Dive** | `Shift` or `Right Click` | `B` / `Circle` |
| **Charge & Blow Referee Whistle** | Hold `Q` (brawl phase) | Hold `Left Bumper` |

---

## 6. Dual-Pressure Economy & 5-Night "Make Rent" Circuit

You balance **two opposing meters** every night across 5 escalating venues:

1. **Cash & Tips (Offense / Greed):** Earned from **Combo Hype** (fast calling), **Correct Fraud Callouts** × **Standoff Multiplier**, and **Tabloid Virality** (spectacular brawls without destroying critical gear). Required to **Pay Rent** at the end of the night and buy **Back-Room Shop** builds.
2. **Venue Integrity / Insurance Budget (Defense / Survival):** Starts each night at a venue-specific cap (e.g., `$500` in St. Jude's Basement). Every shattered lamp, folded chair, spilled ball cage, broken denture, or wall splat deducts repair costs. Exceeding the Insurance Budget drains your personal Cash directly—and failing to Make Rent ends the run (**EVICTED!**).

| Night | Venue | Stage Prize (Becomes Brawl Weapon!) | Rent Target |
| :---: | :--- | :--- | :---: |
| **1** | *St. Jude's Damp Basement* | Lukewarm Rotisserie Chicken | `$250` |
| **2** | *Sunset Pines Rec Hall* | Chrome Waffle Iron | `$450` |
| **3** | *VFW Post #409* | Mounted Plastic Bass Plaque | `$700` |
| **4** | *The Lucky Lady Riverboat* | Brass Ship's Bell | `$1,050` |
| **5** | *The Golden Dauber Dome* | Solid-Gold Mobility Scooter | `$1,500` |

---

## 7. Post-1.0 Extension Vision (Out of v1 Scope)

Because our simulation layer (`src/sim/`) is decoupled from rendering and input (`PlayerCommand` / `SimEvent`), two high-demand party modes are planned **strictly for Post-1.0** without delaying the solo roguelike:
- **Couch / Online Party Mode:** Players sit as competing Contestants framing rivals with counterfeit ink dots, bluffing false bingos, and swinging folding chairs directly.
- **Streamer Heckler Mode:** Chat or couch spectators adopt an NPC, spend cooldowns to slip espresso shots, swap cards mid-round, or shout phantom *"BINGO!"* calls from the back row.
