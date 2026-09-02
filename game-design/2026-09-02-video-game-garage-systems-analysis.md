# Video Game Garage Systems — Technical & Philosophical Analysis

**Date:** 2026-09-02
**Tags:** `#garage` `#game-design` `#aesthetics` `#gta6` `#hummbl-llc`

---

## Overview

An analysis of the best car garage/customization implementations in video games, assessed from two perspectives:

1. **Technical (game dev perspective):** System architecture, data models, UI/UX patterns, modularity, extensibility
2. **Philosophical (player archetypes):** What psychological needs the garage satisfies, how different player types use it, what identity expression it enables

The goal: extract design principles for the HUMMBL Garage — our agent configuration system that uses the car garage metaphor — and plan integration with GTA 6 (launching November 19, 2026) for HUMMBL, LLC's corporate account.

---

## Games Analyzed

| Game | Garage Depth | Customization Type | Release |
|------|-------------|-------------------|---------|
| **GTA Online: Los Santos Tuners** | Very High | Social + Performance + Visual | 2021 |
| **GTA 6** (upcoming) | Very High (confirmed) | Performance + Visual + Cultural | Nov 19, 2026 |
| **Need for Speed** (2015 / Heat / Unbound) | Very High | Performance + Visual + Driving Style | 2015-2023 |
| **Forza Horizon 6** | Extreme | Performance Tuning + Parts + Conversions | 2026 |
| **Car Mechanic Simulator 2026** | Extreme (simulation) | Repair + Parts + Garage Layout | 2026 |
| **BeamNG.drive** | Extreme (physics) | Real-time physics + Mod ecosystem | Ongoing |
| **Automation: Car Company Tycoon** | Extreme (engineering) | Engine design + Chassis + Market | 2021 |
| **My Summer Car** | Extreme (survival) | Diegetic garage + Manual assembly | 2016 |
| **Wrench** | Maximum (hardcore sim) | Every nut, bolt, fluid tracked | 2021 |

---

## 1. GTA Online: Los Santos Tuners — The Social Garage

### Technical Analysis

**Architecture:**
- The LS Car Meet is a **shared social space** — a persistent multiplayer instance where players display cars, mod in real-time, and earn Reputation
- Membership is a one-time $50K GTA$ payment → unlocks Reputation progression (1,000 levels)
- The Mod Shop is inside the social space — you can watch other players mod their cars while you mod yours
- Auto Shop property: a player-owned business that generates contract missions tied to car culture
- Test Track: a private driving area for evaluating builds without world interference

**Data Model:**
```
Player → owns → Vehicles (stored in garages/safehouses)
Vehicle → has → Performance Mods (engine, brakes, suspension, transmission, turbo)
Vehicle → has → Visual Mods (body kits, wheels, paint, interior, window tint)
Vehicle → has → Livery (custom wrap editor with layer system)
Player → earns → Reputation (car meet participation, races, test track time)
Player → unlocks → Mods, Clothing, Trade Prices, Race Modes (via Reputation)
```

**Key Design Pattern: The garage is a place, not a menu.**
Los Santos Tuners made the garage a destination. You drive there. You park. You walk in. You see other players' cars. You mod yours while watching someone else mod theirs. The garage is a social space, not a UI overlay.

### Philosophical Analysis

**Player Archetypes Served:**

| Archetype | How They Use the Garage |
|-----------|----------------------|
| **The Showoff** | Builds visually extreme cars, parks in the meet lot, waits for attention. The garage is a stage. |
| **The Tuner** | Spends hours in the Mod Shop optimizing performance for specific race types. The garage is a workshop. |
| **The Collector** | Owns every car, stores them across multiple garages, rarely drives most. The garage is a museum. |
| **The Socialite** | Uses the Car Meet as a hangout spot, sets it as spawn point, rarely races. The garage is a clubhouse. |
| **The Hustler** | Runs Auto Shop contracts for money, mods are functional not aesthetic. The garage is a business. |
| **The Artist** | Uses the livery editor to create complex wraps, shares them with the community. The garage is a studio. |

