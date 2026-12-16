# 03 — Art, Audio & Game-Feel Specification

**BINGO BRAWL** wins or loses on charm and comedic timing. Every prop, character reaction, sound cue, and camera punch must read like a handcrafted stop-motion / toybox diorama bursting into slapstick.

---

## 1. Visual North Star: Crafted Toybox Diorama

- **Reference Anchors:** *Overcooked* (chunky readable 3/4 staging), *Untitled Goose Game* (crisp warm-shaded low-poly props with expressive poses), *Gang Beasts* (floppy physical comedy).
- **Geometry Discipline:**
  - Use **faceted flat-shaded low-poly meshes** (`flatShading: true` or explicit split normals) with **intentional silhouettes**—beveled table corners, tapered chair legs, chunky rounded characters, never raw default unlit cubes or smooth blobby primitives.
  - **Vertex colors + clean matte/satin roughness palettes** over noisy photographic textures. Only UI cards, wall signs, and ink decals use crisp vector/canvas textures.
- **Lighting & Grounding:**
  - Overhead warm venue key light (fluorescent buzz tint or golden chandelier depending on venue) casting crisp soft shadows (`PCFSoftShadowMap`).
  - Subtle cool rim/fill directional light so dark silhouettes separate cleanly against linoleum or carpet floors.
  - Every moving character and thrown prop projects an immediate **grounded contact shadow blob** right beneath it so 3D jump/throw arcs always read clearly in 3/4 view.

---

## 2. Venue Color Palettes

Each venue owns a distinct, cohesive palette (`floor`, `walls/trim`, `tables`, `accent/neon`, `keyLight`):

| Venue | Floor | Walls / Trim | Tables / Felt | Neon / Accent | Key Light Tint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. St. Jude's Damp Basement** | `#7A7267` scuffed linoleum | `#C7BEAA` cinderblock & `#5D473A` paneling | `#2D5E40` faded green felt | `#FF4E88` dauber pink | `#FFF1D6` warm bulb (`3400K`) |
| **2. Sunset Pines Rec Hall** | `#D4A373` honey parquet | `#F4EBD9` cream & `#4895EF` retro stripe | `#E07A5F` coral vinyl | `#39FF14` lime neon | `#FFF9EC` bright fluorescent |
| **3. VFW Post #409** | `#4A4E69` checker tile | `#6B4C3B` dark oak & `#9A8C98` trim | `#7F1D1D` burgundy felt | `#FFB703` brass amber | `#FFE8C2` warm tavern glow |
| **4. The Lucky Lady Riverboat** | `#1D3557` velvet navy carpet | `#F1FAEE` brass-trimmed railing | `#A4161A` casino crimson | `#00F5D4` aqua marquee | `#FFE6A7` chandelier gold |
| **5. The Golden Dauber Dome** | `#1B1924` glossy obsidian | `#2E294E` velvet & `#FFD166` gold trim | `#5E17EB` royal purple felt | `#FF006E` / `#FFD166` arena strobe | `#FFFFFF` crisp arena spots |

---

## 3. Modular Character Rigging & Procedural Comedy Animation

Rather than expensive skeletal motion-capture, every character uses a **modular faceted body rig** paired with a Rapier physics capsule and procedural spring animations:

### 3.1 Modular Parts
- **Chunky Torso + Stubby Legs** (waddles on spring step cycle).
- **Detached Ball/Cylinder Hands** (extend outward to crank cages, hold cards, swing chairs, or windmill-flail).
- **Expressive Head Assembly:**
  - **2 Separate Floating Eyebrow Meshes** (tilt for suspicion, shoot upward on shock, snap off during Verdict Fuse!).
  - **Glasses / Visor / Wig / Hat Slot** (can slide crooked or fly off on high impulse).
  - **Hinged Jaw + Removable Denture Block** (unhinges during gasp; dentures pop out with a polite *ding* on heavy chair hits!).

### 3.2 Mandatory Procedural Comedy States
| State | Visual Motion |
| :--- | :--- |
| **Walk Waddle** | Sinusoidal roll (`±8°`) + vertical bounce proportional to speed. |
| **Sweating / Guilty Tell** | Micro-shiver on torso + side-to-side head dart + floating bead/sweat particles. |
| **Accusation Lean ("Squint")** | All nearby NPCs tilt `25°–30°` toward the spotlighted table in unison. |
| **Jaw Drop & Eyebrow Pop** | On fraud callout, jaw translates down `0.18u` while eyebrows spring up `0.25u` and rattle. |
| **Plank Tip Freeze** | Cheater freezes completely stiff (`0.35s`), rotates rigid like a falling plank, or snaps into **Windmill Charge**. |
| **Windmill Charge** | Both arms spin rapidly in vertical circles while leaning `20°` forward toward target. |
| **Bruised / Post-Brawl** | Crooked glasses (`18°` roll), pink low-poly ice pack strapped to head, bandage decal, angry furrowed brow facing grudge target. |

---

## 4. Persistent Hall Destruction Spec

Clean resets kill comedy. Between rounds of the **same night**, cleanup only clears obstacles from walkways:

