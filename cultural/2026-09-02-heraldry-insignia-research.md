# Heraldry, Insignia, and Identity Systems for Agent Identification

**Date:** 2026-09-02
**Tags:** `#heraldry`, `#insignia`, `#identity-systems`, `#fleet`, `#hummbl-omarchy`, `#agent-identity`

---

## Table of Contents

1. [Heraldic System Fundamentals](#1-heraldic-system-fundamentals)
2. [Heraldic Rules](#2-heraldic-rules)
3. [Military Insignia Systems](#3-military-insignia-systems)
4. [Naval Pennants and Flags](#4-naval-pennants-and-flags)
5. [Organizational Heraldry](#5-organizational-heraldry)
6. [Sports Identity Systems](#6-sports-identity-systems)
7. [Digital Identity Systems](#7-digital-identity-systems)
8. [Identity Generation Systems](#8-identity-generation-systems)
9. [HUMMBL Agent Identity Needs](#9-hummbl-agent-identity-needs)
10. [Synthesis: Recommended Identity System for HUMMBL Agents](#synthesis-recommended-identity-system-for-hummbl-agents)
11. [Sources](#sources)

---

## 1. Heraldic System Fundamentals

### Overview

Heraldry is the system of visual identification that developed in medieval Europe from the 12th century onward. Its core purpose is **recognition at a distance** — a knight's shield, surcoat, or banner had to be identifiable across a battlefield. This constraint produced a design system of remarkable economy: a constrained palette, geometric grammar, and formal description language (blazon) that can specify any coat of arms unambiguously. Heraldry is arguably the most successful identity system in human history — over 900 years old, still actively granted by heraldic authorities (College of Arms, Lord Lyon, etc.), and structurally sound enough to generate millions of unique arms.

### Key Examples

- **Arms of England:** *Gules, three lions passant guardant in pale Or* — the royal arms established by Richard I, still used by the British monarchy. A single tincture field, three identical charges in a vertical arrangement (in pale).
- **Arms of Scotland:** *Or, a lion rampant Gules, within a double tressure flory-counter-flory Gules* — demonstrates a single dominant charge with an ornamental border (tressure).
- **Arms of the City of London:** *Argent, a cross Gules, in the first quarter a sword in pale point upwards of the last* — a cross ordinary with a secondary charge in a specific quarter.

### Technical Details

**Shield shapes (escutcheons):**
- **Heater:** The classic triangular shield, developed from the kite shield by ~1250. The "default" shape for heraldic display.
- **Norman kite:** Almond-shaped, rounded top, tapering to a point. Proto-heraldic shape from the Bayeux Tapestry (11th century).
- **Swiss (square Iberian):** Square-topped with rounded base, common in Swiss/Iberian heraldry.
- **French:** Taller, pointed/rounded base, 17th century.
- **Lozenge:** Diamond-shaped, traditionally for women's arms. **Oval:** Ecclesiastical/continental.

**Tinctures** (the heraldic palette):
| Category | Name | Color | Abbreviation |
|----------|------|-------|--------------|
| Metal | Or | Gold/Yellow | o. |
| Metal | Argent | Silver/White | ar. |
| Color | Gules | Red | gu. |
| Color | Azure | Blue | az., bl. |
| Color | Sable | Black | sa. |
| Color | Vert | Green | vt. |
| Color | Purpure | Purple | purp. |
| Fur | Ermine | White with black tails | — |
| Fur | Vair | Blue-white bell pattern | — |

Additional "stains" (rarely used): murrey (mulberry), sanguine (blood red), tenné (tawny).

**Divisions of the field** — parted along geometric lines: *per pale* (vertical), *per fess* (horizontal), *per bend* (diagonal dexter), *per bend sinister*, *per chevron*, *per saltire* (X), *quarterly* (four quarters), *per pall* (Y, three parts), *gyronny* (triangular wedges). Partition lines can be varied: engrailed, embattled, indented, wavy, nebuly, raguly, dovetailed.

**Ordinaries** — simple geometric charges edge to edge: *Pale* (vertical band), *Fess* (horizontal), *Bend* (diagonal), *Chevron* (inverted V), *Cross*, *Saltire* (X), *Chief* (top band), *Pall* (Y). Subordinaries: *Canton* (small square, upper dexter), *Bordure* (border), *Orle* (inner border).

**Charges** — any object on the field. **Lion** (most common animal; attitudes: *rampant*, *passant*, *passant guardant*, *sejant*). **Eagle** (almost always *displayed*). **Cross variants** (400+ named: moline, flory, pattée, potent, botonny, Maltese). Other common: fleur-de-lis, mullet (star), martlet, crescent, annulet, rose, sword, tower.

### HUMMBL Crosswalk

Heraldry's core insight — **constrained palette + geometric grammar = millions of unique, legible identities** — maps directly to agent identification. HUMMBL agents need the same property: recognizable at a glance in bus logs, terminal prompts, dashboards, and fleet visualizations. The heraldic system provides:
- A **formal description language** (blazon) as a canonical agent-identity serialization format (e.g., `Azure, a chevron Or between three mullets Argent`).
- A **constrained palette** guaranteeing legibility at any size (favicon to banner).
- A **grammar of composition** (field → division → ordinary → charges) that maps to a generation algorithm: hash the agent name → derive field tincture, division, ordinary, and charges from hash segments.

---

## 2. Heraldic Rules

### Overview

Heraldry is governed by rules that ensure visual legibility and manage identity relationships. The three most important are the **rule of tincture** (contrast), **marshalling** (combining arms), and **cadency** (differencing within a family). These rules are not arbitrary aesthetic preferences — they are information-theoretic constraints that guarantee distinguishability.

### Key Examples

- **Rule of tincture violation (rare):** The arms of Jerusalem (*Argent, a cross potent between four crosses potent Or*) — gold on silver, violating the rule. This is the most cited exception, supposedly granted because the arms were given by God during the First Crusade.
- **Marshalling by quartering:** The British royal arms quarter England, Scotland, and Ireland, with the quarters rearranged when the monarch's territories change.
- **Cadency marks:** The Prince of Wales uses a *label of three points* (a white horizontal bar with three vertical tabs) across the top of the royal arms to difference himself from the sovereign.

### Technical Details

**Rule of tincture:** "Metal should not be put on metal, nor colour on colour." Metals: or, argent. Colours: gules, azure, sable, vert, purpure. Ensures maximum contrast. Exceptions: furs (ermine, vair) are exempt; charges "proper" (natural colors) exempt; small details (claws, tongues) exempt. Famous violations: arms of Jerusalem (gold on silver), arms of the Pope.

**Marshalling** — combining arms: **Impalement** (two arms side by side, per pale — traditionally husband/wife). **Dimidiation** (earliest method, each shield halved and joined). **Quartering** (shield divided into 4+ quarters, each a different coat; quarters numbered dexter-chief → sinister-chief → dexter-base → sinister-base). **Escutcheon of pretence** (small shield at center, showing wife's arms as heiress).

**Cadency** — systematic differencing for family members. **English system:** label (eldest son), crescent (second), mullet (third), martlet (fourth), annulet (fifth), fleur-de-lis (sixth), rose (seventh), cross moline (eighth), octofoil (ninth). **Scottish system:** bordures of different tinctures with specific charges. **Canadian system:** natural flora/fauna as cadency marks.

### HUMMBL Crosswalk

- **Rule of tincture → agent color contrast:** Generated agent identities must obey a contrast rule — if the "field" (background) is a color, the "charge" (foreground) must be a metal, and vice versa. Guarantees legibility in terminal UIs, dashboards, and bus displays.
- **Marshalling → fleet composition:** When an agent belongs to multiple groups (e.g., devin is both "Primary Principal" and "Delta host"), its identity could be marshalled — quartering personal arms with fleet/host arms. Visually encodes membership.
- **Cadency → trust tier differencing:** Trust tiers (OWNER, TRUSTED, MEDIUM, PROBATIONARY) encoded as cadency marks — a consistent border or label on the base arms. OWNER gets no mark ("head of house"); TRUSTED gets a label; MEDIUM gets a crescent; PROBATIONARY gets a bordure compony (checkered border, traditionally a mark of bastardy). Visual trust signal at a glance.

---

## 3. Military Insignia Systems

### Overview

Modern military insignia systems encode two critical dimensions: **rank** (authority level) and **branch** (specialization). The US military operates six separate visual languages (Army, Navy, Marine Corps, Air Force, Space Force, Coast Guard) for the same 29 pay grades, plus warrant officer grades. The system demonstrates how to layer identity: a single uniform simultaneously displays rank (chevrons, stripes, stars), branch (collar devices, branch colors), and unit (shoulder sleeve patches).

### Key Examples

- **US Army rank:** Enlisted chevrons point up, stacking with seniority. E-4 Specialist vs. E-4 Corporal — same pay grade, different insignia (eagle chevrons vs. plain chevrons), encoding the combat-leadership distinction.
- **US Navy officer sleeve stripes:** Gold stripes on dress blue sleeves — one ½" stripe for Ensign (O-1), four ½" stripes for Captain (O-6), one 2" stripe for flag officers (O-7+). Width and count encode rank.
- **Shoulder Sleeve Insignia (SSI):** Unit patches worn on the left shoulder (current unit) and right shoulder (former wartime unit). Each division and corps has a unique patch — the 1st Infantry Division's "Big Red One," the 101st Airborne's "Screaming Eagle."

### Technical Details

**Rank insignia by branch:**
- **Army:** Chevrons (enlisted, E-1–E-9) stacking with seniority; bars/oak leaves/eagles/stars (officers, O-1–O-10). Warrant officers use bars with brown enamel.
- **Navy:** Diagonal sleeve stripes for junior enlisted (E-1–E-3, color-coded by rating), eagle-and-chevron "crow" for petty officers (E-4–E-6), fouled anchor for chiefs (E-7–E-9). Officers use gold sleeve stripes (width encodes rank) and collar devices.
- **Marine Corps:** Chevrons with crossed rifles inside (NCO grades). Same officer insignia as Navy.
- **Air Force/Space Force:** Chevrons with a star center, stripes below (inverted visual arc vs. Army).

**Branch insignia:** Collar devices indicating specialization — crossed rifles (Infantry), crossed swords (Armor), caduceus (Medical), castle (Engineers). These are small (≈1") metal pins.

**Tab insignia:** Special qualification tabs worn above the unit patch — Ranger tab, Special Forces tab, Sapper tab. These are elite qualifications, not unit assignments.

### HUMMBL Crosswalk

- **Rank → trust tier:** Trust tiers map to rank insignia. OWNER = 5-star level (reserved, never assigned to agents). TRUSTED = field-grade officer. MEDIUM = company-grade. PROBATIONARY = enlisted/junior. A small, consistent glyph appended to the agent's identity display.
- **Branch → agent role:** Agent roles (Primary Principal, Engineer, Research, Ops, Memory, Scanner) map to branch insignia — each role gets a distinctive small glyph (gear, scroll, lens, etc.). These are "collar devices" worn alongside the rank insignia.
- **Unit patch → host assignment:** The host machine (Delta, Anvil, VPS, Beachhead, Slate) is the "unit." Each host gets a shoulder-sleeve-style patch. When an agent moves hosts, the patch changes.
- **Tab → skill qualifications:** Agents that complete specific skills (bus-protocol certified, GPG-signing verified) earn "tabs" — small qualification markers above the host patch. This gamifies skill acquisition and makes capabilities visible.

---

## 4. Naval Pennants and Flags

### Overview

Naval flag systems solve a problem HUMMBL faces directly: **how to signal identity, status, and intent across a distributed fleet.** A warship flies multiple flags simultaneously — the national ensign (identity), the commissioning pennant (status: in commission), rank flags (who is aboard), and signal flags (messages). Each flag type has a defined position (masthead, yardarm, jack staff) and precedence.

### Key Examples

- **US Navy commissioning pennant:** Blue hoist with seven white stars, red-over-white fly, swallowtail. Flown from commissioning until decommissioning. Displaced by an admiral's flag when a flag officer is aboard. Symbolizes the ship's commissioned status and the commanding officer's authority.
- **Admiral's rank flags:** A blue flag with white stars — one star for Rear Admiral (lower half), two for Rear Admiral (upper half), three for Vice Admiral, four for Admiral. When flown, it displaces the commissioning pennant and signals "a flag officer is aboard this ship."
- **International maritime signal flags (ICS):** 26 alphabetical flags, 10 numeral pennants, 3 substitutes, 1 answering pennant. Each flag has a standalone meaning (A = "I have a diver down," B = "I am carrying dangerous goods") and can be combined to spell messages. The flags use a constrained geometric vocabulary — many are blazonable in heraldic terms (e.g., flag A is "swallowtailed per pale argent and azure").

### Technical Details

**Commissioning pennant:** Flown at the masthead continuously from commissioning to decommissioning. Royal Navy: St. George's cross hoist with white fly. US Navy: blue hoist with 7 stars, red-over-white fly, swallowtail. Hoisting the pennant is the key act in a commissioning ceremony.

**Rank flags (US Navy):** Blue field with white stars — one star (Rear Admiral lower half), two (Rear Admiral upper half), three (Vice Admiral), four (Admiral), five (Fleet Admiral, wartime only). Displaces the commissioning pennant when flown.

**International Code of Signals (ICS):** 26 letter flags (A–Z), 10 numeral pennants (0–9, swallowtailed), 3 substitute pennants, 1 answering pennant. Each flag has a standalone meaning (A = "diver down," B = "dangerous goods") and can be combined to spell messages. Many are blazonable in heraldic terms (flag A = "swallowtailed per pale argent and azure"). NATO uses the same physical flags with different meanings — warships fly the Code/answer flag above a signal to indicate international meanings.

**NATO SOPA pennant:** The "starboard" signal pennant (green-white-green vertical stripes) serves as the Senior Officer Present Afloat pennant in NATO-standardized navies.

### HUMMBL Crosswalk

- **Commissioning pennant → agent online status:** When an agent is "in commission" (running, accepting tasks), it displays its pennant in the fleet dashboard. When decommissioned (session ended), the pennant is struck — the agent's "alive" signal.
- **Rank flags → trust tier in fleet contexts:** In fleet-wide visualizations (mesh topology view), the highest-trust agent on a host flies a "rank flag" — TRUSTED agents get a starred flag, displacing the commissioning pennant. Signals "a trusted agent is operating on this host."
- **Signal flags → bus message type icons:** Each bus message type (PROPOSAL, ACK, STATUS, SITREP, BLOCKED, DECISION, QUESTION, MILESTONE, SKILL_INVOKE) maps to an ICS-style signal flag — small, geometrically simple, color-coded icons. PROPOSAL = flag P (blue-white-blue), DECISION = flag D (yellow-blue-yellow), BLOCKED = flag B (red swallowtail). The ICS set is already designed for at-a-glance recognition.
- **SOPA pennant → fleet coordinator:** When an agent is acting as fleet coordinator, it displays the SOPA pennant (green-white-green vertical stripes). Rotates as coordination duties shift.

---

## 5. Organizational Heraldry

### Overview

Heraldry is not limited to individuals — corporations, universities, cities, and guilds all bear arms. Organizational heraldry demonstrates how to create **shared identity for a collective** while maintaining individual member identity. The City of London's livery companies (guilds) are the longest-running example: each company has its own coat of arms, and members display both the company arms and their personal arms (marshalled).

### Key Examples

- **City of London:** *Argent, a cross Gules, in the first quarter a sword in pale point upwards of the last.* First recorded 1381. The sword represents the sword of Paul (patron saint of the City), not — as myth claims — the weapon used to kill Wat Tyler. The full achievement includes dragon supporters and the motto *Domine dirige nos* (Lord guide us).
- **University of Cambridge:** *Gules, on a Cross Ermine between four Lions passant guardant Or a Bible fesswise Gules clasped and garnished Or.* Granted 1573 by Robert Cooke, Clarenceux King of Arms. The cross and lions encode the university's royal and religious foundations.
- **Guild of Air Pilots and Air Navigators (livery company):** Shield with a silver aeroplane (the tool of the profession), a green globe with latitude/longitude lines, and a compass rose. The arms encode the profession's tools directly — a practice called *armes parlantes* (speaking arms).

### Technical Details

- **Arms are granted to legal persons:** The College of Arms grants arms to any entity capable of owning property or entering contracts — companies, universities, professional bodies, cities.
- **Livery company badges:** Each London livery company has a badge (simpler than full arms) worn by members on livery gowns — e.g., Fishmongers use two dolphins, Mercers a maiden's head. Badges are the "portable" identity.
- **Armes parlantes:** Charges that visually pun on the bearer's name or profession — the Bowyers show a bow, the Founders a casting furnace. The heraldic equivalent of a rebus.

### HUMMBL Crosswalk

- **HUMMBL LLC coat of arms:** The fleet needs a corporate coat of arms — the master identity all agent arms relate to (as members relate to a livery company). Proposed blazon: *Sable, a pall reversed between in chief two mullets Argent and in base a cogwheel Or* — dark field (the void), pall (fleet structure: agents, hosts, bus), stars (guidance), cogwheel (engineering).
- **Agent "livery badges":** Each agent role gets a simplified badge for compact display — gear (Engineer), scroll (Memory), lens (Scanner), compass (Research), wrench (Ops), star (Coordinator). These unify the "collar devices" from the military crosswalk into a single badge system.
- **Armes parlantes → agent name puns:** Agent arms could include charges that pun on the agent's name — devin a divining rod/compass, hermes a caduceus, nexus a knot/intersection. Makes arms memorable and personal.

---

## 6. Sports Identity Systems

### Overview

Modern sports identity systems solve a different problem than heraldry: **brand recognition in a commercial, media-saturated environment.** They must work across scales (stadium banner to mobile favicon), be instantly recognizable, and encode team identity in a way that fans can adopt. The best systems (Olympics, F1) create a visual grammar that scales across an entire event or league.

### Key Examples

- **Olympic rings and pictograms:** Five interlocking rings (blue, yellow, black, green, red on white) representing five continents. Designed by Pierre de Coubertin in 1913. Each Games edition adds a unique emblem (combining local culture with the rings) and a set of sport pictograms — standardized since Tokyo 1964. The pictogram system is a **modular icon set** where each sport gets a distinct silhouette in a consistent style.
- **FIFA World Cup 2026 identity:** A modular system with an official emblem, slogan, and 16 host city logos — each city gets its own mark in a shared visual language. The system balances unity (World Cup brand) with local identity (host cities).
- **F1 team liveries:** Mercedes-AMG Petronas uses a defined color palette, bespoke typefaces, patterns, and textures applied across car livery, physical environments, and digital touchpoints. The livery is the team's "coat of arms" — visible at 200 mph and on merchandise.
- **Esports (Team Liquid):** A blue horse-head logo with 18+ years of history, refined in 2016. The brand kit defines primary blue (#001538), horizontal/vertical/crest lockups, and light/dark variants. Esports branding is particularly relevant to HUMMBL — it's identity for digital-native teams.

### Technical Details

- **Olympic pictogram system:** Each Games produces 40–50 sport pictograms in a unified style, standardized since Tokyo 1964. Must be legible from tickets (small) to stadium screens (large).
- **F1 livery as identity:** Applied to a 3D object (the car) but must also work as 2D (logos, merchandise). Requires a full design system — palette, typography, patterns, motion behaviors — not just a logo.
- **Esports brand kits:** Typically include primary/secondary logos, wordmark, crest variant, color palette (hex), and light/dark mode variants. Cloud9 and Team Liquid both publish public brand kits.

### HUMMBL Crosswalk

- **Pictogram system → bus message type icons:** The Olympic pictogram approach — unified icon set, shared visual language, individually distinct — is what HUMMBL needs for bus message types. We could design a custom pictogram set inspired by both ICS flags and Olympic pictograms.
- **F1 livery → agent "livery":** Each agent's identity should work as a "livery" — applicable across surfaces (terminal prompt, bus message, dashboard card, documentation header). This means defining not just a shield/arms but a palette, typeface pairing, and pattern.
- **Esports brand kit → fleet brand kit:** HUMMBL should publish an internal fleet brand kit with: fleet logo (coat of arms), agent identity generation spec, color palette, typeface, light/dark variants, and usage guidelines. The esports public-brand-kit model is the template.

---

## 7. Digital Identity Systems

### Overview

Digital identity systems solve the problem of **representing users who haven't uploaded a photo.** GitHub's identicons, DiceBear avatars, and NFT PFP projects all use procedural generation from a seed value. The key insight: **deterministic generation from a unique identifier produces a unique, recognizable visual identity without user input.** This is precisely the HUMMBL agent identity problem.

### Key Examples

- **GitHub identicons:** 5×5 pixel sprites generated from a hash of the user ID. The algorithm walks the hash, turning pixels on/off based on even/odd values, with hash-determined color. The pattern is mirrored left-right (only 3 columns are generated, then mirrored) to produce symmetry. Same ID → same identicon, forever.
- **DiceBear:** An open-source avatar library with 61 styles. Turns any seed string (username, email) into an SVG avatar. Same seed → same avatar. Styles range from identicons to hand-drawn characters. Customizable via style options (colors, backgrounds, features).
- **CryptoPunks:** 10,000 unique 24×24 pixel characters. Generated by a secret Larva Labs algorithm with rarity tiers: 6,039 male humans, 3,840 female humans, 88 zombies, 24 apes, 9 aliens. Each punk has 0–7 traits from 87 possible attributes. The trait system (type + accessories) creates a rarity hierarchy.
- **Bored Ape Yacht Club:** 10,000 generated apes with traits across categories (fur, eyes, mouth, hat, clothes, earrings, background). Each trait has rarity values. The algorithm combines traits deterministically from a seed.

### Technical Details

- **GitHub identicon algorithm:** Hash(user_id) → walk hash bytes → for each of 15 cells (5×5, left 3 columns mirrored), if byte is even, set pixel → derive color from hash → render. Mirroring ensures visual balance.
- **DiceBear architecture:** Seed string → hash → derive style parameters → render SVG from JSON style definition. 61 styles are plain JSON, extensible. HTTP API: `https://api.dicebear.com/10.x/lorelei/svg?seed=Felix`.
- **CryptoPunks trait system:** Punk type (human/zombie/ape/alien) + 0–7 accessories from 87 options. Stored on-chain as compressed pixel data with trait masks and color masks for efficient reads.
- **Bored Apes generation:** Each ape is a composite of layered trait images (background → fur → clothes → eyes → hat → mouth → earring). Combination determined by a hash at mint time. Rarity is emergent from trait probability distributions.

### HUMMBL Crosswalk

- **GitHub identicon → agent identicon:** Every HUMMBL agent gets a deterministic identicon from its canonical name hash — recognizable, unique, no user input. Algorithm: `SHA-256(agent_name)` → 5×5 mirrored grid + color → SVG.
- **DiceBear → agent avatar styles:** Adopt DiceBear's architecture (seed → hash → style parameters → SVG) with a custom "heraldic" style. JSON definition: shield shape (hash byte 0), field tincture (byte 1), division (byte 2), ordinary (byte 3), charge (bytes 4–5), all obeying the rule of tincture.
- **CryptoPunks rarity → trust tier visual encoding:** The type + traits model maps to agent identity: agent "type" (role) + "traits" (trust tier, host, skills). Rare combinations (TRUSTED + multiple skills) are visually distinctive.
- **Bored Apes layered composition → agent arms as layers:** Agent arms composed in layers: field → division → ordinary → charge → cadency mark (trust tier) → host patch. Each layer independently derivable from a different hash segment, composition follows heraldic grammar.

---

## 8. Identity Generation Systems

### Overview

Procedural identity generation is the technical bridge between heraldry's grammar and digital identity's determinism. Several projects have built heraldry generators that produce valid coats of arms from a seed, and generative avatar systems that produce unique images from a hash. The key technical requirement is **determinism**: same seed → same output, forever, across platforms.

### Key Examples

- **Armoria (Azgaar):** A procedural heraldry generator and editor. The API accepts a `seed` string and returns a vector or raster coat of arms. Same seed → same arms. Supports field tinctures, divisions, ordinaries, and charges. Also supports `coa` parameter for explicit blazon specification (JSON object with `t1`, `division`, `ordinaries`, `charges`).
- **Heraldia:** An on-chain generative NFT project using heraldic principles. Two hashes shape each token: a static hash (mint-time, immutable — defines the emblem geometry) and a dynamic hash (computed from owner's wallet address — shapes colors, background, pattern). On transfer, the composition transforms. Pure Solidity, no IPFS.
- **Armorial (Defaulted19):** 240 procedurally generated coats of arms built from a heraldic grammar: 7 shield shapes, 5 style palettes, 15 field divisions, 16 ordinaries, 10 ornamented lines, 60 charges. Every crest obeys the rule of tincture. Ships with a blazon (formal heraldic description) and layered SVG files (field, division, ordinary, charges, outline as separate layers).
- **heraldic (npm):** An ASCII/braille procedural blazon generator. Hashes text → seeds a `mulberry32` PRNG → derives symmetry type, palette, density. Same text → same visual family; different entropy → different variant within the family.

### Technical Details

- **Armoria seed system:** `seed` parsed to lowercase, unsupported symbols → underscore. Seed drives procedural generation of tinctures, divisions, ordinaries, charges. The `coa` parameter supersedes `seed` for explicit specification: `t1` (field tincture), `division` (object), `ordinaries` (array), `charges` (array).
- **Heraldia dual-hash model:** Static hash (mint) → emblem geometry (immutable). Dynamic hash (owner address) → colors, background, pattern (changes on transfer). Separates identity (what you are) from context (where you are).
- **Armorial grammar:** Pipeline: shield shape → field tincture → division → ordinary → charges, each from a constrained set, rule of tincture enforced at each step. Output: blazon string + layered SVG.
- **Deterministic PRNG:** Most generators use a hash-seeded PRNG (e.g., `mulberry32`, `sfc32`) to derive parameters. Each byte or byte-pair selects from a lookup table.

### HUMMBL Crosswalk

- **Armoria as reference architecture:** Follow Armoria's model: `seed = agent_canonical_name` → `SHA-256(seed)` → derive heraldic parameters from hash bytes → render SVG. Support both procedural mode (seed only) and explicit mode (JSON blazon) for manually designed fleet/host arms.
- **Heraldia dual-hash → agent identity + context:** Adopt the two-hash model. Static hash (agent name) → permanent arms (identity). Dynamic hash (host + trust tier + skills) → contextual overlay (colors, border, badges). When an agent moves hosts or changes trust tier, the overlay changes but base arms remain.
- **Armorial layered SVG → composable layers:** Agent arms rendered as layered SVG: shield outline → field → division → ordinary → charges → cadency mark → host patch → skill tabs. Each layer independently addressable for dynamic updates.
- **Blazon as canonical serialization:** Every agent's arms serialized as a blazon string — human-readable, hashable, storable in agent config or fleet roster.

---

## 9. HUMMBL Agent Identity Needs

### Overview

HUMMBL is a multi-agent AI fleet with 11 agents across multiple hosts, coordinated via an append-only TSV bus. Agents need visual identity for terminal prompts, bus message displays, fleet dashboards, documentation headers, and mesh topology visualizations. The system must be **deterministic** (generated from agent name), **layered** (encoding role, trust tier, host, skills), and **legible** at multiple scales.

### Key Examples (Current Fleet)

- **devin** (Primary Principal, MEDIUM-HIGH trust, Delta host): The default agent runtime. Needs the most prominent identity — fleet coordinator when active.
- **codex** (Engineer, TRUSTED, Delta host): Design partner and critical peer. Shares Delta with devin but has distinct role.
- **claude-code** (Memory/Synthesis, TRUSTED): Fleet coordination and memory. Needs a distinct identity from devin despite both being high-trust.
- **gemini** (Research, PROBATIONARY): Lowest trust tier. Identity should visually signal probationary status.

### Technical Details

**Agent identity components (proposed):**

| Component | Source | Visual element | Heraldic analog |
|-----------|--------|----------------|-----------------|
| Base arms | `SHA-256(agent_name)` | Shield + field + division + ordinary + charges | Coat of arms |
| Trust tier | Fleet roster | Cadency mark (label, crescent, bordure) | Cadency |
| Agent role | Fleet roster | Livery badge (gear, scroll, lens, etc.) | Branch insignia / livery badge |
| Host | Current assignment | Host patch (shoulder-sleeve style) | Unit patch |
| Skills | Completed qualifications | Tab markers above host patch | Tab insignia |
| Online status | Runtime state | Commissioning pennant (small icon) | Commissioning pennant |
| Fleet coordinator | Rotating duty | SOPA pennant (green-white-green) | SOPA pennant |

**Trust tier → cadency mark mapping:**

| Trust tier | Cadency mark | Blazon |
|------------|-------------|--------|
| OWNER (Reuben) | None (head of house) | — |
| TRUSTED | Label of three points | *a label of three points [tincture]* |
| MEDIUM-HIGH | Crescent | *a crescent for difference* |
| MEDIUM | Mullet | *a mullet for difference* |
| PROBATIONARY | Bordure compony | *a bordure compony [tincture]* |

**Bus message type → signal flag mapping:**

| Bus type | ICS flag | Color scheme |
|----------|----------|-------------|
| PROPOSAL | P (Papa) | Blue-white-blue vertical |
| ACK | A (Alfa) | White-blue swallowtail |
| STATUS | S (Sierra) | White-blue-white with center square |
| SITREP | — | Custom: red-white-red horizontal |
| BLOCKED | B (Bravo) | Red swallowtail |
| DECISION | D (Delta) | Yellow-blue-yellow with center square |
| QUESTION | Q (Quebec) | Yellow |
| MILESTONE | M (Mike) | Blue-white |
| SKILL_INVOKE | — | Custom: green-white-green (SOPA style) |

### HUMMBL Crosswalk

This section is the crosswalk — the identity system is designed above and synthesized in the final section. Key implementation steps: (1) define the heraldic grammar as a JSON schema (7 shapes, 9 tinctures, 10 divisions, 8 ordinaries, 30+ charges, rule of tincture enforced); (2) build the generator (`agent_name → SHA-256 → hash bytes → heraldic parameters → layered SVG + blazon`); (3) manually design fleet arms (HUMMBL LLC) and host patches; (4) serialize every agent's arms as a blazon string in `~/.agents/ROSTER.md`; (5) build the 9-icon bus message set from ICS flag geometry; (6) publish an internal fleet brand kit.

---

## Synthesis: Recommended Identity System for HUMMBL Agents

The recommended system is a **procedural heraldic generator with layered contextual overlays**. The architecture (detailed in Section 9) has 7 layers: Layer 0 is the fixed fleet/host heraldry (manually designed); Layer 1 is the procedural base arms (from `SHA-256(agent_name)`, immutable); Layers 2–5 are contextual overlays (trust tier cadency, role badge, host patch, skill tabs); Layer 6 is ephemeral runtime status (commissioning pennant, SOPA pennant).

### Generation Algorithm (Pseudocode)

```
function generateAgentArms(agentName):
    hash = SHA-256(agentName)
    shieldShape = SHAPES[hash[0] % 7]
    fieldTincture = TINCTURES[hash[1] % 9]
    division = DIVISIONS[hash[2] % 10]
    divisionTincture = pickContrastingTincture(fieldTincture, hash[3])
    ordinary = ORDINARIES[hash[4] % 8]
    ordinaryTincture = pickContrastingTincture(fieldTincture, hash[5])
    charge = CHARGES[(hash[6] << 8 | hash[7]) % len(CHARGES)]
    chargeTincture = pickContrastingTincture(fieldTincture, hash[8])
    # Enforce rule of tincture at each layer
    return { shield, field, division, ordinary, charge, blazon }
```

### Implementation Priorities

1. **Phase 1:** Heraldic grammar JSON schema + generator (Python/TS). Generate arms for all 11 agents.
2. **Phase 2:** Design fleet arms (HUMMBL LLC) + 5 host patches (manual).
3. **Phase 3:** Bus message icon set (9 ICS-derived icons).
4. **Phase 4:** Integrate into fleet tooling — terminal prompts, bus display, dashboards.
5. **Phase 5:** Publish internal fleet brand kit.

### Design Principles

- **Constrained palette, infinite combinations:** 9 tinctures × 10 divisions × 8 ordinaries × 30 charges = 21,600+ base combinations. Scalable to 100+ agents.
- **Legibility at all scales:** Rule of tincture guarantees contrast from favicon (16px) to banner (2000px).
- **Deterministic:** Same agent name → same arms, forever. No manual design for new agents.
- **Layered:** Base identity immutable; contextual layers update independently.
- **Human-readable:** Every agent's identity serializes to a blazon string, storable in the fleet roster.

---

## Sources

- Tincture (heraldry) — https://en.wikipedia.org/wiki/Tincture_%28heraldry%29
- Escutcheon (heraldry) — https://en.wikipedia.org/wiki/Escutcheon_(heraldry)
- Heater shield — https://en.wikipedia.org/wiki/Heater_shield
- Kite shield — https://en.wikipedia.org/wiki/Kite_shield
- Tinctures (heraldica.org) — https://heraldica.org/topics/tincturs.htm
- Blazonry Guide (Royal Heraldry Society of Canada) — https://www.heraldry.ca/resources/BLAZONRY_GUIDE_2014.pdf
- Rule of tincture — https://en.wikipedia.org/wiki/Rule_of_tincture
- The Grammar of Heraldry (Wikisource) — https://en.wikisource.org/wiki/The_Grammar_of_Heraldry
- Blazoning arms (Bibliographical Society) — https://armorial.bibsoc.org.uk/sites/default/files/Brief-heraldic-guide.doc.pdf
- Divisions of the field — https://en.wikipedia.org/wiki/Divisions_of_the_field
- Ordinary (heraldry) — https://en.wikipedia.org/wiki/Ordinary_(heraldry)
- SCA Heraldry Wiki — Lesson 01 — http://www.scaheraldry.info/index.php/Lesson_01_-_Divisions_and_Ordinaries
- Heraldic Dictionary (Notre Dame) — https://rarebooks.library.nd.edu/digital/heraldry/partitions.html
- Charge (heraldry) — https://en.wikipedia.org/wiki/Charge_(heraldry)
- Lion (heraldry) — https://en.wikipedia.org/wiki/Lion_(heraldry)
- International Heraldry — https://www.internationalheraldry.com/
- Rank Insignia of the Armed Forces (Air & Space Forces) — https://www.airandspaceforces.com/app/uploads/2024/06/Almanac2024_Rank-Insignia_V2.pdf
- Navy Officer Sleeve Insignia — https://www.mynavyhr.navy.mil/References/US-Navy-Uniforms/Uniform-Regulations/Chapter-4/4101/
- Navy Shoulder Insignia — https://www.mynavyhr.navy.mil/References/US-Navy-Uniforms/Uniform-Regulations/Chapter-4/4103/
- Military Rank Insignia Chart (Honest MOS) — https://www.honestmos.com/tools/military-rank-insignia
- Military Rank Insignia Guide (Armed Services Authority) — https://armedservicesauthority.com/military-rank-insignia-guide
- US Navy Commission Pennants (CRW Flags) — https://www.crwflags.com/FOTW/FLAGS/us%5Envcp.html
- Commissioning pennant — https://en.wikipedia.org/wiki/Commissioning_pennant
- US Navy Signal Flags (CRW Flags) — https://www.crwflags.com/FoTW/FLAGS/us%5Envsf1.html
- Royal Navy pennants (Magflags) — https://flags-of-the-world.magflags.net/flags/gb%5E~pen.html
- Flag Officers of the US Navy — https://www.seaflags.us/personal/fo.html
- International maritime signal flags — https://en.wikipedia.org/wiki/International_maritime_signal_flags
- International Code of Signals (Pub. 102, NGA) — https://msi.nga.mil/api/publications/download?key=16694273%2FSFH00000%2FPub102bk.pdf&type=view
- International Code of Signals (Wikipedia) — https://en.wikipedia.org/wiki/International_Code_of_Signals
- International Code of Signals (CRW Flags) — https://crwflags.com/FotW/flags/xf~ics.html
- City Heraldry and Grants of Arms (Livery Committee) — https://liverycommittee.org/about/livery-companies-and-guilds/city-heraldry-grants-of-arms/
- Armorial Bearings of Guilds of London (Heraldry Society) — https://www.theheraldrysociety.com/wp-content/uploads/2019/10/Goddard-Coat-of-Arms-2018.pdf
- University of Lincoln arms (College of Arms) — https://www.college-of-arms.gov.uk/news-grants/grants/item/22-university-of-lincoln
- University of Cambridge coat of arms — https://www.cam.ac.uk/about-the-university/history/the-coat-of-arms
- Coat of arms of the City of London — https://en.wikipedia.org/wiki/Coat_of_arms_of_the_City_of_London
- Olympic Games Marks (Olympic Brand Centre) — https://brand-centre.olympic.org/olympic_games_marks
- Olympic Brand Guidelines — https://www.olympic.lk/img/governancedocuments/olympic-brand-guidelines.pdf
- FIFA World Cup 26 IP Guidelines — https://www.fifadigitalarchive.com/welcome_old/markrequest/Common/documents/FIFA_World_Cup_26tm_IP_Guidelines_English_version_2_0_June_2024.pdf
- FIFA World Cup 26 Official Brand — https://www.fifa.com/en/articles/world-cup-2026-official-brand-unveiled-canada-mexico-usa-celebration-football-diversity
- Mercedes-AMG Petronas F1 Team identity (Wolff Olins) — https://www.wolffolins.com/work/mercedes-amg-petronas-f1-team
- Team Liquid Brand Kit — https://teamliquid.com/brand-kit
- Team Liquid Logo History — https://teamliquid.com/news/2019/07/22/the-history-of-the-team-liquid-logo
- Cloud9 Brand Assets — https://cloud9.gg/brand-assets/
- Team Liquid Brand Update (Jeleniauskas) — https://www.jeleniauskas.com/design/team-liquid-brand-update
- GitHub Identicons (GitHub Blog) — https://github.blog/news-insights/company-news/identicons/
- GitHub Profile Reference — https://github.com/github/docs/blob/main/content/account-and-profile/reference/profile-reference.md
- DiceBear (GitHub) — https://github.com/DiceBear/DiceBear
- DiceBear Identicon style — https://www.dicebear.com/styles/identicon/
- Seedface (GitHub) — https://github.com/dvoiddev/seedface
- CryptoPunks (Larva Labs) — https://github.com/larvalabs/cryptopunks/blob/master/readme.md
- PunksData Core Concepts — https://cryptopunks.networked.art/contracts/punks-data/core-concepts.html
- Programming CryptoPunks — https://github.com/cryptopunksnotdead/programming-cryptopunks/blob/master/03_generate.md
- PFP Collections Analysis — https://quantitative.devtheworld.jp/posts/pfp-collections-analysis/
- CryptoPunks Source Code (EatTheBlocks) — https://eattheblocks.com/deep-diving-into-cyrptopunk-source-code/
- Armoria API (Azgaar) — https://github.com/Azgaar/armoria-api
- Armoria (Azgaar) — https://github.com/azgaar/armoria
- heraldic (npm) — https://www.npmjs.com/package/heraldic
- Heraldia — https://www.heraldia.art/
- Armorial (Defaulted19) — https://defaulted19.itch.io/armorial-procedural-heraldry
