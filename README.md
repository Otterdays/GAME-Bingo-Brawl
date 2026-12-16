# BINGO BRAWL

> **Call the numbers. Spot the liars. Survive the chairs.**

**BINGO BRAWL** is a crafted low-poly 3/4-diorama comedy roguelike (*Papers, Please* × *Overcooked/PlateUp!* × *Balatro* × *Gang Beasts*) where you run chaotic community Bingo nights. Crank the brass ball cage, audit suspicious *"BINGO!"* claims under spotlight pressure, steer slapstick physics riots when cheaters snap, and rig the ball hopper between nights to **Make Rent**.

> **Project Status:** Docs-First Foundation — architecture, game design, art direction, content bible, and milestones are locked in before writing Milestone 0 prototype code.

---

## Core Design Pillars

1. **Controlled Chaos Pays the Bills** — Boring clean nights barely cover rent. Letting a cheater strut toward the stage before shouting *"CHECK THE CARD!"* multiplies your payout—and the chance they flip a table.
2. **Tactile Paper-Under-Pressure Audits** — *Papers, Please*-fast card inspections against called balls, exposing 6 distinct fraud & blunder types while the room grumbles around you.
3. **Slapstick Toybox Physics** — Folding chairs fold around heads, jumbo neon daubers blind rivals, spilled brass cages turn linoleum into a 75-ball slip-and-slide, and stage prizes become melee weapons.
4. **Persistent Wreckage & Rigged Deckbuilding** — Dentures, crooked glasses, duct-taped tables, and faction grudges carry across rounds; between nights, load rigged balls into the hopper and buy back-room upgrades.

---

## The 5-Phase Core Loop

```mermaid
flowchart LR
    A["1. Call Phase<br/>(Crank cage & scan tells)"] --> B["2. BINGO! & Standoff<br/>(Wait for stage strut multiplier?)"]
    B --> C["3. Card Audit Verdict<br/>(LEGIT or click bogus square + FRAUD!)"]
    C --> D["4. Verdict Fuse (1.5s)<br/>(Grumble, Scuffle, or Full Riot)"]
    D --> E["5. Brawl & Whistle<br/>(Throw/block props, blow whistle)"]
    E --> F["Tabloid Front Page<br/>& Persistent Wreckage"]
    F -->|Next Round| A
    F -->|End of Night| G["Pay Rent & Back-Room Shop<br/>(Rigged Balls, Perks, Upgrades)"]
    G -->|Next Venue| A
```

---

## Tech Stack (ADR-001) & Planned Layout

| Layer | Choice | Role |
| :--- | :--- | :--- |
| **Language & Build** | TypeScript 5 + Vite | Strict typing, instant HMR, zero-friction bundling |
| **3D Diorama Rendering** | Three.js | Faceted low-poly geometry, warm fluorescent + rim lighting, dynamic audit spotlight |
| **Physics Simulation** | Rapier3D (`@dimforge/rapier3d-compat`) | 60Hz deterministic rigid-body props, ragdoll impulses, 75-ball floor scatter |
| **Audio Engine** | Web Audio API | Simlish pitch-modulated barks, adaptive music layers, ducking & foley |
| **Diegetic HUD / UI** | Preact / React | Clipboard card audit, LED ball board, rent ledger, tabloid modal |
| **Testing & Packaging** | Vitest + Tauri | Headless simulation tests + standalone desktop/Steam export path |

```text
src/
├── sim/        # Pure deterministic game logic (zero Three.js / DOM / Rapier UI dependencies)
├── physics/    # Rapier3D 60Hz world, colliders, prop impulses, whistle/knockback zones
├── render/     # Three.js diorama camera, crafted low-poly meshes, procedural comedy rigs
├── audio/      # Web Audio adaptive soundtrack, Simlish voice synth, impact foley
├── ui/         # Diegetic clipboard audit, HUD meters, front-page tabloid, back-room shop
└── content/    # Data-driven venues, factions, fraud rules, rigged balls, perks, headlines
tests/          # Headless Vitest suites for bingo, fraud, heat, economy, and shop invariants
```

---

## Documentation Index

| Document | Focus | Link |
| :--- | :--- | :--- |
| **Agent & Contributor Guide** | Reading order, architecture boundaries, juice standards, M0 kickoff | [AGENTS.md](AGENTS.md) |
| **01 — Game Design Document** | Vision, hit-game DNA, pillars, 5-phase loop, camera, controls, dual economy | [docs/01-GAME-DESIGN-DOCUMENT.md](docs/01-GAME-DESIGN-DOCUMENT.md) |
| **02 — Mechanics & Systems** | 75-ball engine, 6 frauds, Standoff curve, Room Temp, brawls, rigged hopper, tabloid | [docs/02-MECHANICS-AND-SYSTEMS.md](docs/02-MECHANICS-AND-SYSTEMS.md) |
| **03 — Art, Audio & Game Feel** | Low-poly silhouette & lighting, palettes, procedural rigs, persistent damage, audio | [docs/03-ART-AUDIO-AND-GAME-FEEL.md](docs/03-ART-AUDIO-AND-GAME-FEEL.md) |
| **04 — Content Bible** | 5 venues & stage prizes, 6 NPC factions, rivalry matrix, tabloid copy style | [docs/04-CONTENT-BIBLE.md](docs/04-CONTENT-BIBLE.md) |
| **05 — Technical Architecture** | ADRs (stack, determinism, asset pipeline), TypeScript contracts, budgets | [docs/05-TECHNICAL-ARCHITECTURE.md](docs/05-TECHNICAL-ARCHITECTURE.md) |
| **06 — Roadmap & Milestones** | M0–M4 + Post-1.0 checklist, playtest exit gates, top 5 risks & mitigations | [docs/06-ROADMAP-AND-MILESTONES.md](docs/06-ROADMAP-AND-MILESTONES.md) |

---

## Milestone Roadmap Overview

| Milestone | Codename | Target Outcome |
| :--- | :--- | :--- |
| **M0** | **Toybox Proof** | Walkable low-poly hall, crankable cage, 1 fake-bingo slapstick chair brawl & whistle reset |
| **M1** | **Vertical Slice** | One complete Night at *St. Jude's Damp Basement* with all 6 frauds, Card Audit, & Tabloid |
| **M2** | **Roguelike Depth** | Back-Room Shop, all 8 Rigged Hopper Balls, 6 Caller Perks, 6 Venue Upgrades, Rent loop |
| **M3** | **Full Circuit & Cast** | All 5 escalating venues, 5 weaponized stage prizes, 6 factions, rivalry matrix & wreckage |
| **M4** | **Juice & Release Prep** | Adaptive audio, Simlish barks, gamepad polish, accessibility, Tauri desktop build |
| **Post-1.0** | **Party & Heckler** | Couch/Online Contestant Party Mode + Streamer/Twitch Chat Heckler integration |
