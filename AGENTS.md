# AGENTS.md — Engineering & Design Guide for BINGO BRAWL

Welcome to **BINGO BRAWL**. Before creating code, modifying systems, or designing assets, follow this guide so every contribution preserves the game's comedy, tight feedback loop, and clean architecture.

---

## 1. Mandatory Reading Order

Read the documentation suite in order before making structural changes:

1. `docs/01-GAME-DESIGN-DOCUMENT.md` — Vision, pillars, player role, core loop, economy.
2. `docs/02-MECHANICS-AND-SYSTEMS.md` — Exact rules, numbers, frauds, brawls, shop, tabloid.
3. `docs/03-ART-AUDIO-AND-GAME-FEEL.md` — Visual north star, procedural rigs, palettes, audio, juice.
4. `docs/04-CONTENT-BIBLE.md` — Venues, stage prizes, factions, rivalries, writing style.
5. `docs/05-TECHNICAL-ARCHITECTURE.md` — ADRs, folder layout, TypeScript contracts, budgets.
6. `docs/06-ROADMAP-AND-MILESTONES.md` — Milestone deliverables, playtest exit gates, risk mitigations.

---

## 2. Non-Negotiable Architectural Boundaries

- **Pure Simulation (`src/sim/`):**
  - MUST NOT import `three`, `@dimforge/rapier3d-compat`, DOM APIs (`window`, `document`), or Web Audio.
  - All randomness MUST flow through the injected seeded PRNG (`SeededRng`), never `Math.random()`.
  - Advances deterministically on a fixed `1 / 60` second step and emits typed `SimEvent` records.
- **Physics Adapter (`src/physics/`):**
  - Runs Rapier3D on a fixed `60Hz` accumulator (`dt <= 1/60` clamped, sub-steps capped to avoid spiral of death).
  - Binds rigid bodies cleanly to simulation entity IDs; never mutates `src/sim/` game rules directly without going through command/event handlers.
- **Data-Driven Content (`src/content/`):**
  - Venues, NPC factions, fraud rules, rigged hopper balls, perks, upgrades, and tabloid headline templates live in typed declarative data modules—never hard-coded inside renderers or loops.
- **No Spaghetti Monoliths:**
  - Keep modules single-purpose and crisp. UI overlays (`src/ui/`) subscribe to read-only state snapshots and dispatch typed player commands (`PlayerCommand`).
- **Maintain Consistency:**
  - If you tune a gameplay number, add a ball, or adjust a venue, keep `docs/02` and `docs/04` synchronized with `src/content/`.

---

## 3. Visual & Game-Feel Standards

- **Crafted Faceted Low-Poly — Never Raw Unlit Cubes:**
  - Every prop and character uses deliberate faceted silhouettes, beveled/tapered low-poly proportions, cohesive venue color palettes, warm overhead + cool rim lighting, and grounded contact shadows.
- **Procedural Comedy Animation Is Mandatory:**
  - Characters require spring-driven waddle, squint-lean, jaw-drop, detached popping eyebrows, plank-tip freeze, windmill-arm charge, and persistent post-brawl wear (crooked glasses, ice packs, flying dentures).
- **No Silent or Floaty Impacts:**
  - Every daub, bell slam, fraud expose, chair collision, and whistle blast pairs **hitstop (`30–90ms`) + squash/stretch or camera punch + particle burst + distinct foley SFX + audio ducking**.
- **Legibility First During Chaos:**
  - Card audit overlays and the called-number board MUST stay high-contrast and readable even when chairs and bingo balls are flying across the background.

---

## 4. Scope Guardrails (Protect Shipping v1)

- **Ship the Solo 5-Night Caller Roguelike First:**
  - You play **The Caller / Floor Manager** on an angled 3/4 diorama floor.
- **Do NOT build early:**
  - Online networking, lobbies, rollback netcode, Twitch API integrations, custom ECS frameworks, or generic physics editors.
  - Design `PlayerCommand` and `SimEvent` cleanly so **Post-1.0 Party Mode** and **Streamer Heckler Mode** slot in later without refactoring `src/sim/`.
- **Checkpoints Before Complexity:**
  - Prove the core comedy physics and card-audit snap in **M0** and **M1** before scaling to 5 venues in **M3**.

---

## 5. Milestone 0 Kickoff Instructions

When starting implementation for **Milestone 0 (Toybox Proof)** (do not start until docs are approved):

1. Scaffold Vite + TypeScript 5 + Vitest + Three.js + `@dimforge/rapier3d-compat` + Preact (or React) matching `docs/05-TECHNICAL-ARCHITECTURE.md`.
2. Build `src/sim/` with seeded RNG, 75-ball hopper draw, 1 NPC table, 1 fraud case, Room Temperature trigger, and Whistle reset.
3. Build `src/physics/` + `src/render/` for *St. Jude's Damp Basement* test floor: walkable Caller capsule, brass ball cage crank, 1 breakable folding chair, 1 dauber projectile, and 75-ball spill cap/sleep rules.
4. Pass the **M0 Playtest Exit Gate** in `docs/06-ROADMAP-AND-MILESTONES.md` (exposing a fake bingo and watching/surviving a folding-chair brawl feels hilarious in under 30 seconds) before moving to M1.
