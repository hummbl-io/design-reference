# Automotive Design and Car Culture for the HUMMBL Garage System

**Date:** 2026-09-02
**Author:** HUMMBL Design Research
**Tags:** `automotive`, `car-culture`, `garage-system`, `agent-config`, `livery`, `classification`, `typography`, `cockpit-design`

---

## Table of Contents

1. [Automotive Design Language](#1-automotive-design-language)
2. [Car Customization Culture](#2-car-customization-culture)
3. [Racing Liveries and Paint Schemes](#3-racing-liveries-and-paint-schemes)
4. [Forza/Gran Turismo Tuning Systems](#4-forzagran-turismo-tuning-systems)
5. [Automotive Color Systems](#5-automotive-color-systems)
6. [Car Classification Systems](#6-car-classification-systems)
7. [Dashboard and Cockpit Design](#7-dashboard-and-cockpit-design)
8. [Automotive Typography](#8-automotive-typography)
9. [HUMMBL Garage Crosswalk](#9-hummb-garage-crosswalk)
10. [Synthesis: How Automotive Design Informs the HUMMBL Garage](#10-synthesis-how-automotive-design-informs-the-hummb-garage)
11. [Sources](#11-sources)

---

## 1. Automotive Design Language

### Overview

Automotive design language is the formal vocabulary a manufacturer uses to shape a vehicle's body — the silhouette, proportion, surface treatment, and line work that make a car instantly recognizable as belonging to a brand or era. It is the visual equivalent of a programming language's idioms: the same functional requirements (seats, wheels, engine) can be expressed in radically different "styles." Designers speak of **form language** (the family of shapes a brand favors), **surface treatment** (how those shapes are resolved — hard creases vs. soft blends), and **proportion** (the relationship of wheelbase, overhang, greenhouse, and ride height). Together these produce a car's **stance** — the sense of how it sits on its wheels, whether crouched and aggressive or upright and formal.

The side profile is considered the essential canvas: it contains the silhouette, proportion, and the full image of the vehicle while bridging the brand identity expressed at the front and rear. Within that profile, a handful of named features do most of the work.

### Key Examples

- **Audi A3 Sportback / Audi family:** Audi's design language has been formally studied as a graph-based "styling language" composed of **character lines** and elements the company internally calls "design genes." A formal syntax, semantics, and pragmatics of these lines can almost completely reconstruct the exterior of the Audi family in CATIA V5 with Class A surface quality. The Audi form language is defined by crisp, interlocking character lines and a disciplined, almost architectural surface treatment.
- **Genesis GV60:** A counter-example of organic, seamless surfacing. The GV60's body surfacing is "seamless and minimal without undercuts or character lines," with muscular volumes bulging beneath the surface. Genesis's signature "Two Lines" quad-lamp graphic is reinterpreted as a "sporty, dynamic double wedge." This is the wedge-vs-organic spectrum in a single brand family.
- **Volvo shoulder line:** The "shoulder line" — the line formed where the top and side surfaces meet, running from hood/fender shoulder to boot-lid/quarter-panel shoulder — is described as having its strongest modern expression in Volvo Cars, giving their vehicles a squared, architectural stance.

### Technical Details

Key design-language terms (per standard automotive terminology):

- **Character line / swage line:** A crease pressed into the side of a car to give visual interest and, sometimes, to improve panel rigidity. Interchangeable terms.
- **Daylight Opening (DLO):** A US DOT / SAE term for the maximum unobstructed opening through any glass aperture, including reveal or garnish moldings. The DLO defines the graphic shape of the windows — the "greenhouse" — and is one of the most expressive elements of a car's face. The greenhouse is the glassed-in upper section; the DLO describes the actual window areas only. On windshields, the DLO is measured to the edge of the complete blackout (opaque) area, not the dot-fade zone.
- **Shoulder line:** The line/shoulder formed by the meeting of top and side surfaces extending from hood/fender shoulder to boot-lid/quarter-panel shoulder.
- **Greenhouse:** The glassed-in upper section of the body; the DLO describes the window areas within it.
- **Wedge vs. organic forms:** Wedge forms use hard, intersecting creases and a forward-leaning, aggressive profile (Lamborghini Countach, Audi R8). Organic forms use seamless, tensioned surfaces with few or no character lines (Genesis GV60, many modern EVs). Most production cars sit on a spectrum between the two.
- **Stance:** The perceived relationship of the body to the wheels and ground — driven by ride height, track width, and wheel/tire proportion.

### HUMMBL Crosswalk

The **chassis** (runtime) is the form-language analog. Just as Audi's character lines and Genesis's seamless surfaces are brand-defining idioms that persist across models, a HUMMBL runtime has a "form language": the idioms, conventions, and surface treatment of its API surface, logging, error handling, and lifecycle. A wedge-form runtime is sharp, explicit, and creased (strict typing, explicit contracts). An organic-form runtime is seamless and tensioned (dynamic, inferred, fluid). The DLO maps to the runtime's **observability surface** — the "windows" through which operators see into the agent. The greenhouse/DLO proportion maps to how much of the agent's interior is visible vs. opaque.

---

## 2. Car Customization Culture

### Overview

Car customization culture is the global ecosystem of subcultures that modify vehicles according to shared aesthetic and performance philosophies. Each subculture has its own honored marques, modification conventions, wheel preferences, stance rules, and community norms. They are the real-world analog of "build philosophies" — coherent, named approaches to configuring a machine for a particular identity and purpose. Understanding them gives the Garage a vocabulary of *build archetypes* rather than just a parts catalog.

### Key Examples

- **JDM (Japanese Domestic Market):** Originated in Japan's tuning scene; values precision engineering, weight reduction, balanced performance, and function-over-flash. Respects a 400 HP S2000 with perfect suspension geometry over a 700 HP "dyno queen." Wheel hallmarks: lightweight forged wheels from Volk Racing (TE37, CE28), Enkei, Advan, SSR. Iconic models: Toyota Supra, Nissan Skyline GT-R, Honda NSX, Honda S2000. Aero from Rocket Bunny, Pandem, RE Amemiya.
- **American Muscle:** Born in the 1950s–60s golden age — Ford Mustang, Chevrolet Camaro, Dodge Charger. V8-powered, affordable, straight-line-speed-oriented. Modifications center on engine overhauls, superchargers, turbochargers, exhaust; drag racing is the natural battleground.
- **Lowrider:** Emerged from Chicano communities in Southern California; motto "Low and Slow." Rolling artworks with hydraulic/air suspension (cars "hop" and "dance"), candy paint, murals, velvet interiors, wire wheels. A statement of cultural identity and resistance to mainstream car culture.
- **Donk / Hi-Riser:** Southern US, Dirty South hip-hop culture. Extreme suspension lifts, oversized wheels (20″–30″+), candy paint, powerful audio. Typically applied to 1971–1976 Chevrolet Impalas and Caprices, plus "boxes" (1977–1990 B-bodies) and "bubbles" (1991–1996 B-bodies). Goal: extravagant presence.
- **Stance:** Global; aesthetics over performance. Extreme lowering, aggressive wheel fitment, stretched tires, extreme negative camber. Pursuit of perfect "fitment" — wheel and tire aligning flush with the fender edge ("hellaflush"). Air suspension lets cars sit low for shows and rise for driving.
- **Euro / OEM+:** Clean, minimalist, "less is more." Subtle lowering, high-quality wheels (BBS mesh, OZ, HRE, Rotiform, Audi OEM "rotor"), shaved body panels, OEM part upgrades. Enhances original design lines rather than obscuring them. Emphasis on driving dynamics — steering feedback, chassis balance, braking feel.
- **Restomod (e.g., Singer):** Restored + modified — a classic car rebuilt with modern components while preserving its essence. Singer Vehicle Design (founded 2009 by Rob Dickinson) "reimagines" the air-cooled Porsche 911 (Type 964, 1989–1994): the car is disassembled to the bare steel monocoque, then rebuilt with carbon-fiber bodywork, a Mezger flat-six (3.6/3.8/4.0 L, up to 390 HP), Öhlins adaptive dampers, and Fuchs-style 17″ wheels. Singer insists it "reimagines" rather than "restomods." Cars cost ~US$835K–$2.7M with a ~3-year waitlist; 300+ completed by 2024. Crucially, the result is *analog* — no touchscreens, no self-driving — faithful to the era but better.

### Technical Details

| Culture | Origin | Signature Mods | Wheel Hallmarks | Philosophy |
|---|---|---|---|---|
| JDM | Japan | ITBs, turbo, suspension geometry | TE37, CE28, Advan, SSR (forged, light) | Balance over raw power; function-first |
| American Muscle | USA (Detroit) | Supercharger, exhaust, big V8 | Wide steel/alloy, drag slicks | Straight-line power, sound, simplicity |
| Lowrider | SoCal/Chicano | Hydraulic/air suspension, candy paint, murals | Wire wheels (13″-14″) | Low and slow; rolling art; cultural identity |
| Donk | Southern US | Suspension lift, oversized wheels (22″-30″+) | Large-diameter custom (vibrant) | Extravagant presence |
| Stance | Global | Coilovers/air, stretched tires, negative camber | Flush-fitment multi-piece | Aesthetics over performance; perfect fitment |
| Euro/OEM+ | Europe | Subtle lowering, OEM+ upgrades | BBS, OZ, HRE, Audi rotor | Less is more; enhance, don't transform |
| Restomod | Global | Modern mechanicals in classic shell | Period-correct style, modern tires | Preserve essence, modernize capability |

### HUMMBL Crosswalk

Customization cultures are **build archetypes** for agent configuration. Each defines a coherent philosophy for how the four Garage components (chassis, engine, wheels, paint) should be combined:

- **JDM agent:** lightweight runtime, balanced mid-tier model, focused skill set, understated livery. Function-first; every component earns its PI cost.
- **Muscle agent:** heavy-duty runtime, max-power model, minimal but high-torque skills, loud livery. Optimized for throughput on straight-line tasks.
- **Lowrider agent:** ornate, expressive livery; hydraulic-like dynamic state changes; community/identity-forward. The "show car" agent — built to be seen and to perform ritual.
- **Stance agent:** aesthetic-extreme; fitment-obsessed; sacrifices some performance for visual coherence. Useful for agents whose *appearance* (livery/branding) matters more than raw throughput.
- **Restomod agent:** a classic, proven runtime chassis rebuilt with a modern model and modern skills — preserving a known-good architecture while upgrading capability. The Singer pattern: analog core, modern science.

---

## 3. Racing Liveries and Paint Schemes

### Overview

A racing livery is the sponsored paint scheme applied to a competition car. Before 1968, Grand Prix cars ran in **national colors** — British racing green, Italian rosso corsa, German white/silver, French bleu de France. Colin Chapman broke that tradition in 1968 by signing an £85,000 deal with Imperial Tobacco (John Player & Sons), replacing Lotus's British racing green with a Gold Leaf cigarette-packet scheme on May 12, 1968 — the birth of the motorsport sponsorship era. Liveries became moving billboards and, eventually, some of the most recognizable graphic identities in the world. The best liveries use stripes that *flow with the body lines of the car*, making it "look as if it was going fast even when it was standing still."

### Key Examples

- **Martini Racing:** Dark blue, light blue, and red stripes on a white (sometimes silver/red/green) background. Birthed in the psychedelic 1970s when Porsche designer Anatole Lapine turned the Porsche 917 LH into the "Hippie Car" (blue with green swirls, #3), which took 2nd at the 1970 24 Hours of Le Mans. In 1971 the livery was reorganized into the Martini & Rossi corporate colors with flowing stripes. Has appeared on sports cars, rally cars, F1 cars (Martini-branded Porsche 962 at Le Mans; Williams F1), and powerboats. Always fresh, always familiar — the stripes follow the car's lines.
- **Gulf Oil:** Light blue and orange (often on a pale blue body). Most famously associated with the Gulf-sponsored JWA Porsche 917K and the Ford GT40 (the #6 P1075 GT40 won the 1969 Le Mans; its roundel numbers were hand-painted, not a standard font — closest match is Microgramma). The Gulf orange-on-ice-blue scheme is one of the most reproduced liveries in sim racing and custom culture.
- **John Player Special ("Black Gold"):** Black with gold detailing, resembling the John Player cigarette packet. Colin Chapman's Lotus 49 debuted the Gold Leaf scheme in 1968; the black-and-gold John Player Special followed on Lotus (most iconic on the Lotus 72/79 era). The "Black Gold" livery has outlasted the Player brand, Chapman, and ~15 Lotus iterations.
- **Rothmans:** Restrained and tasteful — white car with blue stripes along the sides, split by a gold stripe with a red flash at its center. Most strongly associated with Porsche (victories at Le Mans and Paris-Dakar in the Porsche 962) and the Williams F1 team. Also appeared on the Ford Escort RS1800 in the 1981 World Rally Championship.
- **Marlboro McLaren:** Red and white, with the Marlboro chevron. Marlboro entered F1 with BRM in 1972, then leapt to McLaren in 1974 (Emerson Fittipaldi's first title year, M23 chassis). The red-and-white combination ran 1974–1996 (23 consecutive seasons as title sponsor) and became iconic through James Hunt (1976), Niki Lauda, Alain Prost, and Ayrton Senna. Visual simplicity is its trump: high contrast between white background, red chevron, and black text. Marlboro later sponsored Ferrari from 1984 onward.
- **Castrol Honda:** Green, white, and red — Castrol's corporate colors (red and green on white), which also happen to be the Italian flag. Unveiled March 20, 2013 for the FIA WTCC Civic; the livery was designed to accentuate the Civic's lines while reflecting Castrol + Honda + the nationalities of J.A.S. Motorsport and drivers Gabriele Tarquini (Italian) and Tiago Monteiro (Portuguese).

### Technical Details

- **National racing colors (pre-1968):** British racing green; Italian rosso corsa (racing red); German white/silver (Silberpfeile/Silver Arrows — reportedly stripped to bare metal to meet a weight limit in the 1930s); French bleu de France.
- **Livery design principle:** Stripes that flow with body lines create perceived speed at rest and remain recognizable across radically different car shapes (Martini works on a 917, a rally Escort, and an F1 car).
- **Racing number typography:** Numbers are typically displayed on white oblong backgrounds (min. 48 cm × 33 cm, extending ≥5 cm beyond the number outline), black, min. 23 cm high with ≥3.8 cm stroke width, on each side of the vehicle. On white cars the background must be delineated by a continuous black line. Common number fonts: rounded "LeMans" style, Helvetica Neue Condensed Bold (FIA WEC/Le Mans plates), Microgramma (FORD sill lettering on the GT40), Trade Gothic Bold No.2 (similar to rounded race numbers). Period-correct numbers were often hand-painted, so no single font replicates them exactly. Roundel number decals (white circle with number) are a Le Mans/WEC convention; available font options include Arial Bold, Helvetica Neue CB, Stencil, LeMans, Futura Bold.

### HUMMBL Crosswalk

Liveries map directly to the **paint** (livery) component — the agent's visual identity and branding. Key transferable principles:

- A livery should *follow the lines of the chassis* — the agent's branding should be coherent with its runtime's form language, not applied as a decal on top.
- Sponsor/co-brand colors can encode *provenance and team affiliation* (which fleet, which mission family, which sponsor-model).
- Racing number typography → agent **ID/instance numbering** with a defined typeface, stroke weight, and roundel convention. A HUMMBL agent's "race number" is its instance ID, rendered in a consistent, legible, high-contrast scheme.
- The Martini/Gulf/JPS/Rothmans/Marlboro palette gives the Garage a library of *named, documented livery presets* rather than free-form color pickers.

---

## 4. Forza/Gran Turismo Tuning Systems

### Overview

Racing games classify and tune cars through quantitative performance systems so that heterogeneous vehicles can be matched into fair events. **Forza** uses a **Performance Index (PI)** — a 100–999 composite score divided into lettered classes. **Gran Turismo** uses **Performance Points (PP)** and a separate **Car Grade** system (N for street cars, Gr for race cars). Both systems let players upgrade components (tires, weight, engine, suspension, aero) and tune sliders (spring rate, damping, camber, gearing, aero) within a PI/PP budget. The genius of these systems is that they make a *single number* summarize a multi-dimensional vehicle, enabling class-based matchmaking — exactly the problem HUMMBL faces in classifying heterogeneous agents.

### Key Examples

- **Forza Horizon 6 PI classes:** D (100–500), C (501–600), B (601–700), A (701–800), S1 (801–900), S2 (901–998), and a new R class (901–998, replacing the old top of S2, for race cars/prototypes/hypercars). PI is built from 6 performance ratings (speed, handling, acceleration, launch, braking, and a composite), each scored 0–10. Typical cars: D = stock AE86, Honda Beat; C = VW Golf GTI; B = Subaru WRX STI stock; A = NSX, tuned GT-R; S1 = Lamborghini Huracán; S2/R = Bugatti Veyron, McLaren Senna, Koenigsegg Jesko, Hoonicorn.
- **Gran Turismo Car Grades:** N-grades for street-legal vehicles (power increases as the number goes up: N100 → N1000); Gr-grades for race/specially tuned cars (power increases as the number goes *down*: Gr.1 fastest, then Gr.2, Gr.3, Gr.4, with Gr.B for rally). Cars can be tuned up or down a grade or two by adjusting power ratio and weight. **Performance Points (PP)** debuted in GT5 Prologue Spec II and appear in GT5, GT6, GT7; PP-restricted races cap entries and allow detuning (adjusting power and weight) to meet a max PP. PP factors include weight distribution, power/weight ratio, and downforce.
- **Upgrade priority (Forza):** The community-documented optimal order is tires → wheels (lighter = less mass) → brakes → suspension (race suspension unlocks the full tuning menu) → engine/transmission → aerodynamics. Weight reduction is "brokenly efficient" — it improves acceleration, handling, braking, *and* launch for low PI cost. PI efficiency beats total PI: an A-class car at 790 PI with good upgrades beats an 800 PI build that wasted budget on an AWD swap.

### Technical Details

- **PI is not fixed:** Every performance part raises PI; enough parts push a car into the next class. Tuning lets you trim a build to sit right on a class limit (e.g., 699 PI to stay in A-class) to keep the most power the bracket allows.
- **Class-cap strategy:** Competitive builds are tuned to land as close to the class ceiling as possible without tipping over. Keep one conservative legal variant for weekly restrictions.
- **Route-driven PI allocation:** PI should go where the route is failing — grip/braking for tight road routes, power/aero for speed routes, recovery/surface control for dirt.
- **Gran Turismo tuning sliders:** Power Ratio (% of raw horsepower), gear ratios (lower = faster acceleration, lower top speed; "auto set" option available), plus suspension, damping, camber, downforce, brake balance.
- **Matchmaking rule:** Events match AI to the specified PI/PP class. Bringing an over-class car triggers throttle limiters — you can't bully the field with raw class.

### HUMMBL Crosswalk

This is the most directly transferable system. Map:

- **PI/PP → Agent Performance Index (API):** a single composite score (e.g., 100–999) summarizing an agent's capability across rated dimensions (reasoning speed, tool-use accuracy, context handling, launch/latency, braking/safety). Built from sub-scores each 0–10.
- **Class system → Agent Tier:** D/C/B/A/S1/S2/R (or N/Gr) tiers that gate which missions an agent may enter. A "D-class" agent handles simple retrieval; an "R-class" agent handles autonomous long-horizon research.
- **Upgrade trees → Garage component upgrades:** tires→wheels→brakes→suspension→engine→aero maps to a priority order for upgrading agent components (e.g., context window → tools → safety → runtime → model → observability). Each upgrade costs API budget.
- **Tuning sliders → Agent tuning parameters:** temperature, top-p, max tokens, tool-call budget, retry policy, context retention — each a slider with a PI/PP cost, tuned to sit just under a class ceiling.
- **Class-cap strategy → Mission matchmaking:** agents are tuned to the top of their allowed tier; missions specify a max tier. Over-tier agents are throttled, not banned — preserving fairness.
- **PI efficiency over total PI:** an agent with well-chosen mid-tier components can outperform a higher-PI agent with wasteful upgrades. The Garage should surface *efficiency* (capability per PI point), not just raw score.

---

## 5. Automotive Color Systems

### Overview

Automotive color is not a single paint chip — it is a layered optical system. A car's finish is built from one of three optical mechanisms (or combinations): **absorption pigment** (solid color), **suspended metal flake** (metallic), or **interference pearl** (mica/ceramic platelets that split and recombine light). Beyond these, custom culture adds **candy** (translucent tint over a reflective base), **matte** (flattened clear coat), and **color-shifting/chameleon** (angle-dependent pigments). Factory colors are specified by **paint codes**; the wrap industry has built an entire parallel culture around vinyl films that mimic all of the above without painting.

### Key Examples

- **Factory pearl whites (tri-stage):** The most common tri-stage factory finish — an opaque/semi-opaque ground coat (white or color-matched) under a translucent pearl/mica mid-coat (2–4 coats) that adds subtle shimmer and angle-dependent glow, sealed with clear coat. Valued in the luxury segment for "soft glow" and color-shifting depth; harder to repair than metallic.
- **Candy Apple Red:** The iconic candy — a highly translucent tinted "candy" mid-coat sprayed over a bright metallic or reflective base (silver, gold, metallic red). More coats = darker/richer. Watery and prone to runs/streaks if over-applied. The signature finish of lowrider and show culture.
- **Color-shifting / chameleon:** Dramatic angle-dependent color changes (e.g., purple→green→gold), usually over a dark/black base for maximum pop. Dupli-Color SHIFT line: "Dragon Tail" (purple→green, SH500), "Dragon Scale" (purple→blue, SH501), "Dragon Fire" (maroon→gold, SH502). DNA Custom Paints Color-Shift Pearls: "Algae," "Northern Lights," "Purple Haze," "Galactic Sunset," etc. Applied like a 3-layer pearl; 3–4 coats over black for max effect.
- **Vinyl wrap culture:** Wraps replicate all three optical systems in film. Metallic films add microscopic aluminum flake (bright when lit straight-on, drops to base tone at shallow angles — the "flip" that makes metallic read as expensive). Pearl films replace metal flake with transparent mica/ceramic platelets coated in ultra-thin metal oxide; light reflects off both outer and underside coatings, and the two waves interfere. Over-stretching a metallic panel thins flake density and reads lighter/duller — so an entire vehicle should use one production batch.

### Technical Details

| Finish | Optical Mechanism | Layers | Characteristics |
|---|---|---|---|
| Solid | Absorption pigment | Base + clear | Flat, consistent, easy to match/repair |
| Metallic | Suspended aluminum flake | Base (with flake) + clear | "Flip" — bright straight-on, dark at angle; sporty, repairable |
| Pearl / Mica | Interference (metal-oxide-coated platelets) | Ground + pearl mid-coat (2–4) + clear | Soft glow, angle-dependent tint; "looks expensive," hard to repair |
| Candy | Translucent tint over reflective base | Metallic base + candy mid-coat + clear | Deep, vibrant, rich; more coats = darker; run-prone |
| Matte | Flattened clear coat | Base + matte clear | Non-reflective; high-maintenance; shows defects |
| Chameleon/Color-shift | Advanced interference pigments | Dark base + shift mid-coat (3–4) + clear | Angle-dependent color change; evenness critical |

- **Tri-stage = three-coat process:** ground/base coat → effect mid-coat → clear coat. The mid-coat is the effect layer (shimmer, depth, tint, or color-shift).
- **Batch matching:** Metallic and pearl finishes vary by production batch; stretching changes density. Keep a vehicle on one batch for panel-to-panel consistency.
- **Market trend:** Premium/luxury segment shifting toward multi-dimensional, light-interactive finishes (pearl, chameleon); metallic remains the sporty staple; solid is budget/fleet.

### HUMMBL Crosswalk

Color systems map to **paint (livery) finish types** for agents — not just hue, but *optical behavior*:

- **Solid livery:** flat, consistent agent branding; easy to version and repair. Default for utility agents.
- **Metallic livery:** agent branding with "flip" — reads differently in different contexts (e.g., verbose in debug, terse in production). Sporty, repairable.
- **Pearl livery:** soft, angle-dependent identity — the agent's brand subtly shifts character depending on the observer/operator context. Luxury-tier agents.
- **Candy livery:** deep, rich identity built over a reflective "base persona"; more layers = richer/darker. Show-case agents.
- **Matte livery:** understated, non-reflective; high-maintenance, shows defects — for agents where restraint is the brand.
- **Color-shifting livery:** agent identity that changes with viewing angle/context (e.g., a research agent that presents differently to end-users vs. operators). Reserved for high-end, context-aware agents.
- **Paint codes → livery version codes:** each livery variant gets a code (like a factory paint code) for reproducibility and batch-matched consistency across a fleet.

---

## 6. Car Classification Systems

### Overview

Real motorsport classifies vehicles through **homologation** — the official certification that a minimum number of cars of a specific model has been produced on series-production terms to justify entry into a given group. The FIA's **Appendix J** defines categories and groups; capacity classes subdivide them. Classification exists so that dissimilar vehicles can compete fairly within a bracket, and so that manufacturers must actually build road-going examples to race (homologation specials). The history of classification is a pendulum: permissive rules create runaway performance (Group B), which triggers bans and tighter formulas (Group A, then World Rally Car, then Rally1).

### Key Examples

- **FIA Appendix J (1982 onward):** Introduced Groups N (production), A (touring), B (grand touring), C (sports cars), D (international formula), E (formula libre). Each group had 4 capacity classes (e.g., ≤1400 cc, 1401–1600, 1601–2000, >2000), with a turbo/supercharger correction factor (×1.4, later ×1.7). Group B (1982–1986) fostered the fastest, most powerful rally cars ever — the "golden era" — but was banned after fatal accidents (Henri Toivonen/Sergio Cresto, 1986 Tour de Corse). Group S was abandoned; Group A became the top rally class (2.0 L, 300 HP limit).
- **FIA Rally Pyramid (2019 overhaul):** Common nomenclature aligning rally classes with formula-racing terminology. **Rally1** = elite WRC (top of pyramid); **Rally5** = cost-effective introductory rallying at the foot. Tiers align with FIA sporting classes RC1–RC5. Groups A, B, N within their homologation period remain eligible. Group A/N were phased out as the Groups Rally (Rally1–5) took over.
- **24 Hours of Le Mans / WEC (2026):** Three classes on the grid. **Hypercar** (top class; debuted 2021; accommodates LMH and LMDh regulations; min weight 1030 kg, max 500 kW; Balance of Performance levels the field; Michelin single tire supplier; 23 entries in 2026 including Toyota, Ferrari, BMW, Cadillac, Alpine, Peugeot, Aston Martin Valkyrie, Genesis). **LMP2** (licensed Oreca 07-Gibson chassis; ~10 s/lap slower than Hypercar; 16 entries at Le Mans 2026). **LMGT3** (GT3-based, 23 entries). 2026 overall winner: #7 Toyota TR010 Hybrid (381 laps, 24:03:01).
- **FIA Appendix J capacity classes (18 total):** from ≤500 cm³ up to >6000 cm³ in graduated steps — the granular engine-size taxonomy underlying the groups.

### Technical Details

- **Homologation:** Official FIA/FISA certification that a minimum production run exists. Application submitted by the ASN of the manufacturing country; produces a **homologation form**. Homologation becomes null 5 years after series production stops (under 10% of the group's minimum production).
- **Category I vs II:** Category I = production-derived (Groups N, A, R); Category II = sports/prototype (Group C) and formula cars (D, E).
- **Balance of Performance (BoP):** Used in Hypercar/GT to equalize dissimilar cars via weight, power, and aero adjustments — the real-world analog of Forza's class-cap throttling.
- **WRC class evolution:** Group B (1982–86) → Group A (1987–1996) → World Rally Car (1997–2021) → Rally1 (2022+). Each swing tightened limits after performance runaway.

### HUMMBL Crosswalk

- **Homologation → Agent certification:** an agent must meet a minimum "production" standard (tested behaviors, documented capabilities, reproducible builds) to be certified for a tier. A homologation form = an agent's certification manifest.
- **Groups N/A/B/C → Agent class families:** N = production/stock agents (off-the-shelf, unmodified); A = tuned production agents (modified within limits); B = high-performance specialist agents (powerful but risky — the "Group B" archetype for high-capability, high-variance agents); C = prototype/research agents (not road-legal equivalents).
- **Capacity classes → capability sub-classes:** just as engines are classed by displacement, agents can be sub-classed by context window / parameter count / tool-budget "displacement."
- **Rally Pyramid Rally1–Rally5 → Agent tier ladder:** a numbered pyramid from introductory (Rally5 = D-class) to elite (Rally1 = R-class), with common nomenclature across the fleet.
- **BoP → Agent balancing:** for multi-agent missions, apply Balance of Performance — adjust weight (latency), power (model tier), and aero (tool access) so dissimilar agents compete fairly in the same bracket.
- **The Group B lesson:** permissive high-performance tiers breed runaway capability and risk; the Garage should expect to tighten high-tier rules after incidents, exactly as the FIA did.

---

## 7. Dashboard and Cockpit Design

### Overview

The cockpit is the operator's interface with the machine — and its design philosophy spans a spectrum from **maximal analog information** (a full gauge cluster, every parameter visible) to **extreme minimalism** (Tesla's removal of the instrument cluster entirely). The cockpit is where the operator *reads* the machine's state and *actuates* controls. Its design encodes a theory of attention: how much information the operator can process, how fast, and through what modality. F1 steering wheels are the apex of information density and customization; fighter-jet HUDs pioneered projecting critical data into the operator's forward view; Tesla pioneered removing the cluster altogether in pursuit of autonomy-era minimalism.

### Key Examples

- **F1 steering wheel displays:** Each driver's wheel software is deeply personalized. Charles Leclerc used the *same* configuration from his 2019 Ferrari debut through 2025 — a "clean and immediate display, featuring large, easily readable and direct data," deliberately contrasting Sebastian Vettel's highly condensed, information-dense layout. For 2026 Leclerc overhauled it for the first time. Lewis Hamilton, on joining Ferrari, requested a Mercedes-inspired layout: Ferrari re-programmed how much data is provided, added 'SOC' (battery state of charge, 1–12) and 'ENG' (engine map) indicators in the upper left, and built a new clutch/gear lever for ergonomics — because at Mercedes power-unit management was linked to a single 'STRAT' knob, whereas Ferrari splits engine (ENG) and hybrid (SOC) management. Ferrari grants drivers unusual freedom to tailor the wheel.
- **Ferrari Luce (all-electric, 2026):** Interior designed by Jony Ive (former Apple CDO) and Marc Newson at Lovefrom — "when Apple meets Ferrari." A retro-futuristic cockpit mixing classic Ferrari influences with Apple UI iconography: recessed circle dials, yellow marks, three-spoke wheel (inspired by the classic 1950s–60s Nardi wooden wheel, in anodized aluminum + leather), red twist "manettino" drive-mode switches. The gauge "binnacle" uses Samsung OLED screens for rich contrast. Emphasis on *tactile controls* and restraint — 40 individual glass parts (vs. 3–4 in a normal luxury car). Deliberately analog-feeling despite being electric.
- **Tesla Model 3 minimalism:** Tesla dropped the traditional instrument cluster behind the steering wheel, sparking debate about a HUD. The theory: a HUD buries hardware in the dash so that when the car reaches full autonomy, the HUD "effectively disappears, instantaneously restoring the minimalist look." Augmented-reality HUD concepts project speed, navigation, and volume onto the windshield, keeping the driver's eyes on the road with full peripheral vision. The minimalist dash is a bet on autonomy.
- **Analog gauges vs. digital dashes:** Traditional analog gauges (tachometer, speedometer, fuel, temp) give at-a-glance analog reading via needle position; digital dashes (configurable TFT) offer density and reconfigurability. The Luce's "binnacle" represents the state of the art: OLED screens that mimic analog dials but with digital flexibility.

### Technical Details

- **Information-density spectrum:** Vettel-style (maximally condensed, everything visible) ↔ Leclerc-style (clean, large, immediate, minimal) ↔ Tesla (cluster removed entirely). The choice encodes a theory of operator attention and autonomy level.
- **HUD principles (from fighter jets):** project critical data (speed, heading, navigation, warnings) into forward view so the operator never looks down; preserve full peripheral vision; allow augmented-reality interaction.
- **Manettino:** Ferrari's signature physical drive-mode dial — a tactile, unambiguous mode selector. A design lesson in *physical affordances for mode switching*.
- **Personalization:** F1 teams re-program data provision per driver; the wheel is a personal instrument, not a generic dashboard.

### HUMMBL Crosswalk

The cockpit maps to the **agent's operator dashboard / observability surface**:

- **Analog-gauge dashboard:** a fixed, at-a-glance panel showing core agent vitals (tokens/s, tool calls/s, error rate, latency) as needle-style gauges. Best for operators who need fast, peripheral awareness.
- **Digital dash (F1-style):** a reconfigurable, personalized operator display — each operator configures their own "steering wheel layout" (which metrics, what density). Support per-operator presets like F1 drivers' wheel software.
- **HUD mode:** project the most critical agent state (status, current task, alerts) into the operator's primary workflow surface so they never context-switch to a dashboard. The autonomy-era minimalism play: as agents become more autonomous, the dashboard can "disappear."
- **Manettino → mode dial:** a tactile, unambiguous physical-style control for switching agent operating modes (e.g., cautious/balanced/aggressive) — borrow Ferrari's single-dial pattern for mode selection.
- **Information-density as a config dimension:** let operators choose Leclerc-style (clean, large, immediate) vs. Vettel-style (dense, everything visible) layouts. This is a *preference*, not a capability — both see the same agent.
- **The Luce lesson:** analog-feeling, tactile UI on top of digital flexibility — the operator surface should *feel* physical and immediate even when backed by reconfigurable screens.

---

## 8. Automotive Typography

### Overview

Automotive typography is the lettering, badging, and logotype design that identifies a vehicle and its maker. It spans **hood ornaments / three-dimensional badges** (the physical sculpture on the nose), **logotype/wordmark design** (the lettering), and **racing number typography** (the functional numerals that identify a car on track). Badges are among the most legally protected marks on earth; they encode heritage, founder identity, and national symbolism. Racing numbers are functional typography governed by regulations (size, stroke, contrast).

### Key Examples

- **Ferrari — the Prancing Horse (Cavallino Rampante):** Adopted by Enzo Ferrari from the coat of arms of Francesco Baracca, Italy's most renowned WWI military aviator — repurposed from military aviation to motorsport, benefiting from powerful cultural associations and political endorsement under Fascist Italy. The horse on a yellow shield (the color of Modena) is one of the most recognizable marks in the world.
- **Porsche — the crest:** First adorned a Porsche in 1952. Originated from a 1951 design competition among German art academies (prize: 1,000 DM) — none won. The idea came from Max Hoffman, an Austrian-born US importer, who saw potential for a "quality seal" after winning at the Watkins Glen Concours. Internally, only the PORSCHE lettering is officially the "logo"; fans view the whole crest as the logo. Modernized in a 3-year process for the "75 years of Porsche sports cars" anniversary: brushed precious metal, 3D honeycomb structure, refreshed crest animal, subtler gold. All historic crests available through Porsche Classic.
- **Mercedes-Benz — the three-pointed star:** Created by Gottlieb Daimler's sons Paul and Adolf, registered 1909; three points symbolize Daimler's ambition to power vehicles on land, water, and air (the company genuinely built engines for cars, boats, and airships). After the 1926 DMG–Benz merger, the DMG star was placed inside a laurel wreath from the Benz emblem; the wreath simplified into today's plain ring. A 2009 update flattened the 3D chrome star; refinements since push an ever-simpler flat 2D star tuned for apps, screens, and connected-car interfaces. "Mercedes" comes from Mercédès Jellinek, daughter of Emil Jellinek (Austrian dealer/racer who competed as "Monsieur Mercedes"). Signature silver traces to the 1930s Silver Arrows, reportedly stripped to bare metal to meet a weight limit.
- **Lamborghini — the Raging Bull:** Gold bull on black. Ferruccio Lamborghini's personal taste (zodiac sign: Taurus) more than a macho display. Five different logos since 1953; the current color scheme arrived ~two decades after founding. The original Trattori logo (1948) was a triangle divided into three quadrants spelling "F L C" (Ferruccio Lamborghini, Cento). Automobili Lamborghini founded 1963, ~20 minutes from Ferrari's factory — born of Ferruccio's displeasure with Italian exotics.
- **BMW / Tesla:** BMW's roundel (blue/white quadrants, origin debated — propeller myth vs. Rapp Motors heritage) is a study in geometric circular logotype. Tesla's wordmark (sans-serif, tech-minimal) represents the EV-era shift from heraldic crests to clean tech logotype.

### Technical Details

- **Racing number regulations:** Numbers must be durable, black, min. 23 cm high, min. 3.8 cm stroke, on a white oblong ≥48 cm × 33 cm extending ≥5 cm beyond the number outline; displayed on each side (front doors / alongside cockpit). On white vehicles, delineate the background with a continuous black line. Period-correct numbers were hand-painted — no single font replicates them.
- **Racing number fonts (common):** "LeMans" rounded style; Helvetica Neue Condensed Bold (FIA WEC/Le Mans plates); Microgramma (FORD sill lettering on the GT40); Trade Gothic Bold No.2 (similar to rounded race numbers); Arial Bold, Futura Bold, Stencil (decal options). Roundel number decals (white circle + number) are a Le Mans/WEC convention.
- **24 Hours of Le Mans wordmark:** Custom endurance-racing lettering — clean, upright modern sans capitals in signature green, with a circuit-and-clock emblem. Not a single downloadable font; closest free matches: Saira, Titillium Web, Archivo. Even strokes, open counters, measured spacing — a contemporary sans that feels precise and international.
- **Badge evolution trend:** heraldic/3D chrome → flattened 2D marks tuned for screens and connected-car interfaces (Mercedes 2009+; Porsche 2023 refresh).

### HUMMBL Crosswalk

- **Hood ornament / badge → Agent emblem:** a small, distinctive mark identifying the agent's "marque" (its builder/fleet family). Like Ferrari's horse or Porsche's crest, it should be recognizable at a glance and carry provenance. Protect it as a brand asset.
- **Logotype → Agent wordmark:** the agent's name/typeset identity. Follow the trend: clean, modern sans for utility agents; heraldic/crest for heritage/flagship agents. The Le Mans wordmark (clean sans + emblem) is a good template for mission/event branding.
- **Racing number typography → Agent instance ID rendering:** adopt the regulatory spec as a *design spec* — instance IDs rendered in a defined typeface (e.g., Helvetica Neue Condensed Bold or a "LeMans" rounded style), high contrast, on a defined background, with a roundel convention. This makes instance IDs legible and consistent across the fleet.
- **Badge flattening trend → Agent emblem for screen/UI contexts:** design emblems that work in 2D/flat form for dashboards and logs, with an optional 3D/heraldic variant for showcase contexts.
- **Provenance encoding:** like the Prancing Horse (Baracca → Ferrari) or the Mercedes star (land/water/air), an agent emblem can encode *origin and ambition* — what lineage it comes from and what domains it's built for.

---

## 9. HUMMBL Garage Crosswalk

### Overview

This section consolidates the mapping between automotive concepts and the HUMMBL Garage system. The Garage treats an agent as a car with four primary components — **chassis (runtime), engine (model), wheels (skills), paint (livery)** — plus a classification system (PI/tier) and an operator surface (cockpit/dashboard).

### The Core Mapping

| Automotive Concept | HUMMBL Garage Component | What It Governs |
|---|---|---|
| Chassis / form language / DLO | **Chassis (runtime)** | Runtime architecture, form language, observability surface (DLO), lifecycle |
| Engine / displacement / turbo correction | **Engine (model)** | Model selection, parameter count (displacement), capability, power |
| Wheels / tires / suspension / brakes | **Wheels (skills)** | Skill/tool set, grip (reliability), suspension (error recovery), braking (safety/limits) |
| Paint / livery / finish | **Paint (livery)** | Visual identity, branding, finish type (solid/metallic/pearl/candy/matte/shift), paint codes |
| Performance Index (PI) / Performance Points (PP) | **Agent Performance Index (API)** | Composite capability score (100–999), built from sub-scores |
| Class system (D/C/B/A/S1/S2/R; N/Gr) | **Agent Tier** | Mission eligibility gating; class-cap tuning |
| Homologation groups (N/A/B/C) | **Agent certification families** | Production-standard certification; Group B = high-variance specialist |
| Rally Pyramid (Rally1–5) | **Agent tier ladder** | Numbered progression from introductory to elite |
| Livery presets (Martini/Gulf/JPS/Rothmans/Marlboro/Castrol) | **Named livery presets** | Documented, reproducible branding schemes |
| Racing number typography | **Instance ID rendering** | Typeface, stroke, contrast, roundel convention |
| Cockpit / dashboard / HUD / manettino | **Operator dashboard / observability** | Information density, personalization, mode dial, HUD mode |
| BoP (Balance of Performance) | **Agent balancing for multi-agent missions** | Weight/power/aero adjustments for fair bracketing |
| Upgrade priority (tires→wheels→brakes→suspension→engine→aero) | **Upgrade priority order** | Context → tools → safety → runtime → model → observability |
| Tuning sliders (spring/damping/camber/gearing/aero) | **Agent tuning parameters** | Temperature, top-p, max tokens, tool budget, retry, context retention |
| Build archetypes (JDM/Muscle/Lowrider/Donk/Stance/Euro/Restomod) | **Agent build philosophies** | Coherent component-combination strategies |

### Specific, Actionable Crosswalks

1. **PI computation:** Adopt Forza's 6-rating model. Score each agent 0–10 on: (a) reasoning speed, (b) tool-use accuracy (handling), (c) context/launch (acceleration), (d) latency/launch, (e) safety/braking, (f) composite. Combine into a 100–999 API. Divide into tiers D/C/B/A/S1/S2/R.
2. **Class-cap tuning:** Agents are tuned to sit just under their tier ceiling (e.g., 699 API for A-tier). Missions specify a max tier; over-tier agents are throttled (BoP), not banned.
3. **Homologation manifest:** Every certified agent ships a manifest (homologation form) documenting minimum tested behaviors, reproducible build, and component versions. Certification lapses 5 "generations" after a component is discontinued.
4. **Livery presets library:** Ship named presets (Martini, Gulf, JPS, Rothmans, Marlboro, Castrol) as documented color + typography schemes, each with a paint code. Agents can adopt a preset or define a custom livery with a paint code.
5. **Instance ID spec:** Render agent instance IDs in Helvetica Neue Condensed Bold (or a "LeMans" rounded style), high contrast, on a defined background, with a roundel option — per FIA number regulations adapted to UI.
6. **Cockpit presets:** Offer operator dashboard presets — "Leclerc" (clean, large, immediate), "Vettel" (dense, everything visible), "Tesla" (minimal/HUD-only). Per-operator personalization like F1 wheel software.
7. **Build archetypes as templates:** Ship Garage templates for JDM (balanced, function-first), Muscle (max power, minimal skills), Lowrider (expressive, ritual), Stance (aesthetic-extreme), Restomod (classic chassis + modern engine), etc.
8. **Group B guardrail:** High-variance specialist agents (Group B analog) require enhanced safety/braking components and are subject to tighter rules after incidents — exactly as the FIA tightened after 1986.
9. **Manettino mode dial:** A single, tactile-feeling control for agent operating mode (cautious/balanced/aggressive), borrowed from Ferrari's physical dial pattern.
10. **DLO = observability surface:** The runtime's "daylight opening" defines how much of the agent's interior is visible to operators. A large DLO = transparent/observable; a small DLO = opaque/black-box. Make DLO a configurable property of the chassis.

---

## 10. Synthesis: How Automotive Design Informs the HUMMBL Garage

Automotive design and car culture offer HUMMBL something a generic "agent config" schema cannot: **a century-old vocabulary for talking about configurable machines that have identity, capability, and class.** The car metaphor is not decorative — it is *structurally load-bearing* for the Garage.

**The chassis is the runtime, and form language is its idiom.** Audi's character lines and Genesis's seamless surfaces show that the *same* functional requirements can be expressed in disciplined, creased idioms or fluid, organic ones. A HUMMBL runtime has a form language too — strict-typed and explicit (wedge) or dynamic and inferred (organic). The DLO — the regulated opening through which you see into the greenhouse — is precisely the runtime's observability surface, and it should be a *configurable property*, not an afterthought.

**The engine is the model, and displacement/correction-factor thinking applies.** Just as the FIA classed engines by displacement with turbo correction factors, agents can be sub-classed by parameter count and context window, with "correction factors" for quantization, distillation, or tool-augmentation. The engine is not just "which model" — it's *which model at what displacement under what correction*.

**The wheels are the skills, and grip/suspension/braking map cleanly.** Tires = grip (reliability/accuracy); suspension = error recovery and adaptability; brakes = safety and limits. Forza's upgrade priority (tires first, then wheels, brakes, suspension, engine, aero) is a directly importable priority order for agent component upgrades: invest in context/tools/safety before chasing a bigger model.

**The paint is the livery, and finish type is a first-class property.** Automotive color is not a hex code — it is an optical system (solid/metallic/pearl/candy/matte/shift) with layered behavior. Agent livery should be the same: not just a color, but a *finish type* that defines how the agent's identity behaves under different observation contexts. The named racing livery presets (Martini, Gulf, JPS, Rothmans, Marlboro, Castrol) give the Garage a library of documented, reproducible schemes rather than free-form pickers. Racing number typography gives instance IDs a regulated, legible, consistent rendering.

**PI and class systems solve the matchmaking problem.** Forza's PI (100–999 across D/C/B/A/S1/S2/R) and Gran Turismo's PP/Grades are proven solutions to "how do we match heterogeneous machines into fair events?" HUMMBL's Agent Performance Index and tier system should adopt the same discipline: a composite score from sub-ratings, tiered classes, class-cap tuning, and BoP throttling for over-tier agents. The Group B lesson — that permissive high-performance tiers breed runaway capability and risk, requiring periodic tightening — is a direct governance lesson for high-tier agents.

**The cockpit is the operator surface, and information density is a preference.** F1 steering wheels show that the *same* data can be rendered as a clean, immediate layout (Leclerc) or a dense, everything-visible layout (Vettel) — and that operators should personalize this. The Tesla/HUD thread shows that as autonomy increases, the dashboard can disappear. The Ferrari manettino shows that mode-switching deserves a tactile, unambiguous physical-style control. The Luce shows that analog-feeling, tactile UI on top of digital flexibility is the state of the art.

**Build cultures are build philosophies.** JDM, Muscle, Lowrider, Donk, Stance, Euro, and Restomod are not just aesthetics — they are coherent theories of how to combine chassis, engine, wheels, and paint toward an identity and purpose. They give the Garage *named templates* with philosophies, not just empty configuration slots. A "JDM agent" is function-first and balanced; a "Restomod agent" is a proven classic chassis rebuilt with a modern engine; a "Group B agent" is a high-variance specialist that demands enhanced braking.

**The throughline:** automotive design has spent a century solving exactly the problems HUMMBL's Garage faces — how to classify heterogeneous machines, how to tune them within brackets, how to give them identity, how to expose their state to operators, and how to govern runaway capability. The Garage should borrow not just the metaphor but the *systems*: PI scoring, class ladders, homologation manifests, livery presets with paint codes, regulated instance-ID typography, personalized cockpit presets, and named build-archetype templates. The car metaphor makes the Garage legible to operators; the car *systems* make it rigorous.

---

## 11. Sources

### Automotive Design Language
- Re-Engineering Exterior Design: Generation of Cars By Means of a Formal Graph-Based Engineering Design Language — https://www.designsociety.org/download-publication/25393/Re-Engineering+Exterior+Design%3A+Generation+of+Cars+By+Means+of+a+Formal+Graph-Based+Engineering+Design+Language
- GP22: A Car Styling Dataset for Automotive Designers (CVPR 2022) — https://openaccess.thecvf.com/content/CVPR2022W/CVFAD/papers/Lee_GP22_A_Car_Styling_Dataset_for_Automotive_Designers_CVPRW_2022_paper.pdf
- Design characterization and automatic identification of character lines in automotive field (University of Bologna) — https://cris.unibo.it/handle/11585/300518
- Automotive design terminology — https://en-academic.com/dic.nsf/enwiki/1437101
- NHTSA interpretation: daylight opening (FMVSS 104) — https://www.nhtsa.gov/interpretations/24780drn
- Genesis GV60 design story — https://www.conceptcarz.com/a43253/genesis-gv60-design-story.aspx

### Car Customization Culture
- Ryvve: JDM vs Euro vs Muscle — https://www.ryvve.app/blog/jdm-vs-euro-car-culture
- DriveContact: Car Modification Types — https://drivecontact.us/media-blog/car-modification-types/
- Unusual Auto: Automotive Subcultures Around the World — https://unusual-auto.com/automotive-subcultures-around-the-world-jdm-euro-and-more/
- Kelunwheels: From VIP to DUB — Global Custom Wheel Cultures — https://www.kelunwheels.com/industry-news/from-vip-to-dub-a-guide-to-global-custom-wheel-cultures-and-styles/
- Did You Know Cars: Evolution of Car Tuning Subcultures — https://didyouknowcars.com/the-evolution-of-car-tuning-subcultures-across-the-globe/

### Restomod / Singer
- Wanted Online: Reimagining the Porsche 911 (Singer at Goodwood) — https://www.wantedonline.co.za/vehicles/2026-03-05-reimagining-the-tune-of-the-porsche-911/
- The Globe and Mail: Singer Porsche appeal — https://www.theglobeandmail.com/drive/mobility/article-understanding-the-appeal-of-a-new-old-porsche-with-a-3-million-price/
- Popular Science: Singer Vehicle Design — https://www.popsci.com/technology/singer-vehicle-design-porsche-911/
- Singer Vehicle Design: Classic Services — https://singervehicledesign.com/singer-in-the-world/classic-services/

### Racing Liveries
- Dyler: How F1 Cars Began Being Painted in JPS, Gulf Oil, etc. — https://dyler.com/blog/343/how-f1-cars-began-being-painted-in-john-player-special-gulf-oil-and-other-legendary-colours
- Silodrome: Martini Racing Livery History — https://silodrome.com/martini-racing-livery-history/
- Silodrome: Rothmans Racing Livery History — https://silodrome.com/rothmans-racing-livery-history/
- Wikipedia: Martini Racing — https://en.wikipedia.org/wiki/Martini_Racing
- Hagerty: John Player Special / Black Gold — https://www.hagerty.com/media/automotive-history/everything-john-player-touches-turns-to-black-gold/
- Wikipedia: Formula One sponsorship liveries — https://en.m.wikipedia.org/wiki/Formula_One_sponsorship_liveries
- F1 Colours: McLaren — https://f1colours.sebpatrick.co.uk/teams/mclaren/
- Formula1.com: McLaren liveries through the years — https://www.formula1.com/en/latest/article/mclaren-liveries-through-the-years.3M1dkzZe78TyKvRN0ZAsht
- Motor Sport Magazine: End of the Marlboro money — https://www.motorsportmagazine.com/articles/single-seaters/f1/up-in-smoke-end-of-the-marlboro-money-that-lit-up-f1/
- Atelier Eau Rouge: The iconic Marlboro livery — https://ateliereaurouge.com/marlboro-livery/
- Honda Global: Castrol as WTCC title sponsor (2013) — https://global.honda/en/newsroom/worldnews/2013/c130320WTCC.html
- TouringCarTimes: Honda unveils new Castrol livery — https://www.touringcartimes.com/2013/03/20/honda-unveils-new-castrol-livery/

### Forza / Gran Turismo
- Forza Horizon Car: Tuning & PI Class — https://www.forzahorizoncar.com/en/wiki/guides/tuning.html
- Forza Horizon Hub: PI classes — https://forzahorizonhub.com/tools/pi-classes
- FH6 Wiki: How PI Works — https://fh6wiki.com/guides/pi-performance-index-guide
- Apex Tune Hub: PI Class Upgrade Planning — https://apextunehub.com/games/forza-horizon-6/guides/pi-class-upgrade-planning-guide
- EZG: Forza Horizon 6 Car Tuning Guide — https://www.ezg.com/blog/forza-horizon-6-car-tuning-guide-tires-pi-weight-reduction-exhaust
- IGN: Gran Turismo Sport — Car Grades — https://www.ign.com/wikis/gran-turismo-sport/Car_Grades
- IGN: Gran Turismo Sport — Basic Tuning Definitions — https://www.ign.com/wikis/gran-turismo-sport/Basic_Tuning_Definitions
- IGN: Gran Turismo Sport — Power Tuning — https://www.ign.com/wikis/gran-turismo-sport/Power_Tuning
- Gran Turismo Wiki: Performance Points — https://gran-turismo.fandom.com/wiki/Performance_Points

### Automotive Color Systems
- Sailifilm: Pigment vs Metallic vs Pearl Car Wrap Film — https://sailifilm.com/blogs/blog/pigment-vs-metallic-vs-pearl-how-color-is-built-into-a-wrap-film
- The Candy Shop: Tri-Stage Paint Jobs Guide — https://thecandeshop.com/tri-stage-paint-job-guide-pearl-candy-chameleon/
- Dupli-Color: SHIFT Color Shifting Paint — https://www.duplicolor.com/en/products/metallic-and-effects/dupli-color-shift-color-shifting-paint
- DNA Custom Paints: Color-Shift Pearls — https://www.dna-paints.com/shop/basecoats/color-shift-pearls-2/
- Accio: Candy Paint vs Pearl (2026) — https://www.accio.com/business/candy-paint-vs-pearl

### Car Classification Systems
- FIA Historic Database: Appendix J (1982) — https://historicdb.fia.com/sites/default/files/regulations/1439540890/appendix_j_1982.pdf
- Wikipedia: Rally Pyramid — https://en.wikipedia.org/wiki/Rally_Pyramid
- FIA: Appendix J Article 251 (2021) — https://www.fia.com/sites/default/files/251_2021_wmsc_2021.07.08_corrected_2021.08.09.pdf
- Wikipedia: Group B — https://en.wikipedia.org/wiki/Group_B
- Wikipedia: FIA Group A — https://en.wikipedia.org/wiki/FIA_Group_A
- FIA: 24 Hours of Le Mans 2026 Race Classification — https://www.fia.com/events/world-endurance-championship/season-2026/24-hours-le-mans/race-classification
- Crash.net: 2026 24 Hours of Le Mans Full Results — https://www.crash.net/le-mans/news/1098853/1/2026-24-hours-le-mans-full-results-all-classes
- Porsche Racing: Which classes compete at Le Mans — https://racing.porsche.com/articles/which-classes-compete-at-the-24-hours-of-le-mans
- FIA WEC: 24 Hours of Le Mans 2026 summary — https://www.fiawec.com/en/race/summary/4951

### Dashboard / Cockpit Design
- Motorsport.com: Leclerc steering wheel software change — https://au.motorsport.com/f1/news/how-charles-leclerc-has-changed-his-steering-wheel-software-for-the-first-time-since-joining-ferrari/10837404/
- Autosport: Ferrari Mercedes-inspired steering wheel for Hamilton — https://www.autosport.com/f1/news/f1-ferrari-new-mercedes-inspired-software-on-hamiltons-steering-wheel/10708671/
- The Drive: Electric Ferrari Luce Interior — https://www.thedrive.com/news/electric-ferrari-luces-interior-revealed-when-apple-meets-ferrari
- Teslarati: Tesla Model 3 HUD — https://www.teslarati.com/deep-look-tesla-model-3-hud-may-just-work/
- Car Design Research: Ferrari Luce analog functionality — https://cardesignresearch.substack.com/p/how-a-new-ferrari-is-showing-us-that

### Automotive Typography
- Porsche: The history behind the Porsche logo — https://www.porsche.com/stories/design/the-history-behind-the-porsche-logo/
- MotorTrend: Lamborghini Logo and Badge History — https://www.motortrend.com/features/lamborghini-logo
- Made Good Designs: Mercedes-Benz Brand Guidelines — https://madegooddesigns.com/mercedes-benz-brand-guidelines/
- Cambridge University Press: Ferrari and the Prancing Horse (1923–1947) — https://doi.org/10.1017/eso.2021.22
- Porsche Newsroom: Modernised Porsche crest — https://newsroom.porsche.com/en_PME/2023/company/porsche-modernised-crest-evolution-of-an-icon-32504.html
- Made Good Designs: What Font Does Le Mans Use? — https://madegooddesigns.com/le-mans-font/
- TenTenths Forum: Rounded race numbers font — https://tentenths.com/forum/showthread.php?t=123942
- Racecraft Graphics: Vinyl Roundel Number Decals — https://racecraftgraphics.com/shop/race-numbers/vinyl-roundel-number-decals-with-border/
- GT40s: Gulf 1075 decal details — https://www.gt40s.com/threads/gulf-1075-decal-details.58289/
- OverTake.gg: FIA WEC & Le Mans Number Plates — https://www.overtake.gg/downloads/fia-wec-le-mans-number-plates.33198/
