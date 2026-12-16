# 04 — Content Bible: Venues, Factions & Tabloid Voice

This bible is the canonical catalog for **BINGO BRAWL** world-building, venues, weaponized stage prizes, NPC factions, rivalry dynamics, and comedy writing. All entries map directly into `src/content/`.

---

## 1. The 5 Escalating Venues & Weaponized Stage Prizes

Each venue occupies one **Night** (`3–4` rounds). Every Stage Prize sits physically on a spotlighted pedestal beside the podium until a brawl triggers—when the closest rampaging NPC (or desperate Caller!) grabs it as a melee weapon.

| Night | Venue | Rounds | Rent Target | Insurance Budget | Tables / Seats | Unique Layout & Hazard | Ambient Breakables | Weaponized Stage Prize & Brawl Effect |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| **1** | **St. Jude's Damp Basement** | 3 | `$250` | `$500` | 4 Tables (12 NPCs) | Narrow center aisle + slippery leaky corner pipe puddle | Crockpot table, cardboard raffle box, flickering tube lamp | **Lukewarm Rotisserie Chicken** — Greasy swing that splatters slip-grease droplets on hit (`$60` replacement) |
| **2** | **Sunset Pines Rec Hall** | 3 | `$450` | `$650` | 5 Tables (15 NPCs) | Donut snack bar along left wall + squeaky linoleum dance tile | Coffee urns, plastic flamingo lawn trophies, bingo pegboard | **Chrome Waffle Iron** — Heavy hinged *CLAMP!* slam with hot steam puff (`2.8s` stun; `$80` repair) |
| **3** | **VFW Post #409** | 4 | `$700` | `$800` | 6 Tables (18 NPCs) | Twin pillars blocking sightlines + recessed dartboard alley | Trophy shelf, bowling pins, hanging neon beer sign | **Mounted Plastic Bass Plaque** — Big Mouth Billy slap swing; sings a distorted note on impact (`$95` repair) |
| **4** | **The Lucky Lady Riverboat** | 4 | `$1,050` | `$950` | 6 Tables (20 NPCs) | Periodic gentle boat rock tilts spilled balls & rolling carts every `18s` | Velvet stanchions, brass porthole mirrors, shrimp tower | **Brass Ship's Bell** — Massive cone shockwave *BONG!* that stuns & pops nearby dentures (`$115` repair) |
| **5** | **The Golden Dauber Dome** | 4 | `$1,500` | `$1,200` | 8 Tables (24 NPCs) | Elevated VIP balcony tables + spotlight turntable stage | Pyrotechnic sparklers, giant raffle drum, golden velvet ropes | **Solid-Gold Mobility Scooter** — Driveable / ramming heavy vehicle knocking down entire rows (`$140` repair) |

---

## 2. The 6 NPC Archetypes & Factions

Every NPC spawned in a hall belongs to one of six readable low-poly factions, giving players instant visual cues for who cheats how, who loses patience fastest, and who swings first.

| Faction | Silhouette & Props | Base Patience | Move Speed | Preferred Fraud / Error | Favorite Brawl Weapon | Rival Faction | Sample Voice Barks |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **Dauber Purists** | Oversized cat-eye glasses, knitted shawl, lucky troll doll on desk | Medium (`55`) | Medium | Counterfeit Neon Ink Smudge | **Jumbo Neon Dauber** (blinds faces!) | **Card Sharks** | *"Respect the ink!"* / *"That's my lucky troll!"* / *"Check the tape!"* |
| **Thermos Syndicate** | Flat cap, heavy cardigan, giant stainless thermos bolted to hand | Low (`40`) | Slow / Heavy | Innocent Mishear (`B-14` vs `B-4`) | **Steel Soup Thermos** (hot slip puddle!) | **Competitive Dads** | *"What'd he say?!"* / *"My soup's gettin' cold!"* / *"Who touched my seat?!"* |
| **Clueless Newbies** | Backpack, backwards cap, frantic eyes darting at card | High (`75`) | Fast | Free-Space Misunderstanding | **Folding Chair** (panicked windmill flail) | *None* (gets blamed by everyone) | *"Wait—does diagonal count?!"* / *"Oops!"* / *"Why is Grandma mad?!"* |
| **Card Sharks** | Tinted shades, slick vest, extra cards tucked in sleeve | Low (`45`) | Fast | Sleight-of-Hand Card Swap & Bottlecap | **Swiped Stage Prize** or **Airborne Cards** | **Dauber Purists** | *"Totally clean, pal."* / *"Don't touch the felt!"* / *"Lawyer up!"* |
| **Charm Hoarders** | Tall fuzzy bucket hat, desk covered in lucky coins, rabbits' feet, porcelain frogs | Medium (`50`) | Medium | Borrowed Bottlecap Cover | **Heavy Lucky Figurine / Crockpot Lid** | **Charm Hoarders** (jealousy!) & **Card Sharks** | *"My frog says N-38!"* / *"Back off my bottlecaps!"* / *"Bad juju!"* |
| **Competitive Dads** | Cargo shorts, polo tucked in, stopwatch, folding clipboard | Very Low (`35`) | Fast | Upside-Down `6`/`9` Flip (in a hurry!) | **Aluminum Folding Chair** (precision throw!) | **Thermos Syndicate** | *"Actually, that's a misread!"* / *"Read the bylaws!"* / *"Let's settle this outside!"* |