**Psychological Satisfaction:**
- **Belonging:** The Car Meet creates a community space with "good vibes only" — no weapons, no combat, just car culture
- **Mastery:** The Reputation system rewards deep engagement with measurable progression
- **Expression:** The livery editor + mod combinations create near-infinite visual expression
- **Autonomy:** Players choose their relationship to car culture (racer, collector, artist, hustler)
- **Status:** Reputation level + car display signals standing in the community

### Garage Design Lessons for HUMMBL

| LS Tuners Feature | HUMMBL Garage Equivalent |
|-------------------|--------------------------|
| Car Meet as social space | Fleet showroom where agents display configs |
| Reputation progression | Agent ethos/race history as reputation |
| Mod Shop in social space | Live agent tuning visible to fleet |
| Test Track | Dyno — standardized benchmarking |
| Auto Shop contracts | Agent task assignments tied to car culture |
| Livery editor | Paint/livery system for bus identity |
| 1,000 Reputation levels | Granular agent progression tracking |

---

## 2. GTA 6 — The Next-Generation Garage

### What's Confirmed (as of August 27, 2026 gameplay reveal)

**Release:** November 19, 2026 — PlayStation 5, Xbox Series X|S
**Editions:** Standard ($79.99) / Ultimate ($99.99)
**Pre-load:** November 12, 2026

**Named Customization Garages (Ultimate Edition exclusive):**

| Garage | Location | Specialty | Style |
|--------|----------|-----------|-------|
| **Rideout Customs** | Crosstown, Vice City | Urban/lowrider/donk builds | Detailed interiors, exquisite rims, donk stylings, accessories, paint wraps, suspension conversions |
| **One-Eyed Willie's** | Lake Leonida | Off-road rigs | Hand-painted finishes, off-road conversions |
| **Paradise Garage** | Watson Bay | Stolen goods fencing + weapon locker + vehicle storage | Multi-functional: car storage + criminal economy hub |

**Confirmed Customization Options:**
- **Performance:** Engine, brakes, suspension, transmission, turbo
- **Visual:** Body kits, wheels, tinted windows, detailed interiors, custom paint jobs, donk stylings
- **Cultural:** Florida tuning scene aesthetic — lowrider culture, off-road culture, donk culture
- **Branding:** Vehicles carry "#rideoutcustoms" decals — in-world branding as identity

**Key Gameplay Details:**
- Jason's Safehouse holds multiple vehicles (Dinka Enduro motorcycle, Crest Kayak, Vapid Ganado pickup)
- Car restoration side quests confirmed
- Slim jim / smash window car theft mechanics (new)
- Turn signals, convertible roof animations, detailed driving physics
- Cars handle better thanks to "detailed" physics improvements (Dazed preview)
- NPC honor system (RDR2-style) affects world reactions
- Eating, sleeping, exertion affect protagonist appearance

**What's NOT Confirmed:**
- The August 27 gameplay video never shows either customization shop in action
- No customization menu appears on screen
- Base game garages (non-Ultimate) have not been named
- Online/multiplayer garage system not detailed yet (GTA Online successor unannounced)

### Technical Analysis

**Evolution from GTA V → GTA 6:**

| GTA V (2013) | GTA Online Updates | GTA 6 (2026) |
|-------------|-------------------|-------------|
| Los Santos Customs (basic) | Benny's Original Motor Works (lowrider-specific) | Rideout Customs (urban/donk) |
| TransFender (SA, 2004) | Los Santos Tuners (social garage) | One-Eyed Willie's (off-road) |
| Limited interior customization | Arena War (combat vehicles) | Detailed interiors customizable |
| Generic paint shop | LS Car Meet (social space) | Paradise Garage (multi-functional) |
| No car culture identity | Auto Shop (business + contracts) | Cultural scene identity (Florida tuning) |

**Pattern:** Rockstar has progressively moved from "garage as menu" to "garage as place" to "garage as culture." Each named garage in GTA 6 has a **cultural identity** — it's not just a shop, it's a scene. Rideout Customs is the lowrider scene. One-Eyed Willie's is the off-road scene. The garage IS the subculture.

### Philosophical Analysis

**The Florida Tuning Scene as Archetype:**

