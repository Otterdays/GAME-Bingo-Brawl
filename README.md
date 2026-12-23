<div align="center">

<img src="./assets/hero-banner.jpg" alt="BINGO BRAWL — low-poly 3/4 diorama of a chaotic bingo stage with a bursting brass ball cage, flying daubers, and tumbling folding chair" width="100%" />

# BINGO BRAWL

**Call the numbers. Spot the liars. Survive the chairs.**
<br />
A crafted low-poly 3/4-diorama comedy roguelike (*Papers, Please* × *Overcooked/PlateUp!* × *Balatro* × *Gang Beasts*) where you run chaotic community Bingo nights, audit suspicious *"BINGO!"* claims under spotlight pressure, and rig the ball hopper to **Make Rent**.

<p>
  <a href="#roadmap"><img src="https://img.shields.io/badge/Status-Docs--First_Foundation-F59E0B?style=for-the-badge&labelColor=0F172A&logo=bookstack&logoColor=white" alt="Status: Docs-First Foundation" /></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&labelColor=0F172A&logo=typescript&logoColor=white" alt="TypeScript 5" /></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Three.js-Low--Poly_3D-10B981?style=for-the-badge&labelColor=0F172A&logo=threedotjs&logoColor=white" alt="Three.js Low-Poly 3D" /></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Physics-Rapier3D_60Hz-FB7185?style=for-the-badge&labelColor=0F172A&logo=rust&logoColor=white" alt="Rapier3D 60Hz" /></a>
  <a href="https://github.com/Otterdays/GAME-Bingo-Brawl/stargazers"><img src="https://img.shields.io/github/stars/Otterdays/GAME-Bingo-Brawl?style=for-the-badge&labelColor=0F172A&color=F59E0B&logo=github&logoColor=white" alt="GitHub Stars" /></a>
  <a href="https://github.com/Otterdays/GAME-Bingo-Brawl/commits/main"><img src="https://img.shields.io/github/last-commit/Otterdays/GAME-Bingo-Brawl?style=for-the-badge&labelColor=0F172A&color=22D3EE" alt="Last Commit" /></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#core-loop">Core Loop</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#roadmap">Roadmap</a> &nbsp;·&nbsp;
  <a href="#project-structure">Project Structure</a> &nbsp;·&nbsp;
  <a href="#documentation">Documentation</a>
</p>

</div>

---

> [!IMPORTANT]
> **Docs-First Foundation:** Architecture, game design, mechanics, art direction, content bible, and milestones are locked in before writing Milestone 0 prototype code.

## Highlights

| Pillar | What Makes It Tick |
| :--- | :--- |
| **Controlled Chaos Pays the Bills** | Boring clean nights barely cover rent. Letting a cheater strut toward the stage before shouting *"CHECK THE CARD!"* multiplies your payout (`1.0×` → `1.75×` → `2.75×`)—and the chance they flip a table. |
| **Tactile Paper-Under-Pressure Audits** | *Papers, Please*-fast 6-second clipboard inspections against called balls, exposing 6 distinct fraud and blunder types while Room Temperature climbs around you. |
| **Slapstick Toybox Physics** | Aluminum folding chairs fold around heads, jumbo neon daubers blind rivals, spilled brass cages turn linoleum into a 75-ball slip-and-slide, and stage prizes become melee weapons. |
| **Persistent Wreckage & Rigged Deckbuilding** | Dentures, bruised foreheads, duct-taped tables, and faction grudges carry across rounds; between nights, load rigged balls into the hopper and buy back-room upgrades. |

---

## Core Loop

Each **Night** takes place at one venue (`3–4` rounds) followed by a **Rent Check & Back-Room Shop** phase across a 5-venue circuit.

```mermaid
flowchart LR
    A["1. Call Phase<br/>(Crank cage & scan tells)"] --> B["2. BINGO! & Standoff<br/>(Stage strut multiplier)"]
    B --> C["3. Card Audit Verdict<br/>(LEGIT or click fraud square)"]
    C --> D["4. Verdict Fuse (1.5s)<br/>(Grumble, Scuffle, or Riot)"]
    D --> E["5. Brawl & Whistle<br/>(Throw props, blow whistle)"]
    E --> F["Tabloid Front Page<br/>& Persistent Wreckage"]
    F -->|Next Round| A
    F -->|End of Night| G["Pay Rent & Back-Room Shop<br/>(Rigged Balls, Perks, Upgrades)"]
    G -->|Next Venue| A
```

---

## Tech Stack

Planned architecture locked in **ADR-001** (see [`docs/05-TECHNICAL-ARCHITECTURE.md`](./docs/05-TECHNICAL-ARCHITECTURE.md)):

| Layer | Choice | Role |
| :--- | :--- | :--- |
| **Language & Build** | TypeScript 5 + Vite | Strict typing, instant HMR, zero-friction bundling |
| **3D Diorama Rendering** | Three.js | Faceted low-poly geometry, warm fluorescent + rim lighting, dynamic audit spotlight |
| **Physics Simulation** | Rapier3D (`@dimforge/rapier3d-compat`) | 60 Hz deterministic rigid-body props, ragdoll impulses, 75-ball floor scatter |
| **Audio Engine** | Web Audio API | Simlish pitch-modulated barks, adaptive 4-stem music layers, ducking & foley |
| **Diegetic HUD / UI** | Preact / React | Clipboard card audit, LED ball board, rent ledger, tabloid modal |
| **Testing & Packaging** | Vitest + Tauri | Headless simulation tests + standalone desktop/Steam export path |

