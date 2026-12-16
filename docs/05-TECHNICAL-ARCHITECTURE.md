# 05 — Technical Architecture Specification

This document records the core technical decisions, module boundaries, data contracts, and runtime budgets for **BINGO BRAWL**.

---

## 1. Architecture Decision Records (ADRs)

### ADR-001: Engine & Runtime Stack
- **Decision:** **TypeScript 5 + Vite + Three.js + Rapier3D (`@dimforge/rapier3d-compat`, 60Hz fixed timestep) + Web Audio API + Preact/React diegetic HUD + Vitest**, with **Tauri** as the standalone desktop / Steam packaging layer.
- **Rationale:**
  - Instant sub-second Vite HMR enables rapid tuning of game feel, procedural low-poly rigs, and physics impulses.
  - `@dimforge/rapier3d-compat` delivers fast, rock-solid rigid-body dynamics for flying chairs, 75 loose balls, and capsule tackles directly in JS/WASM without native C++ friction.
  - Web + Tauri gives zero-friction browser playtesting *and* native Linux/Windows/macOS desktop builds (Rust/Cargo is already present in this environment).
- **Alternatives Considered:**
  - *Godot 4:* Strong 3D editor, but not installed in target environment and slows automated headless simulation unit testing compared to Vitest + pure TS.
  - *Unity / Bevy:* Heavier build loops and asset overhead for a stylized procedural-first toybox diorama.

### ADR-002: Strict Sim / View Separation & Determinism
- **Decision:** All core game logic lives in **`src/sim/`** as pure TypeScript driven by a fixed `1/60s` step and an explicit seeded PRNG (`mulberry32` / `xoshiro128**`). `src/sim/` emits immutable state snapshots and typed `SimEvent` records; `src/physics/`, `src/render/`, `src/audio/`, and `src/ui/` observe those events without mutating core rules directly.
- **Rationale:**
  - Guarantees reproducible runs, instant deterministic seed sharing, fast headless Vitest runs (thousands of rounds simulated in milliseconds), and clean future hooks for **Post-1.0 Party/Multiplayer & Streamer Heckler** commands via `PlayerCommand`.
- **Constraint:** `src/sim/` MUST NEVER import `three`, `@dimforge/rapier3d-compat`, DOM globals, or Web Audio.

### ADR-003: Hybrid Procedural → `.glb` Asset Pipeline
- **Decision:** Milestone 0 and Milestone 1 ship crafted procedural Three.js low-poly geometry factories (using shared faceted materials and venue palettes) behind a typed `AssetRegistry`. Later Blender `.glb` hero meshes drop into the same registry keys without changing simulation, physics colliders, or animation logic.
- **Rationale:** Avoids blocking gameplay iteration on external modeling pipelines while still ensuring cohesive toybox diorama aesthetics from day one.

---

## 2. Target Repository Layout