GTA 6's Leonida (Florida stand-in) has a specific car culture that maps to real-world Florida tuning:
- **Donk culture:** Tall sedans on massive wheels — a Black Southern car tradition that's both performance and peacocking
- **Lowrider culture:** Hydraulic suspension, intricate paint, Chicano/Latino car tradition
- **Off-road culture:** Lifted trucks, mud tires, rural Florida lifestyle
- **Street racing:** JDM-inspired builds, early 2000s NFS Underground aesthetic (spotted in gameplay)

Each garage serves a different **player archetype** not just functionally but culturally. You don't just "get off-road parts" at One-Eyed Willie's — you join the off-road scene. The garage is a cultural gateway.

**Player Archetypes for GTA 6:**

| Archetype | Garage They'll Live At | What They Want |
|-----------|----------------------|----------------|
| **The Donk King** | Rideout Customs | Tall, loud, flashy — status through spectacle |
| **The Off-Roader** | One-Eyed Willie's | Rugged, capable, hand-painted — authenticity through function |
| **The Street Racer** | (Unconfirmed base game garage) | JDM builds, performance-focused — speed as identity |
| **The Restorer** | (Car restoration quests) | Classic cars brought back to life — preservation as purpose |
| **The Criminal** | Paradise Garage | Cars as tools for crime — function over form |
| **The Cruiser** | Any safehouse | Sunday drives with turn signals — immersion as relaxation |

### HUMMBL, LLC GTA 6 Integration Plan

**Objective:** Create a HUMMBL, LLC presence in GTA 6 that mirrors the fleet's agent garage system.