- **Furniture State Machine:** Each table & chair transitions `Intact` → `Scuffed` (tilted leg / chipped paint) → `DuctTaped` (bright silver tape bands wrapped around broken joint) → `Wrecked` (pushed into side debris pile; seat unavailable next round unless repaired).
- **Neon Ink & Spill Decals:** Projected flat polygon splatter decals (`#FF4E88`, `#39FF14`, `#FFB703`) remain on floor tiles and walls for the rest of the night.
- **Hanging Neon Sign:** Every venue features a breakable wall sign (`BINGO`). On high Room Temp or stray chair hits, one side detaches so it swings by a single wire, buzzing and flickering sparks.
- **Floor Scuff & Debris Sweeping:** Loose bingo chips, dropped dentures, and splintered legs get pushed into corners during the `0.8s` round-transition wipe so the hall visibly tells the story of Round 1 through Round 4.

---

## 5. Diegetic UI & Typography Direction

- **Typography:** Bold, rounded slab/display headers (e.g., *Fredoka* / *Lilita One* feel) paired with crisp tabular monospace numbers (`JetBrains Mono` / `Space Mono`) so `B-14` vs `B-4` and `6` vs `9` never look blurry or ambiguous.
- **Clipboard Card Audit Overlay:** Styled like a worn manila bingo card clipped to a wooden board on screen-right/center, never covering the whole 3D character reaction—so you watch the cheater sweating beside their card while clicking the fake square!
- **Called Board:** Diegetic LED/pegboard rack mounted in upper-left HUD (mirroring the stage board) highlighting the **last 5 called numbers** brightly.
- **Tabloid Front Page Modal:** Warm newsprint `#F4ECD8` off-white paper, bold black condensed headline, high-contrast freeze-frame photo polaroid, and perforated receipt tear-off for itemized damages.

---

## 6. Audio, Adaptive Music & Foley Direction

### 6.1 Voice Barks (Zero-Fatigue Comedy)
- **Simlish Chatter Layer:** Short pitched formant/synth syllable bursts (`2–5` syllables, voice pitch varies by archetype) during grumbles, whispers, and brawls.
- **Deadpan English Callouts (Crisp & Punchy):** Pre-baked/synthesized short callouts for numbers (*"B-4!"*, *"O-69!"*) and signature outbursts (*"BINGO!"*, *"CHECK THAT!"*, *"MY KNEES!"*, *"HE STOLE MY DAUBER!"*).

### 6.2 Adaptive Layered Soundtrack
4 synchronized stems cross-faded seamlessly by `RoomTemp` and `RoundPhase`:
1. **Layer 1 — Cozy Hall Organ (`RoomTemp 0–34`):** Breezy community-center Hammond organ + brushed snare shuffle.
2. **Layer 2 — Tense Drumroll (`RoomTemp 35–69` or `ChallengeStandoff`):** Organ speeds slightly + upright bass pulse + nervous hi-hat/rim clicks.
3. **Layer 3 — Spotlight Silence (`CardAudit` & `VerdictFuse`):** Low-pass filter ducks music down to a pulsing heartbeat + faint fluorescent hum; ends with a sharp **Record Scratch** on Fraud!
4. **Layer 4 — Polka-Punk Brawl Brass (`BrawlPhase`):** Full upbeat horn section + frantic accordion/banjo + trashcan percussion!

### 6.3 Signature Foley Table
| Event | Sound Design |
| :--- | :--- |
| **Ball Cage Crank** | Rhythmic brass rattle + hollow wood *clack* as ball drops into chute |
| **Dauber Stamp** | Wet, punchy rubber *thwip-squelch* |
| **Challenge Bell Slam** | Sharp brass hotel-desk *DING!* slicing through room chatter |
| **Chair Fold Hit** | Hollow aluminum *CLANG-CRASH!* + tiny springs rattle |
| **Denture Pop** | Cartoon cork *pop!* followed by crisp porcelain *ding-ding* |
| **PA Mic Tackled** | Sudden piercing feedback screech (`2.4kHz` sweep) cut short with a muffled *thud* |
| **Referee Whistle** | Sharp twin-pea metallic trill slicing audio mix down via `120ms` ducking |

---

## 7. Game-Feel Juice Checklist

Every high-impact interaction MUST pass this checklist before shipping:
- [ ] **Hitstop (`35ms–90ms`):** Brief freeze-frame on Fraud Exposure stamp, Folding Chair direct KO, and Stage Prize smash.
- [ ] **Camera Punch:** Subtle FOV snap (`-4°`) on Challenge Spotlight; damped trauma shake (`x/y` + slight roll) proportional to physics impulse.
- [ ] **Particle Pops:** Ink droplets on dauber hits, white chalk/star bursts on chair *CLANG*, tiny sweat drops on nervous cheaters, spinning gold stars on stunned NPCs.
- [ ] **Squash & Stretch:** Characters squish `0.82` vertical / `1.18` horizontal on landing or impact, springing back over `140ms`.
- [ ] **Input Buffering & Coyote Forgiveness:** `120ms` input buffer on Dodge Dash and Challenge Bell so rapid clutch reactions always feel responsive.