```text
├── docs/                           # Design, mechanics, art, content, architecture, roadmap
├── public/                         # Static fonts, icons, optional .glb / audio assets
├── src/
│   ├── main.ts                     # Bootstrapper: wires fixed-step loop, input, audio, UI
│   ├── sim/                        # PURE TS SIMULATION (zero Three/Rapier/DOM imports)
│   │   ├── rng.ts                  # Seeded PRNG (mulberry32)
│   │   ├── bingoEngine.ts          # 75-ball hopper, card generation, line checks
│   │   ├── fraudEngine.ts          # Tell generation, 6 fraud types, audit validation
│   │   ├── tensionEngine.ts        # RoomTemp, Standoff multipliers, Verdict Fuse & grudges
│   │   ├── economyEngine.ts        # Rent, Insurance deductions, Back-Room Shop drafting
│   │   ├── simLoop.ts              # Reducer/tick stepping PlayerCommand -> SimEvent[]
│   │   └── types.ts                # Canonical TypeScript domain models
│   ├── physics/                    # Rapier3D adapter (60Hz accumulator)
│   │   ├── physicsWorld.ts         # Collider sync, rigid body pooling (75-ball cap/sleep)
│   │   └── propForces.ts           # Chair boomerang, dauber splash, whistle knockback wave
│   ├── render/                     # Three.js 3/4 diorama renderer
│   │   ├── sceneManager.ts         # Camera rig, spotlight audit zoom, trauma shake, resize
│   │   ├── paletteManager.ts       # Venue palette & lighting swaps
│   │   ├── characterRig.ts         # Modular low-poly spring animations (eyebrows, jaw, plank)
│   │   ├── propFactory.ts          # Crafted faceted meshes & Intact/DuctTaped/Wrecked states
│   │   └── tabloidCapture.ts       # Peak-frame offscreen render snapshot for front page
│   ├── audio/                      # Web Audio synthesizer & adaptive mixer
│   │   ├── musicMixer.ts           # 4 adaptive stems (Organ -> Drumroll -> Duck -> Polka-Punk)
│   │   ├── voiceSynth.ts           # Simlish chatter + crisp deadpan English barks
│   │   └── foleyBank.ts            # Cage clack, dauber thwip, chair CLANG, whistle trill
│   ├── ui/                         # Preact / React diegetic HUD & overlays
│   │   ├── HudOverlay.tsx          # Called board, RoomTemp mercury, Cash & Insurance meters
│   │   ├── AuditClipboard.tsx      # 5x5 card inspector, click square / LEGIT / FRAUD!
│   │   ├── TabloidModal.tsx        # Newsprint front page + itemized damage receipt
│   │   └── BackRoomShop.tsx        # 3-slot shop draft (Rigged Balls, Perks, Upgrades)
│   └── content/                    # Data-driven declarative game content
│       ├── venues.ts               # 5 venues, rent targets, stage prizes
│       ├── factions.ts             # 6 NPC factions & 6x6 Rivalry Matrix
│       ├── hopperBalls.ts          # 8 rigged special balls
│       ├── shopItems.ts            # 6 caller perks & 6 venue upgrades
│       └── tabloidCopy.ts          # Headlines & absurd itemized damage templates
└── tests/                          # Headless Vitest suites
    ├── bingoEngine.test.ts
    ├── fraudEngine.test.ts
    ├── tensionAndBrawl.test.ts
    └── economyAndShop.test.ts
```

---

## 3. Core TypeScript Domain Contracts