<details>
<summary><strong>Planned Milestone 0+ Source Layout (ADR-002 Pure Sim Separation)</strong></summary>

```text
src/
├── audio/      # Web Audio adaptive soundtrack, Simlish voice synth, impact foley
├── content/    # Data-driven venues, factions, fraud rules, rigged balls, perks, headlines
├── physics/    # Rapier3D 60Hz world, colliders, prop impulses, whistle/knockback zones
├── render/     # Three.js diorama camera, crafted low-poly meshes, procedural comedy rigs
├── sim/        # Pure deterministic game logic (zero Three.js / DOM / Rapier imports)
└── ui/         # Diegetic clipboard audit, HUD meters, front-page tabloid, back-room shop
tests/          # Headless Vitest suites for bingo, fraud, heat, economy, and shop invariants
```

</details>

---

## Roadmap

Every milestone ends with a playable exit gate before new content layers are added:

| Milestone | Codename | Target Outcome |
| :---: | :--- | :--- |
| **M0** | **Toybox Proof** | Walkable low-poly hall, crankable cage, 1 fake-bingo slapstick chair brawl & whistle reset |
| **M1** | **Vertical Slice** | One complete Night at *St. Jude's Damp Basement* with all 6 frauds, Card Audit & Tabloid |
| **M2** | **Roguelike Depth** | Back-Room Shop, all 8 Rigged Hopper Balls, 6 Caller Perks, 6 Venue Upgrades, Rent loop |
| **M3** | **Full Circuit & Cast** | All 5 escalating venues, 5 weaponized stage prizes, 6 factions, rivalry matrix & wreckage |
| **M4** | **Juice & Release Prep** | Adaptive audio, Simlish barks, gamepad parity, accessibility, Tauri desktop build |
| **Post-1.0** | **Party & Heckler** | Couch/Online Contestant Party Mode + Streamer/Twitch Chat Heckler integration |

---

## Project Structure

Current repository layout on disk:

```text
GAME-Bingo-Brawl/
├── assets/
│   └── hero-banner.jpg                  # 16:9 low-poly diorama hero key art
├── docs/
│   ├── 01-GAME-DESIGN-DOCUMENT.md       # Vision, hit-game DNA, 5-phase loop, controls, economy
│   ├── 02-MECHANICS-AND-SYSTEMS.md      # 75-ball engine, 6 frauds, Standoff, brawls, hopper
│   ├── 03-ART-AUDIO-AND-GAME-FEEL.md    # Low-poly silhouettes, palettes, rigs, damage, audio
│   ├── 04-CONTENT-BIBLE.md              # 5 venues, stage prizes, 6 factions, tabloid style
│   ├── 05-TECHNICAL-ARCHITECTURE.md     # ADRs, module boundaries, TS contracts, budgets
│   └── 06-ROADMAP-AND-MILESTONES.md     # M0-M4 + Post-1.0 checklist, exit gates, risks
├── AGENTS.md                            # Reading order, boundaries & M0 kickoff rules
└── README.md                            # This document
```

---

## Documentation

| Document | Focus |
| :--- | :--- |
| [`AGENTS.md`](./AGENTS.md) | Reading order, architecture boundaries, juice standards, M0 kickoff |
| [`docs/01-GAME-DESIGN-DOCUMENT.md`](./docs/01-GAME-DESIGN-DOCUMENT.md) | Vision, hit-game DNA, pillars, 5-phase loop, camera, controls, dual economy |
| [`docs/02-MECHANICS-AND-SYSTEMS.md`](./docs/02-MECHANICS-AND-SYSTEMS.md) | 75-ball engine, 6 frauds, Standoff curve, Room Temp, brawls, rigged hopper, tabloid |
| [`docs/03-ART-AUDIO-AND-GAME-FEEL.md`](./docs/03-ART-AUDIO-AND-GAME-FEEL.md) | Low-poly silhouette & lighting, palettes, procedural rigs, persistent damage, audio |
| [`docs/04-CONTENT-BIBLE.md`](./docs/04-CONTENT-BIBLE.md) | 5 venues & stage prizes, 6 NPC factions, rivalry matrix, tabloid copy style |
| [`docs/05-TECHNICAL-ARCHITECTURE.md`](./docs/05-TECHNICAL-ARCHITECTURE.md) | ADRs (stack, determinism, asset pipeline), TypeScript contracts, budgets |
| [`docs/06-ROADMAP-AND-MILESTONES.md`](./docs/06-ROADMAP-AND-MILESTONES.md) | M0–M4 + Post-1.0 checklist, playtest exit gates, top 5 risks & mitigations |

---

<div align="center">

<sub>Start with <a href="./AGENTS.md">AGENTS.md</a> before scaffolding Milestone 0.</sub>
<br /><br />
<a href="#bingo-brawl">Back to top ↑</a>

</div>