---

## 3. Faction Rivalry Matrix (Instant Domino Escalation)

When a member of **[Row]** is exposed as a Fraud (or struck by a prop), **[Column]** gains the listed **Bonus Rage** immediately during the 1.5s Verdict Fuse:

| Exposed Faction \ Reactor | Dauber Purists | Thermos Syndicate | Clueless Newbies | Card Sharks | Charm Hoarders | Competitive Dads |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Dauber Purists** | `+10` (Defend clique) | `+5` | `-5` (Confused) | `+25` (Laugh & mock!) | `+10` | `+15` |
| **Thermos Syndicate** | `+5` | `+20` (Pack rage) | `0` | `+5` | `+10` | `+30` (Arch-rivals!) |
| **Clueless Newbies** | `+18` ("Read the rules!") | `+12` | `-10` (Apologize) | `+5` (Scapegoat) | `+8` | `+25` (Bylaw lecture!) |
| **Card Sharks** | `+35` (Instant brawl!) | `+15` | `+5` | `+15` (Cover tracks) | `+25` | `+20` |
| **Charm Hoarders** | `+15` | `+5` | `0` | `+20` | `+22` (Turf superstition) | `+10` |
| **Competitive Dads** | `+10` | `+30` (Payback!) | `+5` | `+15` | `+10` | `+18` (Rule dispute!) |

**Design Payoff:** Knowing the rivalry matrix lets sharp Callers drop a **Swap Ball** between a **Dauber Purist** and a **Card Shark** to trigger a localized feud on demand—or keep **Competitive Dads** away from the **Thermos Syndicate** when Insurance Budget is tight!

---

## 4. Writing & Comedy Style Guide

### Tone Rules
1. **Affectionate Small-Town Absurdity:** Everyone takes Tuesday-night Bingo as seriously as the World Series. Stakes feel life-or-death over a `$14` ham.
2. **Short & Punchy:** Barks must read in `<0.8s` (`2–6` words max). Newspaper headlines punch like local tabloid banners (`4–8` words).
3. **Specific Over Generic:** Never write *"Broken Item"*; write *"Load-Bearing Toupee"*, *"Left-Handed Bingo Dauber"*, or *"1× Slightly Dented Crockpot Lid"*.
4. **Never Punch Down:** Jokes target competitive pride, stubbornness, bad hearing jokes everyone loves, and ridiculous objects—never real-world slurs, cruelty, or dark injury.

### 10 Sample Tabloid Headlines
1. **"9 SENIORS CLASH OVER LUKEWARM CHICKEN"**
2. **"UP-SIDE-DOWN 6 IGNITES BASEMENT CHAIR STORM"**
3. **"LOCAL GRANDPA DENIES BOTTLECAP FRAUD, BLAMES WIND"**
4. **"MYSTERIOUS INK BANDIT FRAMES TABLE 4"**
5. **"WAFFLE IRON WIELDED IN RETIREMENT HALL STANDOFF"**
6. **"75 BALLS LOOSE; NO SURVIVORS OF DIGNITY"**
7. **"CARD SHARK EXPOSED; DENTURES RECOVERED FROM PUNCH BOWL"**
8. **"VFW HALL DECLARES MARTIAL LAW OVER FREE SPACE"**
9. **"SOLID-GOLD SCOOTER BREACHES RIVERBOAT SNACK BAR"**
10. **"CALLER SURVIVES RIOT WITH BOWTIE INTACT"**

### 10 Sample Itemized Insurance Damage Lines
1. `3× Aluminum Folding Chairs (Pretzel-Shaped)` — `-$105`
2. `2× Porcelain Dentures (Recovered in Punch Bowl)` — `-$30`
3. `1× Neon "BINGO" Sign (Dangling by 1 Wire)` — `-$55`
4. `1× Load-Bearing Toupee (Unrecoverable)` — `-$15`
5. `42× Loose Bingo Balls (Rolled Under Fridge)` — `-$45`
6. `1× Lukewarm Rotisserie Chicken (Used as Bludgeon)` — `-$60`
7. `1× Stainless Soup Thermos (Split Pea Everywhere)` — `-$25`
8. `5× Lucky Plastic Frogs (Emotionally Traumatized)` — `-$20`
9. `1× Stage Microphone (Feedback-Induced Meltdown)` — `-$50`
10. `2× Scuffed Felt Tables (Requires 1 Roll Silver Tape)` — `-$40`