```ts
export type RoundPhase =
  | 'CALL_PHASE'
  | 'CHALLENGE_STANDOFF'
  | 'CARD_AUDIT'
  | 'VERDICT_FUSE'
  | 'BRAWL_PHASE'
  | 'TABLOID_CLEANUP'
  | 'NIGHT_SHOP';

export type FraudType =
  | 'INNOCENT_MISHEAR'
  | 'UPSIDE_DOWN_6_9'
  | 'BORROWED_BOTTLECAP'
  | 'COUNTERFEIT_INK_SMUDGE'
  | 'FREE_SPACE_MISREAD'
  | 'CARD_SWAP';

export type FactionId =
  | 'DAUBER_PURISTS'
  | 'THERMOS_SYNDICATE'
  | 'CLUELESS_NEWBIES'
  | 'CARD_SHARKS'
  | 'CHARM_HOARDERS'
  | 'COMPETITIVE_DADS';

export interface BingoCell {
  row: number;
  col: number;
  value: number | 'FREE';
  daubed: boolean;
  tamper?: {
    fraudType: FraudType;
    displayValue?: number;
    hasBottlecap?: boolean;
    inkSmudged?: boolean;
  };
}

export interface BingoCard {
  cardId: string;
  seatColor: string;
  flippedUpsideDown: boolean;
  cells: BingoCell[][]; // 5x5
}

export interface FraudRecord {
  npcId: string;
  isLegit: boolean;
  fraudType?: FraudType;
  suspectSquare?: { row: number; col: number } | 'SERIAL_HEADER';
  baseRageDelta: number;
}

export interface NpcState {
  id: string;
  name: string;
  faction: FactionId;
  seatIndex: number;
  patience: number;
  isKnockedOut: boolean;
  isBruised: boolean;
  hasDentures: boolean;
  grudgeTargets: Record<string, number>;
  card: BingoCard;
}

export interface HopperBallDef {
  id: string;
  name: string;
  cost: number;
  description: string;
  effectKind:
    | 'SWAP_CARDS'
    | 'GASLIGHT_SHIFT'
    | 'RIOT_MULTIPLIER'
    | 'ESPRESSO_SPEED'
    | 'GOLDEN_TIPS'
    | 'DENTURE_MAGNET'
    | 'DECOY_6_9'
    | 'CHAMOMILE_COOL';
}

export interface VenueDef {
  night: number;
  id: string;
  name: string;
  rounds: number;
  rentTarget: number;
  insuranceBudget: number;
  tableCount: number;
  npcCount: number;
  stagePrizeName: string;
  stagePrizeRepairCost: number;
  palette: Record<string, string>;
}

export interface PropEntity {
  id: string;
  kind: 'CHAIR' | 'DAUBER' | 'THERMOS' | 'BALL_CAGE' | 'STAGE_PRIZE' | 'COCOA' | 'AIRHORN';
  damageState: 'INTACT' | 'SCUFFED' | 'DUCT_TAPED' | 'WRECKED';
  repairCost: number;
}

export interface TabloidSnapshot {
  headline: string;
  subhead: string;
  peakImpulse: number;
  itemizedDamages: Array<{ label: string; cost: number }>;
  viralityBonus: number;
  netRoundCash: number;
  imageDataUrl?: string;
}

export interface RoundState {
  roundNumber: number;
  phase: RoundPhase;
  calledNumbers: number[];
  crankCombo: number;
  roomTemp: number; // 0..100
  activeClaimantId?: string;
  standoffElapsedSec: number;
  activeFraud?: FraudRecord;
  brawlTimeRemainingSec: number;
  whistleChargeSec: number;
}

export interface RunState {
  seed: number;
  night: number; // 1..5
  cash: number;
  insuranceRemaining: number;
  hopperDeck: string[]; // HopperBallDef IDs
  perks: string[];
  upgrades: string[];
  npcs: NpcState[];
  props: PropEntity[];
  round: RoundState;
  lastTabloid?: TabloidSnapshot;
}

export type SimEvent =
  | { type: 'BALL_DRAWN'; number: number; specialBallId?: string }
  | { type: 'BINGO_CLAIMED'; npcId: string }
  | { type: 'AUDIT_RESOLVED'; npcId: string; playerWasRight: boolean; standoffMult: number }
  | { type: 'BRAWL_STARTED'; scope: 'SCUFFLE' | 'FULL_RIOT'; triggerScore: number }
  | { type: 'PROP_IMPACT'; propId: string; impulse: number; hitNpcId?: string }
  | { type: 'WHISTLE_BLOWN'; earlyStop: boolean }
  | { type: 'TABLOID_PRINTED'; snapshot: TabloidSnapshot }
  | { type: 'NIGHT_ENDED'; rentPaid: boolean; cashRemaining: number };
```

---

## 4. Performance, Physics & Test Quality Budgets

| Metric | Target Budget | Enforcement Mechanism |
| :--- | :--- | :--- |
| **Frame Rate** | Locked `60 FPS` on integrated laptop GPUs (1080p) | Instanced loose bingo balls & chips, capped shadow map (`1024×1024` or `2048×2048`), zero per-frame allocations in hot loop |
| **Draw Calls** | `< 150` draw calls per venue | Merged static venue geometry, `InstancedMesh` for chairs, dauber splatters, and spilled balls |
| **Triangle Counts** | `< 1,500` tris/NPC; `< 25,000` tris/venue | Faceted procedural/low-poly asset check before merge |
| **Physics Stability** | Fixed `60Hz` step (`maxSubSteps = 4`), `0` tunneling explosions | Continuous Collision Detection (CCD) on thrown chairs & prizes; automatic sleep & `75`-ball pool cap |
| **Headless Test Suite** | `< 2s` full Vitest suite execution | Deterministic tests covering card validity, all 6 fraud detections, standoff math, fuse thresholds, rent/shop invariants |