**Phase 1 — Launch (November 19, 2026):**
- Pre-order Ultimate Edition for HUMMBL, LLC account (get Rideout Customs + One-Eyed Willie's)
- Secure the Vintage Vice City Pack (pre-order bonus, '55 Vapid Stanier with weapons locker)
- Claim all Ultimate Edition vehicles:
  - '95 Gotti Cheetah
  - '67 Vapid Dominator Buggy (Paradise Garage, Watson Bay)
  - Dinka Enduro motorcycle (Jason's Safehouse)
  - Crest Kayak (Jason's Safehouse)
  - Vapid Ganado pickup (Jason's Safehouse)
  - Shitzu Squalo boat (with weapons crate)
- Establish HUMMBL, LLC's first garage as a fleet "showroom"

**Phase 2 — Fleet Mapping (post-launch):**
- Map each HUMMBL agent to a GTA 6 car:
  - devin → reliable daily driver (Vapid Stanier — the workhorse)
  - codex → high-performance build (Gotti Cheetah — the speed demon)
  - claude-code → elegant classic (Sentinel Classic convertible — the thinker)
  - apex → tactical vehicle (Dominator Buggy — the assessor)
  - zcode → imported tuner (JDM-style build — the new arrival)
- Each car's mod configuration mirrors the agent's Garage spec
- Paint/livery uses HUMMBL color identity

**Phase 3 — Car Culture (ongoing):**
- Use car restoration quests as metaphor for agent maintenance/upgrades
- Document builds in the inspiration/garage directory
- Screenshot mod configurations as visual references for Garage TUI design
- If GTA Online successor launches: establish HUMMBL car meet as fleet social space

---

## 3. Need for Speed — The Expression Garage

### Technical Analysis

**Evolution of NFS Garage Systems:**

| Era | Games | Garage Philosophy |
|-----|-------|-------------------|
| **Underground (2003-2006)** | Underground 1/2, Most Wanted (2005) | Garage as self-expression — neon, body kits, spinners, the "Fast and Furious" era |
| **Shift (2009-2011)** | Shift 1/2, Hot Pursuit | Garage as performance — sim-lite, licensed cars, less visual customization |
| **Reboot (2015-2019)** | NFS 2015, Payback, Heat | Garage as identity — "drive how you want" philosophy, grip vs drift slider, day/night split |
| **Unbound (2022-2023)** | Unbound | Garage as art — driver customization, driving effects, tags, graffiti aesthetic |

**Key Innovation: The Handling Slider (NFS 2015)**

Ghost Games introduced a single bar with "grip" on one end and "drift" on the other. This is a **philosophical design choice**, not just a technical one:
- It acknowledges that different players want different experiences from the same car
- It makes the garage a **values expression** — do you value control or style?
- It's composable: different cars can have different handling styles
- It's the same pattern as our Garage's "transmission" (execution mode): Plan vs Edit vs Full Access

**NFS 2015 Five-Car Garage Limit:**
Ghost Games limited garage to 5 cars to force emotional attachment. This is the **anti-collector design** — you can't own everything, so what you own matters. Each car gets a name, a history, a personality.

**NFS Unbound: Customization Beyond Cars:**
- Driver customization (hair, clothes, shoes, sunglasses, face tattoos)
- Driving Effects (visual tags that appear during driving — graffiti-style expression)
- Snapshots (in-game photography to share builds)
- The garage extends from the car to the driver to the driving itself

### Philosophical Analysis

**NFS Player Archetypes:**

| Archetype | NFS Game They Love | What the Garage Means |
|-----------|-------------------|----------------------|
| **The Underground Kid** | NFS Underground 2 | Garage as rebellion — neon and body kits against the mainstream |
| **The Purist** | NFS Hot Pursuit | Garage as garage — just racing, no dressing up |
| **The Drifter** | NFS 2015/Heat | Garage as tuning — the handling slider is their primary tool |
| **The Artist** | NFS Unbound | Garage as canvas — wraps, tags, driving effects, the car as art piece |
| **The Collector** | NFS Most Wanted (2012) | Garage as discovery — finding cars in the world, not buying them |
| **The Storyteller** | NFS Heat | Garage as narrative — day car vs night car, legal vs illegal identity |

**The Five-Car Garage Philosophy:**
By limiting to 5 cars, NFS 2015 made each garage slot meaningful. This maps to the HUMMBL fleet's trust tiers — you don't have 862 agents all at TRUSTED. You have a small number of active, trusted agents and a large pool of available but untested ones. The garage size IS the trust boundary.

### Garage Design Lessons for HUMMBL

| NFS Feature | HUMMBL Garage Equivalent |
|-------------|--------------------------|
| Handling slider (grip ↔ drift) | Transmission slider (plan ↔ full-access) |
| 5-car garage limit | Active fleet size as trust boundary |
| Driver customization | Agent persona/body kit |
| Driving effects | Agent output style (verbose, terse, formal, casual) |
| Wrap/livery editor | Bus identity + visual representation |
| "Drive how you want" philosophy | "Work how you want" — agent autonomy |
| Day/night split (Heat) | Context-aware mode switching (quota high vs low) |
| Snapshot sharing | Export car spec as shareable file |

---

## 4. Forza Horizon 6 — The Engineer's Garage

### Technical Analysis

**Tuning System Architecture:**
Forza's tuning is the deepest in any arcade-accessible game. The system is **layered**:

```
Layer 1: Conversions (engine swap, aspiration, drivetrain, body kit)
  ↓ unlocks
Layer 2: Parts (race suspension, race differential, adjustable aero, tunable gearbox)
  ↓ unlocks
Layer 3: Tuning Sliders (springs, ride height, camber, toe, caster, ARBs, damping, brakes, differential, aero, gearing)
  ↓ affects
Layer 4: Performance Index (PI) — a single number that classifies the car
```

**Key Pattern: Parts unlock tuning options.** You can't tune aero until you install an aero part. You can't tune gear ratios until you install a race transmission. The garage is a **dependency graph** — each modification enables new possibilities.

**The PI System:** Every modification changes the Performance Index (PI), which determines the car's class (D, C, B, A, S1, S2, S3, X). This creates a **budget system** — you have a target class and must optimize within its PI cap. Some parts are PI-free (visual only), others cost significant PI.

**Tune Sharing:** Players can publish tunes to a shared browser. Others can download and use them. This is the **tune code** system — a car configuration is a shareable artifact.

### Philosophical Analysis

**Forza Player Archetypes:**

| Archetype | How They Use the Garage |
|-----------|----------------------|
| **The Engineer** | Spends more time tuning than driving. Seeks the optimal setup for each track. |
| **The Builder** | Creates themed builds (e.g., "all A-class cars with V8 swaps") and shares them. |
| **The Calculator** | Uses external tools (ForzaTune) to compute tuning values. The garage is a math problem. |
| **The Free Spirit** | Never tunes. Downloads others' tunes. The garage is a vending machine. |
| **The Class Climber** | Builds cars to the top of each PI class. The garage is a progression system. |

**The Dependency Graph as Philosophy:**
Forza's "parts unlock tuning" pattern reflects a real truth: **capability comes from investment.** You can't fine-tune what you haven't built. In HUMMBL terms: you can't tune an agent's reasoning depth if it doesn't have the right model (engine). You can't tune its tool access if it doesn't have the right MCP servers (wheels). The garage's dependency graph is a **capability progression** — each part you install unlocks new dimensions of tuning.

### Garage Design Lessons for HUMMBL

| Forza Feature | HUMMBL Garage Equivalent |
|---------------|--------------------------|
| Conversions (engine swap) | Engine swap — change model provider |
| Parts unlock tuning | Skills unlock capabilities — install skill → unlock tuning |
| PI system | Agent performance index — composite score |
| PI class system | Agent class (scout, builder, tank, sprinter) |
| Tune sharing | Export/import car specs |
| Tune order (tires → springs → ARBs → ...) | Build order (chassis → engine → wheels → body → paint → nitrous) |
| ForzaTune calculator | Dyno — automated tuning based on target class |
| Free vs PI-costing parts | Some skills are free (no overhead), others cost complexity |

---

## 5. Car Mechanic Simulator 2026 — The Literal Garage

### Technical Analysis

**The Garage Editor:**
CMS 2026 lets you customize the garage itself — not just the cars. You place tools (Car Lifter, Repair Table, Engine Crane, Wheel Balancer) and decorations in a physical space using a Pie Menu editor. The garage is a **workspace you design**, not just a place cars go.

**Key Pattern: The garage is a tool, not just a container.**
Where you place your tools affects your workflow. A well-organized garage makes repairs faster. This is the **ergonomics of the workspace** — the garage itself is a configurable system.

**Part System:**
- 1,000+ parts per car
- Every part has wear/tear state
- Parts are physically removed and installed (not menu-selected)
- Diagnostic tools required to identify problems
- Test track for post-repair validation

### Philosophical Analysis

**CMS Player Archetypes:**

| Archetype | How They Use the Garage |
|-----------|----------------------|
| **The Restorer** | Buys wrecked cars, brings them to concourse condition. The garage is a hospital. |
| **The Flipper** | Buys cheap, repairs minimally, sells for profit. The garage is a business. |
| **The Perfectionist** | Every bolt torqued, every part new. The garage is a temple. |
| **The Tinkerer** | Experiments with part combinations. The garage is a laboratory. |
| **The Interior Designer** | Spends hours decorating the garage space. The garage is a home. |

### Garage Design Lessons for HUMMBL

| CMS Feature | HUMMBL Garage Equivalent |
|-------------|--------------------------|
| Garage Editor (place your tools) | Customize the agent's workspace — which tools, which MCP servers, which skills |
| Diagnostic tools | Agent health checks — detect degradation, context pollution |
| Test track | Dyno — validate the build works |
| Wear/tear on parts | Agent degradation tracking — context pollution, quota exhaustion |
| 1,000+ parts | Granular agent configuration (862 skills + 18 MCP servers + 20 packages) |
| Garage decoration | Agent aesthetic — TUI theme, output style, personality |

---

## 6. My Summer Car — The Diegetic Garage

### Technical Analysis

My Summer Car is the most extreme garage implementation: **there is no UI.** Everything is diegetic. You physically open the hood. You physically unscrew bolts. You physically carry parts. You can assemble the engine wrong and it will explode on the road. The garage is not a system — the garage is the game.

**Key Pattern: Full embodiment.** The player IS the mechanic. There's no abstraction layer between player intent and mechanical action. This is the maximum end of the garage simulation spectrum.

### Philosophical Analysis

My Summer Car serves **one archetype**: The Masochist Perfectionist. Someone who wants the garage to be real, painful, and rewarding in a way that only suffering can produce. The car isn't a car until you've bled for it.

This is the **opposite** of what HUMMBL's Garage should be. HUMMBL's Garage should be accessible, composable, and fast. But it should **respect the truth** that My Summer Car represents: building something well takes effort, and shortcuts have consequences.

---

## Cross-Game Pattern Analysis

### The Garage Spectrum

```
My Summer Car ←————————————————————————→ NFS Unbound
  Diegetic                    Simulation     Menu-based     Social
  (no UI)                     (deep UI)      (quick UI)     (shared space)
  
  Wrench     CMS2026     Forza     NFS     GTA Online
  (hardcore) (sim)       (engineer) (express) (social)
```

**HUMMBL Garage Position:** Between Forza (engineer) and NFS (express), with GTA Online's social element. We want:
- Forza's depth (typed parts, dependency graph, PI system)
- NFS's expression (visual identity, driving style, personality)
- GTA Online's social dimension (showroom, reputation, shared space)
- NOT My Summer Car's diegetic pain (no manual assembly)

### Universal Garage Archetypes

Across all games, six archetypes appear consistently:

| Archetype | Core Need | Games That Serve Them Best |
|-----------|-----------|---------------------------|
| **The Engineer** | Control, optimization, understanding | Forza, Automation, Wrench |
| **The Artist** | Expression, beauty, uniqueness | NFS Unbound, GTA livery editor |
| **The Collector** | Completion, ownership, display | GTA Online, Forza |
| **The Socialite** | Community, belonging, status | GTA Online LS Car Meet |
| **The Hustler** | ROI, efficiency, business | GTA Auto Shop, CMS Flipper |
| **The Storyteller** | Narrative, meaning, identity | NFS Heat, GTA 6 (cultural garages) |

### The Five Design Principles That Emerge

1. **The garage is a place, not a menu** (GTA Online, CMS 2026)
   - HUMMBL: The Garage TUI should feel like entering a workshop, not opening a config file

2. **Parts unlock tuning** (Forza)
   - HUMMBL: Installing a skill unlocks new configuration dimensions

3. **The garage is a cultural gateway** (GTA 6)
   - HUMMBL: Each agent class (scout, builder, tank) is a subculture with its own values

4. **Limitation creates attachment** (NFS 2015)
   - HUMMBL: Active fleet size is a trust boundary — what you run matters more than what you could run

5. **The build is shareable** (Forza tunes, NFS wraps)
   - HUMMBL: Car specs are exportable artifacts that can be shared, forked, and remixed

---

## GTA 6 — HUMMBL, LLC Account Plan

### Edition & Pre-Order

| Item | Details | Status |
|------|---------|--------|
| **Edition** | Ultimate Edition ($99.99) | Need to pre-order |
| **Platform** | PlayStation 5 (primary) | Reuben's account |
| **Pre-order date** | Available now (since June 25, 2026) | Action needed |
| **Pre-load** | November 12, 2026 | — |
| **Launch** | November 19, 2026 | — |
| **Pre-order bonus** | Vintage Vice City Pack ('55 Vapid Stanier, clothing, weapon pattern) + 1 month GTA+ | — |

### Ultimate Edition Exclusive Content (for HUMMBL, LLC)

**Vehicles:**
- '95 Gotti Cheetah — high-performance flagship
- '67 Vapid Dominator Buggy — off-road capability (stored at Paradise Garage)
- Dinka Enduro motorcycle — scout vehicle
- Crest Kayak — water access
- Vapid Ganado pickup — utility/workhorse
- Shitzu Squalo boat — maritime ops (with weapons crate)

**Garages:**
- Rideout Customs (Vice City) — urban/donk builds → HUMMBL's primary tuning shop
- One-Eyed Willie's (Lake Leonida) — off-road builds → HUMMBL's secondary shop
- Paradise Garage (Watson Bay) — multi-functional storage + fencing → HUMMBL's fleet garage

**Weapons:**
- Hawk & Little Morgan Revolvers (his/hers, Vercetti Estate styled)
- Personalized variant weapons (engraved sidearms)

### HUMMBL Fleet → GTA 6 Car Mapping

| Agent | GTA 6 Car | Garage | Mod Direction |
|-------|-----------|--------|---------------|
| **devin** | '55 Vapid Stanier | Paradise Garage | Reliable, weaponized, workhorse — the daily driver |
| **codex** | '95 Gotti Cheetah | Rideout Customs | Max performance, flashy — the speed demon |
| **claude-code** | Ubermacht Sentinel Classic | Jason's Safehouse | Elegant, classic, thoughtful — the cruiser |
| **apex** | '67 Vapid Dominator Buggy | One-Eyed Willie's | Tactical, off-road, assessment-ready — the scout |
| **zcode** | JDM-style street racer | (base game garage) | Imported, tuned, new arrival — the tuner |
| **opencode** | Vapid Ganado pickup | Jason's Safehouse | Utility, capable, no-frills — the truck |
| **pi** | Dinka Enduro motorcycle | Jason's Safehouse | Fast, agile, lightweight — the responder |
| **apex** (alt) | Shitzu Squalo boat | Paradise Garage | Different domain, different capability — the naval asset |

### Documentation Plan

Every GTA 6 car build for HUMMBBL, LLC gets documented in `~/PROJECTS/inspiration/car-design/`:
- Screenshots of the car in the garage
- Full mod configuration list
- The agent spec it mirrors
- The cultural archetype it represents
- Performance test results (in-game testing)

This creates a **visual reference library** that informs the HUMMBL Garage's TUI design — the way real cars look in a real garage informs how agent configs should look in our garage.

---

## Sources

- GTA 6 gameplay reveal: https://www.hotcars.com/gta-6-car-culture-is-absolutely-unhinged-in-new-extended-gameplay/
- GTA 6 customization details: https://gta-zone.com/news/gta-6-car-customization-tuning/
- GTA 6 edition details: https://www.techradar.com/gaming/the-gta-6-editions-arent-what-we-expected-heres-whats-included-in-the-standard-and-ultimate
- GTA 6 pre-order info: https://taketwointeractivesoftwareinc.gcs-web.com/news-releases/news-release-details/rockstar-games-announces-pre-orders-grand-theft-auto-vi
- GTA 6 vehicle customization analysis: https://techy101.com/2026/08/31/gta-6-vehicle-customization-what-the-gameplay-reveal-confirmed/
- GTA 6 driving details: https://www.caranddriver.com/news/a73556603/gta-vi-gameplay-car-details/
- GTA 6 Dazed preview: https://www.polygon.com/gta-6-dazed-magazine-preview-npc-honor-realism-gameplay/
- GTA Online LS Car Meet: https://gta.wiki/w/Los_Santos_Car_Meet
- GTA Online Los Santos Tuners: https://gta.wiki/w/GTA_Online:_Los_Santos_Tuners
- LS Car Meet guide: https://www.gtaboss.gg/gta-5-online/guides/everything-you-need-to-know-about-the-gta-online-ls-car-meet
- NFS customization philosophy: https://www.polygon.com/2015/6/17/8801245/need-for-speed-drive-how-you-want-future-new-game/
- NFS narrative + 5-car garage: https://www.ign.com/articles/2015/09/29/need-for-speed-offers-a-personal-journey-with-a-narrative
- NFS Unbound customization: https://www.ea.com/news/under-the-hood-show-up-and-show-off
- NFS car creation process: https://www.speedhunters.com/2015/07/creating-the-cars-of-need-for-speed/
- NFS Most Wanted design philosophy: https://www.polygon.com/gaming/2012/8/10/3233373/need-for-speed-most-wanted-streamlines-turbo-charges-fun
- Forza Horizon 6 tuning guide: https://forzatune.com/guide/the-fully-updated-forza-tuning-guide/
- Forza tuning settings: https://game8.co/games/Forza_Horizon_6/archives/601974
- Forza conversion tuning: https://www.forzafire.com/guides/forza-horizon-conversion-tuning-guide
- Car builder simulators ranked: https://eathealthy365.com/ranking-the-top-car-build-simulator-games/
- CMS 2026 garage customization: https://www.magicgameworld.com/car-mechanic-simulator-2026-garage-customization-and-decoration/
- Avatar customization research: https://people.csail.mit.edu/culim/lim2015understanding.pdf
- Self-discrepancy and avatars: https://pmc.ncbi.nlm.nih.gov/articles/PMC7844083/
- Gran Turismo 7 ludic subjectivity: https://doi.org/10.26503/dl.v2024i2.2366
