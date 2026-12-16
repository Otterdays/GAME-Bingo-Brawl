# 06 — Roadmap, Milestones & Risk Management

Every milestone ends with a **Playtest Exit Gate**—we do not add new content or polish layers until the previous gate proves genuinely fun and stable in playtesting.

---

## Milestone 0 — Toybox Proof ("Is The Core Gag Hilarious?")
**Goal:** Prove the physical comedy of cranking a bingo cage, spotting a blatant fake bingo, and surviving a folding-chair slapstick brawl in a single barebones low-poly basement room.

- [ ] Scaffold Vite + TypeScript 5 + Three.js + Rapier3D (`@dimforge/rapier3d-compat`) + Vitest project layout per `docs/05`.
- [ ] Pure `src/sim/` seeded RNG + basic 75-ball draw + 1 fraud case (`Borrowed Bottlecap Cover`) + Room Temp threshold.
- [ ] Walkable 3/4 Floor Manager capsule (`WASD` + Mouse) on *St. Jude's* test floor with crankable ball cage.
- [ ] 6 modular low-poly NPC capsules with procedural eyebrow pop, jaw drop, plank-tip freeze, and windmill charge.
- [ ] 3 interactive physics props: Aluminum Folding Chair (breakable), Jumbo Neon Dauber projectile, and Brass Ball Cage (75-ball spill with pool sleep).
- [ ] Working **Referee Whistle** charge to end brawl and sweep props aside.

**Playtest Exit Gate:** Put the build in front of a fresh player for 30 seconds; exposing a fake bingo and watching/dodging the resulting chair brawl produces an audible laugh on the very first run, at locked `60 FPS`.

---

## Milestone 1 — Vertical Slice ("One Perfect Night")
**Goal:** Complete one full playable Night in *St. Jude's Damp Basement* (`3 rounds`) with all 6 fraud/error types, Clipboard Audit UI, Standoff tension, Tabloid Front Page, and basic sound/juice.

- [ ] Implement all **6 Fraud / Blunder Types** and readable floor tell animations (`Innocent Mishear`, `6/9 Flip`, `Bottlecap`, `Ink Smudge`, `Free-Space Misread`, `Card Swap`).
- [ ] Build diegetic **Clipboard Card Audit** overlay (`6s` spotlight timer, click suspect square + `FRAUD!` / `LEGIT`).
- [ ] Implement **Instigator's Standoff** (`1.0×` / `1.75×` / `2.75×` payout multiplier + instant-punch risk).
- [ ] Add **Tabloid Front Page** freeze-frame camera capture, headline generator, and itemized Insurance Receipt.
- [ ] Add **Persistent Wreckage** across the 3 rounds of the night (duct-taped tables, neon ink splatters, Timeout Corner, bruised NPCs + ice packs).
- [ ] Wire baseline Web Audio foley (cage rattle, dauber *thwip*, challenge bell *ding*, chair *CLANG*, whistle trill) + hitstop + camera trauma shake.
- [ ] Complete headless Vitest unit suites for `bingoEngine`, `fraudEngine`, and `tensionAndBrawl`.

**Playtest Exit Gate:** A player finishes Night 1 end-to-end (`3 rounds` → Rent Check), intentionally stalls at least one cheater to Stage Steps for `2.75×` greed, and reads a funny accurate Tabloid Front Page afterward.

---

## Milestone 2 — Roguelike Depth & Hopper Deckbuilding
**Goal:** Turn one playable night into an addictive, build-driven roguelike loop (*Balatro*-style hopper rigging + economy pressure).

- [ ] Build **Back-Room Shop** modal between nights (3 shop slots + reroll + persistent Cash/Rent Ledger).
- [ ] Implement all **8 Rigged Hopper Balls** (`Swap`, `Gaslight`, `Riot`, `Espresso`, `Golden Tip`, `Denture Magnet`, `Decoy 6/9`, `Chamomile Peace`).
- [ ] Implement all **6 Caller Perks** (including **Sympathy Ink Packet** player frame-job ability!) and **6 Venue Upgrades** (including **Big Earl** friendly bouncer AI).
- [ ] Implement all **4 Peacekeeper Tools** (`Referee Whistle`, `Warm Cocoa Pitcher`, `Decoy Chip Bag`, `Compressed Airhorn`).
- [ ] Complete `economyAndShop.test.ts` validating rent curve, repair deductions, and shop invariants across simulated 5-night runs.

**Playtest Exit Gate:** Two runs back-to-back feel mechanically distinct based on drafted balls/perks (e.g., an *Instigator Riot Cash-Printer* build vs. a *Strict Bolted-Table Clean Caller* build).

---

## Milestone 3 — Full 5-Venue Circuit & Cast
**Goal:** Scale content across the complete 5-night circuit, full faction cast, weaponized prizes, and cross-round rivalry drama.

- [ ] Build all **5 Venues** (*St. Jude's Basement*, *Sunset Pines Rec Hall*, *VFW Post #409*, *Lucky Lady Riverboat* with rocking tilt, *Golden Dauber Dome*) with custom palettes & ambient breakables.
- [ ] Implement all **5 Weaponized Stage Prizes** (*Rotisserie Chicken*, *Chrome Waffle Iron*, *Singing Bass Plaque*, *Brass Ship's Bell*, *Solid-Gold Mobility Scooter*).
- [ ] Implement all **6 NPC Factions** with distinct modular silhouettes/hats/props and the full **6×6 Faction Rivalry Matrix**.
- [ ] Add **Persistent Grudge Links** across rounds (bruised NPCs glare across tables and auto-target rivals when the next brawl starts).

**Playtest Exit Gate:** Players can complete a full 5-Night Circuit run from Church Basement to Golden Dauber Dome with zero physics softlocks, noticeable escalation at every venue, and clear faction-driven chaos.

---

## Milestone 4 — Juice, Audio Polish & Release Prep
**Goal:** Elevate presentation, audio, controls, accessibility, and desktop packaging to commercial indie quality.

- [ ] Adaptive **4-Stem Dynamic Soundtrack** (Lounge Organ → Drumroll → Spotlight Silence → Polka-Punk Brawl Brass).
- [ ] Full **Simlish Chatter Synth** + deadpan English number/outburst callouts + PA mic feedback squeal.
- [ ] Full **Gamepad parity**, key rebinding, colorblind-safe dauber shapes/patterns, high-contrast card numbers, and camera shake / hitstop sliders.
- [ ] Performance profiling pass confirming `< 150` draw calls and `60 FPS` on integrated laptops.
- [ ] **Tauri** desktop wrapper + Steam-ready settings, save persistence (`localStorage` / file save), and run stats screen.

**Playtest Exit Gate:** Zero P0/P1 bugs across 20 full 5-night QA runs; positive blind-playtest feedback on controls, audit readability, and comedic pacing.

---

## Post-1.0 — Party & Streamer Modes (Deferred Safely)
- **Couch / Online Party Mode:** Competing players play as Contestants framing each other with counterfeit ink, bluffing false bingos, and brawling directly.
- **Streamer Heckler Mode:** Chat/viewers adopt an NPC, spend cooldowns to slip espresso, swap cards, or trigger phantom *"BINGO!"* calls.

---

## Top 5 Project Risks & Concrete Mitigations

| # | Risk | Why It Could Hurt | Concrete Mitigation |
| :---: | :--- | :--- | :--- |
| **1** | **Physics Explosions on 75 Spilled Balls** | Simultaneous dynamic spheres overlapping chairs or floor tiles can tank FPS or launch NPCs out of the room. | Fixed `60Hz` step (`maxSubSteps = 4`), aggressive sleep thresholds on small balls, `InstancedMesh` rendering, and strict `75`-ball active pool cap. |
| **2** | **Low-Poly Looking Cheap Instead of Crafted** | Basic unlit primitives look like placeholder student prototypes rather than *Untitled Goose Game* / *Overcooked*. | Enforced ADR-003 faceted silhouettes, cohesive per-venue palettes, soft directional + rim lighting, grounded contact shadows, and mandatory procedural spring rigs. |
| **3** | **Audits Breaking Brawl Pacing (or Vice Versa)** | Too-hard audits frustrate casual players; too-easy audits mean brawls feel disconnected from bingo. | Keep audits 1-click fast (`6s` spotlight) with crisp visual tells; tie **Standoff Multipliers** and **Sympathy Ink** directly to *choosing* when to poke the hornet's nest. |
| **4** | **HUD / Card Unreadability During Chaos** | Flying props occluding cards or low-contrast fonts ruin the *Papers, Please* snap check. | Clipboard Audit snaps cleanly over camera side while dimming/slowing background (`0.15×` or spotlight pause), with crisp tabular monospace `B-14` / `6`/`9` markings. |
| **5** | **Scope Creep Into Multiplayer Too Early** | Netcode and rollback physics multiply complexity 5× before the solo comedy loop is even proven. | Ship solo 5-night roguelike first (`M0–M4`). Keep `src/sim/` pure with `PlayerCommand` / `SimEvent` boundaries so Post-1.0 Party/Streamer modes plug in cleanly later. |
