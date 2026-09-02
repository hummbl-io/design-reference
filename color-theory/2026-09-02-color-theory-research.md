# Color Theory for HUMMBL Visual Identity

**Date:** 2026-09-02
**Author:** devin (research agent)
**Tags:** `#hummbl` `#fleet` `#color-system` `#visual-identity` `#accessibility` `#terminal` `#design-tokens`

---

## Table of Contents

1. [Color Theory Fundamentals](#1-color-theory-fundamentals)
2. [Color Psychology](#2-color-psychology)
3. [Color Systems for Digital Products](#3-color-systems-for-digital-products)
4. [Dark Mode Color Theory](#4-dark-mode-color-theory)
5. [Terminal Color Systems](#5-terminal-color-systems)
6. [Fleet and Identity Color Systems](#6-fleet-and-identity-color-systems)
7. [Color for Agent Identity](#7-color-for-agent-identity)
8. [Accessible Color Systems](#8-accessible-color-systems)
9. [HUMMBL Color System Needs](#9-hummbl-color-system-needs)
10. [Recommended Color System for HUMMBL](#10-recommended-color-system-for-hummbl)
11. [Sources](#11-sources)

---

## 1. Color Theory Fundamentals

### Overview

Color theory describes how colors relate to each other and how those relationships are perceived. The field rests on three pillars: the color wheel (cyclic hue relationships), the three attributes (hue, saturation, value/chroma), and harmony rules (complementary, analogous, triadic, split-complementary, tetradic). Modern digital color theory extends beyond the traditional RYB painter's wheel into RGB (additive, screens), HSL/HSV (intuitive but non-perceptual), and LCH/OKLCH (perceptually uniform, based on CIELAB).

The critical distinction for UI design is **perceptual uniformity**. HSL lightness is "amount of black or white added to a pure hue" — yellow at 50% HSL lightness appears far brighter than blue at 50%. LCH lightness describes perceived brightness relative to a similarly illuminated white, making colors at the same LCH value appear equally bright. This makes LCH/OKLCH superior for consistent, accessible palettes.

### Key Examples

- **Complementary pair (RYB):** Blue `#2563EB` and Orange `#F97316` — 180° apart on the wheel, maximum visual contrast
- **Analogous trio:** Blue `#2563EB`, Blue-Violet `#7C3AED`, Violet `#9333EA` — 30° apart, harmonious and related
- **Triadic:** Red `#EF4444`, Yellow `#EAB308`, Blue `#3B82F6` — 120° apart, vibrant and balanced
- **HSL vs LCH lightness mismatch:** HSL yellow `hsl(60, 100%, 50%)` = `#FFFF00` (appears very bright); HSL blue `hsl(240, 100%, 50%)` = `#0000FF` (appears much darker) — same HSL lightness, very different perceived brightness. In LCH, equal lightness values produce visually equal brightness.

### Technical Details

- **RGB:** Additive color model, 0–255 per channel. Created in 1996 for sRGB color space on computer monitors. `rgb(37, 99, 235)` = `#2563EB`.
- **HSL:** Cylindrical color space — Hue (0–360°), Saturation (0–100%), Lightness (0–100%). Intuitive but non-perceptual. CSS `hsl()` was the first hue-based color function supported in browsers.
- **LCH/OKLCH:** Lightness (0–100), Chroma (0–~150, theoretically unbounded), Hue (0–360°). Perceptually uniform. CSS `lch()` and `oklch()` are now supported in modern browsers. LCH lightness 0 = black, 100 = white, matching CIELAB's L axis.
- **Color harmony angles:** Complementary = 180°, Triadic = 120°, Split-complementary = 180° ± 30°, Analogous = 30°, Tetradic = 90°.
- **Munsell system (1905):** The original three-attribute model (Hue, Value, Chroma) — still the conceptual basis for modern color notation.

### HUMMBL Crosswalk

HUMMBL's color system should be authored in **OKLCH** (or LCH) for palette generation and converted to hex/HSL for consumption. This ensures that agent identity colors at the same lightness value appear equally bright, that trust-tier colors have consistent perceived weight, and that dark-mode variants are derived by adjusting LCH lightness rather than naively inverting HSL. The harmony rules map directly: fleet-wide accent colors can use a triadic relationship, while agent identity colors use golden-ratio hue spacing (see §7).

---

## 2. Color Psychology

### Overview

Color psychology studies the emotional and cognitive associations humans make with colors. A 2024 systematic review (132 articles, 42,266 participants, 64 countries) confirmed systematic correspondences between color categories and affective dimensions. A 30-nation study (4,598 participants) found universal color-emotion associations (r = .88), modulated by linguistic and geographic proximity. For branding, color is the fastest communication channel — it captures attention and triggers emotional responses before any text is read. But color meanings vary across cultures, which matters for any system with international reach.

### Key Examples

- **Red:** High arousal, empowering. Associated with love, anger, danger, passion. Western: excitement, urgency. East Asian: prosperity, luck, celebration. `#EF4444`
- **Blue:** Positive, low arousal. Associated with calm, trust, competence. Most universally favored color. Western: corporate trust, stability. `#2563EB`
- **Yellow/Orange:** Positive, high arousal. Joy, optimism, warmth, caution. `#EAB308` / `#F97316`
- **Green:** Positive, low arousal. Nature, growth, health, safety. Western: go/permission. `#22C55E`
- **White:** Western: purity, cleanliness, weddings. East Asian (India, China): death, mourning, funerals — adding white to joyful messaging is considered a bad sign.
- **Black:** Western: sophistication, luxury, mourning. High arousal negative associations in the systematic review.

### Technical Details

From the 128-year systematic review:
- **LIGHT colors** → positive emotions; **DARK colors** → negative emotions
- **RED** → empowering, high arousal (both positive and negative)
- **YELLOW/ORANGE** → positive, high arousal
- **BLUE/GREEN/GREEN-BLUE/WHITE** → positive, low arousal
- **PINK** → positive emotions
- **PURPLE** → empowering emotions
- **GREY** → negative, low arousal
- **BLACK** → negative, high arousal

Cultural variation: nation predicted color-emotion associations above and beyond universal patterns. Similarity was greater when nations were linguistically or geographically close. The most critical cross-cultural pitfall is white (celebration in West, mourning in parts of East Asia).

### HUMMBL Crosswalk

HUMMBL's fleet identity should leverage blue/green for trust and stability (low arousal, universally positive), reserve red/orange for high-arousal alerts and critical states, and use yellow for caution/degraded states. Trust tiers map naturally: OWNER → deep blue (authority, trust), TRUSTED → green (safety, permission), MEDIUM → amber/yellow (caution, provisional). Avoid white as a semantic color for positive states if the fleet has any East Asian operator context. The fleet's "hummbl" name suggests humility — muted, lower-saturation tones align with the brand's psychological positioning better than neon-bright colors.

---

## 3. Color Systems for Digital Products

### Overview

Modern digital products use **design tokens** — named, semantic color variables that decouple meaning from raw values. Major systems (Tailwind, Material Design, Apple HIG, Radix UI) converge on: primitive color scales, semantic role tokens (background, text, border, action, feedback), and theme variants (light/dark). Tokens should be **semantic** (what the color means) rather than **primitive** (what the color is), so themes can swap values without changing component code.

### Key Examples

- **Tailwind CSS:** 11-step scale (50, 100, 200, ... 950) per color. Example: `blue-600` = `#2563EB`, `blue-100` = `#DBEAFE`, `blue-900` = `#1E3A8A`. Semantic usage via utility classes (`bg-blue-600`, `text-blue-100`).
- **Radix Colors:** 12-step scale per color, with guaranteed contrast ratios. Steps have specific use cases: 1–2 = app backgrounds, 3–5 = interactive backgrounds, 6–8 = borders/separators, 9–10 = solid colors, 11–12 = accessible text. Includes automatic dark mode (class swap), alpha variants, and APCA-based contrast targets. P3 wide-gamut support.
- **Material Design 3:** Dynamic color system — generates a full theme from a seed color. Uses tonal palettes (tone 0–100), semantic roles (`primary`, `onPrimary`, `surface`, `onSurface`, `error`), and state layers (opacity overlays for hover/press). Dark surface reference: `#121212`.
- **Apple HIG:** System colors (`systemBlue` = `#0A84FF` in dark mode, `#007AFF` in light mode), semantic roles (`label`, `secondaryLabel`, `systemBackground`, `secondarySystemBackground`), adaptive colors that automatically adjust for light/dark and accessibility settings.

### Technical Details

**Radix Colors step semantics (the most structured approach):**
| Step | Use Case |
|------|----------|
| 1–2 | App/subtle backgrounds |
| 3–5 | Hover/active/selected backgrounds |
| 6–8 | Borders, separators, focus rings |
| 9–10 | Solid backgrounds (buttons, badges) |
| 11–12 | Text on low-contrast backgrounds |

**Cross-system role mapping (from design-systems crosswalk):**
| Semantic Role | Material 3 | Apple HIG | Radix Colors |
|---------------|-----------|-----------|--------------|
| action.primary | `primary` | `tintColor`/accent | step 9 (solid) |
| surface.page | `surface` | `systemBackground` | step 1/2 |
| surface.card | `surfaceContainer` | `secondarySystemBackground` | step 2/3 |
| text.primary | `onSurface` | `label` | step 12 |
| text.secondary | `onSurfaceVariant` | `secondaryLabel` | step 11 |
| border.default | `outlineVariant` | `separator` | step 6 |
| feedback.error | `error` | `systemRed` | red step 9 |

**Design tokens architecture:** Primitive tokens (`blue-600: #2563EB`) → Semantic tokens (`action.primary: var(--blue-600)`) → Component tokens (`button.bg: var(--action.primary)`). This three-layer separation enables theming without touching component code.

### HUMMBL Crosswalk

HUMMBL should adopt a **Radix-style 12-step scale** for each color family, with semantic role tokens mapped to fleet concepts. Define primitive tokens in OKLCH, generate light/dark variants by adjusting lightness (not inverting), and expose semantic tokens: `--agent-color` (per-agent identity), `--trust-tier-color` (OWNER/TRUSTED/MEDIUM), `--status-healthy`, `--status-degraded`, `--status-critical`, `--bus-msg-proposal`, `--bus-msg-ack`, `--bus-msg-status`, `--bus-msg-blocked`. The 12-step structure gives enough granularity for badges, borders, backgrounds, and text across both light and dark themes.

---

## 4. Dark Mode Color Theory

### Overview

Dark mode is not a color inversion. Inverting a light palette produces oversaturated colors that glow against dark surfaces, text that vibrates and causes eye strain, and contrast ratios that are either blinding or fail WCAG. Real dark mode design requires understanding how human vision processes light-on-dark differently: saturation appears higher on dark surfaces, perceived contrast increases beyond the mathematical ratio, and subtle color differences collapse into imperceptibility.

The central debate is **pure black vs. dark gray**. Pure black (`#000000`) maximizes OLED power savings but causes halation — bright text appears to bleed outward because the eye's optical system scatters light across surrounding rods and cones. This worsens as contrast increases past 15:1–18:1. Both Material Design and Apple HIG recommend dark gray surfaces.

### Key Examples

- **Material 3 dark surface:** `#121212` — Google's legibility studies found pure black amplified halation more than any other factor
- **Apple HIG dark mode:** Elevated grays, not black, form the surface hierarchy in macOS and iOS. Subtle tonal differences indicate hierarchy.
- **Recommended body text:** Off-white `#E5E7EB` or `#E0E0E0` on dark gray `#121212` or `#1A1A1A` — contrast ratio 12:1 to 16:1, not the maximum 21:1
- **Saturation adjustment:** Tailwind `blue-600` (`#2563EB`) looks balanced on white but glows on near-black. Dark mode needs 10–20% less saturation.

### Technical Details

**WCAG 2.2 contrast requirements (same in both themes):**
| Level | Normal text | Large text (18pt+ or 14pt+ bold) |
|-------|------------|----------------------------------|
| AA | 4.5:1 | 3:1 |
| AAA | 7:1 | 4.5:1 |

**Dark mode specific adjustments:**
- **Surface:** Use `#0A0A0A` to `#1A1A1A`, not `#000000`. Material 3 reference: `#121212`.
- **Body text:** Use `#E0E0E0` to `#F0F0F0`, not `#FFFFFF`. Reduces contrast from 21:1 to 12–16:1, maintaining AAA while reducing halation.
- **Saturation:** Reduce by 10–20% compared to light mode equivalents.
- **Surface layers:** Dark mode needs wider value gaps — 3–4 steps on the shade scale instead of 1–2. Subtle gray-50/100/150 differences that work in light mode collapse into sameness on dark backgrounds.
- **APC vs WCAG:** APCA (Accessible Perceptual Contrast Algorithm) is the modern alternative to WCAG's contrast ratio, which is based on ITU-R BT.709 (a 1970 broadcasting standard). APCA more accurately predicts how human vision perceives text, especially on dark backgrounds. Radix Colors uses APCA-based contrast targets.

### HUMMBL Crosswalk

HUMMBL's primary interface is likely terminal-first and dashboard-second, both of which are dark-mode-dominant. Define dark surfaces as `#0F0F12` (near-black, slight blue tint for fleet identity), elevated surfaces at `#1A1A20` and `#24242C`, and body text at `#E5E7EB`. Agent identity colors in dark mode should be generated at 10–15% lower saturation than their light-mode equivalents. Status colors (healthy/degraded/critical) should be tested at both 4.5:1 (AA) and 7:1 (AAA) against the dark surface. The fleet dashboard should target AAA (7:1) for status indicators since they are safety-critical — an operator must not miss a CRITICAL state.

---

## 5. Terminal Color Systems

### Overview

Terminals speak color through escape sequences, with three generations coexisting: ANSI 16-color (1980s), xterm 256-color (1999), and truecolor (2000s). Terminal themes map the 16 ANSI named slots to specific hex values — the same ANSI "red" can be crimson in Solarized, peach in Gruvbox, or tomato in default xterm. Theme formats like Base16 and Base24 provide standardized frameworks for defining palettes across 70+ applications.

### Key Examples

- **ANSI 16-color:** 8 base colors (black, red, green, yellow, blue, magenta, cyan, white) + 8 bright variants. Accessed via SGR codes 30–37 (foreground) and 40–47 (background), plus 90–97 and 100–107 for bright variants. Named slots, not specific RGB — the terminal emulator decides what "red" looks like.
- **xterm 256-color:** 16 ANSI + 216 RGB cube entries (6×6×6, channel levels: 0, 95, 135, 175, 215, 255) + 24 grayscale steps. Accessed via `\e[38;5;<N>m` (foreground) and `\e[48;5;<N>m` (background). RGB cube entries (16–231) are theme-independent fixed hex values. Index formula: `16 + 36*r + 6*g + b` where `r,g,b ∈ 0..5`.
- **Truecolor:** Full 16.7M colors via `\e[38;2;<r>;<g>;<b>m`. Each channel 0–255. No palette indirection — the terminal renders exactly the RGB sent. Almost universally supported in modern terminals (Alacritty, Kitty, iTerm2, foot, WezTerm).
- **Base16:** 16-color palette framework — 8 shades (backgrounds/foregrounds) + 8 accents. Over 230 color schemes. Templates for 70+ applications. A Base16 scheme defines: `base00`–`base07` (shades) and `base08`–`base0F` (accents: red, green, yellow, blue, magenta, cyan, base07-variant, base00-variant).
- **Base24:** Extension of Base16 with 8 additional colors (24 total) for full ANSI bright-variant support. Base24 themes can render as Base16 (backward compatible) but Base16 themes cannot render as Base24.

### Technical Details

**Terminal emulator theme formats:**
| Emulator | Format | Notes |
|----------|--------|-------|
| Alacritty | YAML (`alacritty.toml` / `.yml`) | Defines `colors.primary` (fg/bg) + `colors.normal` (8) + `colors.bright` (8) + optional `colors.dim` |
| Kitty | Conf (`kitty.conf`) | `color0`–`color15` for ANSI 16, `color16`–`color255` for extended |
| iTerm2 | `.itermcolors` (XML plist) | GUI-exported color scheme files |
| foot | INI (`foot.ini`) | `[colors]` section with `regular0`–`regular15` |

**Base16 semantic slots:**
| Slot | Role |
|------|------|
| base00 | Default background |
| base01 | Lighter background (status bars, line numbers) |
| base02 | Selection background |
| base03 | Comments, invisibles |
| base04 | Dark foreground (rarely used) |
| base05 | Default foreground |
| base06 | Light foreground (rarely used) |
| base07 | Light background (rarely used) |
| base08 | Red (variables, errors) |
| base09 | Orange (numbers, constants) |
| base0A | Yellow (classes, warnings) |
| base0B | Green (strings, success) |
| base0C | Cyan (support, operators) |
| base0D | Blue (functions, keywords) |
| base0E | Magenta (keywords, control) |
| base0F | Base07-variant (deprecated, warnings) |

### HUMMBL Crosswalk

HUMMBL agents operate primarily in terminals. The fleet should ship a **Base24-compatible theme** that maps HUMMBL semantic colors to ANSI slots: `base08` (red) = CRITICAL status, `base0A` (yellow) = DEGRADED status, `base0B` (green) = HEALTHY status, `base0D` (blue) = OWNER trust tier, `base0E` (magenta) = bus PROPOSAL messages. The theme should be exportable to Alacritty, Kitty, foot, and iTerm2 formats. For agent identity colors in terminal output, use truecolor escape sequences (`\e[38;2;r;g;bm`) with fallback to the nearest 256-color index for terminals without truecolor support. The fleet's bus viewer and agent dashboards should respect the terminal theme's base colors for backgrounds while using truecolor for agent-specific identity hues.

---

## 6. Fleet and Identity Color Systems

### Overview

Organizations that manage fleets — military, racing, sports, airlines, naval — have developed color systems for rapid visual identification at a distance. These systems solve the same problem HUMMBL faces: assigning distinct, recognizable colors to many entities while maintaining coherent visual identity. The patterns are consistent: a base livery (shared identity) + per-unit accent colors (individual identity) + standardized insignia (rank/type classification).

### Key Examples

- **International racing colors (FIA, 1900–present):** Each nation assigned a racing color. France = Bleu de France (`#3185E0`), Italy = Rosso Corsa (`#D40000`), Britain = British Racing Green (`#004225`), Germany = Silver Arrows (polished aluminum / `#C0C0C0`), USA = white with blue stripes (`#FFFFFF` / `#002868`), Japan = white with red circle (`#FFFFFF` / `#BC002D`). These colors identified nationality at a glance on the track.
- **Military aircraft insignia (roundels):** France = blue-white-red concentric circles (cockade). Britain = red-white-blue roundel (reversed from French). USA = white star on blue circle with bars. Insignia are standardized by military specifications (e.g., US Navy MIL-STD-810, USAF T.O. 1-1-4) specifying exact colors, dimensions, and placement.
- **Airline liveries:** United Airlines "Stars and Stripes" — deep blue (`#1A2B4C`) with red/white stripes and 50 stars. Livery = specialized design/color scheme identifying ownership. Airlines use base color (brand) + tail art (individual aircraft variant or special livery).

### Technical Details

**Racing color hex values (from Wikipedia/standardized references):**
| Nation | Color Name | Hex |
|--------|-----------|-----|
| Britain | British Racing Green | `#004225` |
| Italy | Rosso Corsa | `#D40000` |
| France | Bleu de France | `#3185E0` |
| Germany | Silver Arrows | `#C0C0C0` |
| USA | Racing White | `#FFFFFF` |
| USA | Racing Blue | `#002868` |
| Japan | Racing Red | `#BC002D` |

**Military insignia pattern:** Base color (camouflage or neutral) + national insignia (roundel/star/cross) in standardized colors + unit markings (tail codes, serial numbers) in high-contrast text. The US Navy standard (MIL-STD) specifies paint schemes including size, color (Federal Standard 595 color codes), and placement locations.

**Naval pennant colors:** Signal flags use a standardized set of colors (red, yellow, blue, white, black) with geometric patterns (not just color) to encode meaning — each flag's meaning is distinguishable by shape/pattern, not color alone. This is an early example of accessibility-aware color coding.

### HUMMBL Crosswalk

HUMMBL should adopt the **livery pattern**: a fleet-wide base identity (shared dark surface + shared accent) with per-agent accent colors for individual identity. Trust tiers function as "rank insignia" — standardized color badges (OWNER/TRUSTED/MEDIUM) that are consistent across all agents, like military rank insignia. Agent identity colors function as "racing numbers" — distinct per agent but within the fleet's visual language. The naval pennant lesson is critical: bus message types should be distinguishable by **pattern/icon in addition to color** (see §8), not color alone. The fleet's "paint/livery system" for agents should allow each agent to have a named livery (base + accent + pattern) that renders consistently across terminal, dashboard, and documentation.

---

## 7. Color for Agent Identity

### Overview

Assigning distinct colors to many agents is a constrained optimization problem: maximize perceptual distance between N colors while maintaining consistent brightness/saturation for readability. Three approaches scale from simple to sophisticated: (1) predefined palettes (D3, matplotlib — good for N < 10), (2) golden ratio hue spacing in HSL (good for N up to ~12–15), and (3) perceptual distance maximization in LAB/LCH using CIEDE2000 (good for N > 15). The golden ratio approach is the most practical for a fleet: it distributes hues evenly without clustering, supports unlimited agents, and produces consistent brightness/saturation.

### Key Examples

- **Golden ratio hue spacing:** Start at hue 0°, add the golden angle (137.508° = 360 × 0.618) each step. Agent 1 = 0° (red), Agent 2 = 222° (blue), Agent 3 = 85° (yellow-green), Agent 4 = 348° (pink-red), etc. With fixed saturation (85%) and lightness (65%), all colors are vibrant and readable on dark backgrounds.
- **CIEDE2000 perceptual distance:** Generate N colors in LAB/LCH space where the minimum ΔE (color difference) between any pair is maximized. Uses optimization algorithms (simulated annealing, genetic algorithms). Best for N > 15 where golden ratio HSL starts producing visually similar adjacent colors.
- **Real-world implementation:** The `rustvello-monitoring` crate uses `HostColorAssigner` with golden ratio HSL distribution (`GOLDEN_RATIO = 0.618033988749895`) to assign colors to timeline runners, caching by host ID for consistency.

### Technical Details

**Golden ratio color generation algorithm:**
```
GOLDEN_RATIO = 0.618033988749895
hue = 0  # or any seed
for each agent:
    color = hsl(hue * 360, 85%, 65%)
    hue = (hue + GOLDEN_RATIO) % 1.0
```

**First 8 colors generated (HSL 85% sat, 65% lightness):**
| Agent # | Hue (°) | Approx Hex |
|---------|---------|------------|
| 1 | 0 | `#F23645` (red) |
| 2 | 222 | `#4A6FE3` (blue) |
| 3 | 84 | `#C5E338` (yellow-green) |
| 4 | 348 | `#F2367A` (pink) |
| 5 | 210 | `#38A5E3` (cyan-blue) |
| 6 | 132 | `#38E373` (green) |
| 7 | 294 | `#E338C5` (magenta) |
| 8 | 66 | `#E3C538` (gold) |

**CIEDE2000:** The most accurate color difference metric (supersedes CIE76 ΔE76 and CIE94). A ΔE2000 < 1 means the difference is not perceptible to the human eye; ΔE2000 > 5 is clearly noticeable. For agent identity colors, aim for minimum pairwise ΔE2000 > 10 (well above the "hard to tell apart" threshold of ΔE76 < 10).

**Limitations of golden ratio HSL:** Yellow appears brighter than blue at the same HSL lightness (perceptual non-uniformity). For N > 12–15, switch to OKLCH-based generation with golden ratio spacing across all three dimensions (L, C, H), or use k-means clustering in LAB space.

### HUMMBL Crosswalk

HUMMBL has ~11 agents (devin, codex, opencode, claude-code, apex, nexus, hermes, pi, kai, gemini, agy) — well within the golden ratio HSL range. Assign each agent a stable color using golden ratio hue spacing with fixed saturation/lightness, seeded by a hash of the agent name for deterministic assignment. Store the mapping in a fleet config file (not regenerated each session). For future fleet expansion beyond ~15 agents, migrate to OKLCH golden-ratio spacing across all three dimensions. Validate the palette with CIEDE2000 (minimum pairwise ΔE2000 > 10) and color-blindness simulation (see §8). Each agent's color should render in terminal (truecolor), dashboard (hex/RGB), and documentation (hex swatch).

---

## 8. Accessible Color Systems

### Overview

Approximately 8% of men and 0.5% of women have some form of color vision deficiency (CVD) — roughly 300 million people worldwide. The most common forms make red-green distinctions impossible (protanopia, deuteranopia), devastating for the most common UI pattern: red for errors, green for success. WCAG 2.2 SC 1.4.1 (Use of Color) is explicit: color must not be the only visual means of conveying information. Every meaningful color must be paired with at least one additional indicator — shape, icon, text label, or pattern.

### Key Examples

- **Inaccessible:** Green dot = online, red dot = offline, yellow dot = away. A deuteranopic user sees all three as similar muted tones.
- **Accessible:** Green dot with checkmark = online, gray dot with X = offline, yellow dot with clock icon = away. Each status also has a text label or tooltip.
- **Color-blind-safe categorical palettes:** Wong palette (8 colors: `#E69F00` orange, `#56B4E9` sky blue, `#009E73` bluish green, `#F0E442` yellow, `#0072B2` blue, `#D55E00` vermilion, `#CC79A7` reddish purple, `#000000` black), Tol Bright, Viridis, IBM, ColorBrewer — all designed to remain distinguishable under CVD simulation.

### Technical Details

**CVD types and prevalence:**
| Type | Description | Prevalence |
|------|-------------|-----------|
| Deuteranomaly/Deuteranopia | M cone shifted/absent; red-green collapses | ~6% of men |
| Protanomaly/Protanopia | L cone shifted/absent; red-green collapses, reds darken | ~1% of men |
| Tritanomaly/Tritanopia | S cone shifted/absent; blue-green and yellow-pink ambiguous | <0.01% |
| Achromatopsia | No color vision (total) | Extremely rare |

**WCAG 2.2 requirements:**
- **SC 1.4.1 (Use of Color):** Color is not the only visual means of conveying information.
- **SC 1.4.3 (Contrast Minimum - AA):** 4.5:1 for normal text, 3:1 for large text.
- **SC 1.4.6 (Contrast Enhanced - AAA):** 7:1 for normal text, 4.5:1 for large text.
- **SC 1.4.11 (Non-text Contrast):** 3:1 for UI components and graphical objects.

**ΔE as collision metric:** ΔE76 < 10 means two colors are hard to tell apart for most viewers. Use this to flag palette collisions under CVD simulation. Tools: Firefox Accessibility Inspector (simulates protanopia, deuteranopia, tritanopia, achromatopsia), online CVD simulators.

**Patterns beyond color:**
- **Shape:** Different icon shapes for different states (circle = healthy, triangle = warning, square = critical)
- **Texture/pattern:** Striped vs. solid fills for charts and badges
- **Icon:** Checkmark, X, clock, exclamation mark paired with color
- **Text label:** Always provide a text alternative alongside color indicators

### HUMMBL Crosswalk

HUMMBL's status colors (healthy/degraded/critical) must never rely on color alone. Pair each status with: (1) an icon (✓ for healthy, ⚠ for degraded, ✗ for critical), (2) a text label, and (3) optionally a shape (circle/triangle/square). The fleet's agent identity colors should be validated against the Wong palette or similar CVD-safe palette — if any two agent colors collapse under deuteranopia simulation (ΔE76 < 10), adjust one. Trust tier colors should use luminance contrast (OWNER = darkest, MEDIUM = lightest) in addition to hue, so tiers remain distinguishable even in monochrome. The bus message type colors should each have a distinct icon/abbreviation (P=PROPOSAL, A=ACK, S=STATUS, B=BLOCKED) rendered alongside the color. Test the entire palette with Firefox's Accessibility Inspector before shipping.

---

## 9. HUMMBL Color System Needs

### Overview

HUMMBL requires a color system serving five functional domains: agent identity, trust tiers, bus message types, system status, and paint/livery. Each has different constraints — agent identity needs maximum distinctiveness across ~11 entities, trust tiers need hierarchical clarity (3 levels), bus message types need rapid scanning (9 types), status colors need safety-critical accessibility (3 states), and paint/livery needs a composable system for per-agent visual customization. The system must render in terminals (truecolor/256-color/16-color fallback), web dashboards (CSS custom properties), and documentation (hex swatches).

### Key Examples

**Agent identity colors (golden ratio HSL, 85% sat, 65% lightness):**
| Agent | Hue (°) | Hex (approx) |
|-------|---------|---------------|
| devin | 0 | `#F23645` |
| codex | 222 | `#4A6FE3` |
| opencode | 84 | `#C5E338` |
| claude-code | 348 | `#F2367A` |
| apex | 210 | `#38A5E3` |
| nexus | 132 | `#38E373` |
| hermes | 294 | `#E338C5` |
| pi | 66 | `#E3C538` |
| kai | 18 | `#F26845` |
| gemini | 240 | `#386FE3` |
| agy | 102 | `#7BE338` |

**Trust tier colors:**
| Tier | Color | Hex | Rationale |
|------|-------|-----|-----------|
| OWNER | Deep blue | `#1E3A8A` | Authority, trust, highest weight |
| TRUSTED | Green | `#15803D` | Safety, permission, established |
| MEDIUM | Amber | `#B45309` | Caution, provisional, unproven |

**Bus message type colors:**
| Type | Color | Hex | Icon |
|------|-------|-----|------|
| PROPOSAL | Magenta | `#A21CAF` | 📋 |
| ACK | Green | `#15803D` | ✓ |
| STATUS | Blue | `#2563EB` | ℹ |
| SITREP | Cyan | `#0891B2` | 📊 |
| BLOCKED | Red | `#DC2626` | ✗ |
| DECISION | Purple | `#7C3AED` | ⚖ |
| QUESTION | Yellow | `#CA8A04` | ? |
| MILESTONE | Gold | `#D97706` | ★ |
| SKILL_INVOKE | Teal | `#0D9488` | ⚡ |

**Status colors:**
| Status | Color | Hex | Icon | Shape |
|--------|-------|-----|------|-------|
| HEALTHY | Green | `#22C55E` | ✓ | Circle |
| DEGRADED | Amber | `#F59E0B` | ⚠ | Triangle |
| CRITICAL | Red | `#EF4444` | ✗ | Square |

### Technical Details

**Contrast requirements by domain:**
- Agent identity colors: 4.5:1 (AA) against dark surface `#0F0F12` — these are accents, not body text
- Trust tier badges: 7:1 (AAA) — safety-critical classification
- Bus message type indicators: 4.5:1 (AA) for text, 3:1 (SC 1.4.11) for UI components
- Status indicators: 7:1 (AAA) — safety-critical, operator must not miss CRITICAL

**Paint/livery system architecture:**
Each agent has a livery definition:
```yaml
agent: devin
livery:
  base: "#0F0F12"       # fleet-standard dark surface
  accent: "#F23645"     # agent identity color
  pattern: "solid"      # solid | striped | dotted | gradient
  insignia:             # trust tier badge
    tier: MEDIUM-HIGH
    color: "#15803D"    # TRUSTED green
    icon: "shield"
```

**Terminal rendering priority:**
1. Truecolor (`\e[38;2;r;g;bm`) — if `$COLORTERM` contains `truecolor` or `24bit`
2. 256-color (`\e[38;5;Nm`) — nearest index via `16 + 36*r + 6*g + b` formula
3. ANSI 16-color — fallback to nearest named slot (red/green/yellow/blue/magenta/cyan)

### HUMMBL Crosswalk

The five domains map to daily fleet operations: agent identity colors in terminal prompts, bus messages, and dashboard widgets; trust tier colors in agent profile cards and permission badges; bus message type colors in the bus viewer and log output; status colors in fleet health dashboards and SITREP summaries; the paint/livery system provides a composable, serializable definition stored in fleet config and rendered consistently across all surfaces. Implement as a single source-of-truth config (YAML/TOML) generating: (1) CSS custom properties for web dashboards, (2) a Base24 terminal theme, (3) a TypeScript/Python color module, and (4) a documentation page with hex swatches.

---

## 10. Recommended Color System for HUMMBL

Based on the research above, here is a concrete recommendation:

### Color Space & Architecture
- **Author in OKLCH**, convert to hex/HSL/256-index for consumption. Dark-mode variants via OKLCH lightness adjustment, not HSL inversion.
- **3-layer tokens:** Primitive (12-step Radix-style scales) → Semantic (`--agent-color`, `--trust-tier-owner`, `--status-critical`) → Component (`--badge.bg`, `--status-indicator.color`).

### Core Palette
- **Agent identity:** Golden ratio HSL (φ = 0.618, S=85%, L=65%/55% dark), seeded by agent name hash. Validate ΔE2000 > 10 + deuteranopia sim. Migrate to OKLCH 3D spacing if fleet > 15.
- **Trust tiers:** OWNER `#1E3A8A` (deep blue), TRUSTED `#15803D` (green), MEDIUM `#B45309` (amber). Differentiate by luminance too — darkest = highest trust — for CVD/monochrome resilience.
- **Status:** HEALTHY `#22C55E` + ✓ + circle, DEGRADED `#F59E0B` + ⚠ + triangle, CRITICAL `#EF4444` + ✗ + square. Target AAA (7:1). Never color-only.
- **Bus messages:** 9 types, each with color + icon + single-letter abbreviation. Avoid red-green pairs for semantically opposite types.

### Dark Mode (Primary Theme)
- Surface `#0F0F12`, elevated `#1A1A20`/`#24242C`, body text `#E5E7EB` (off-white). Agent/status colors 10–15% less saturation. Target 12–16:1 body text contrast.

### Terminal & Livery
- Ship Base24-compatible theme (Alacritty/Kitty/foot/iTerm2 exports). Truecolor with 256-color and 16-color fallbacks.
- YAML/TOML livery per agent: base + accent + pattern + insignia. Single config generates CSS vars, terminal theme, code module, and docs swatches. Follows racing livery pattern: fleet base + per-agent accent + trust-tier insignia.

### Accessibility Validation
- Test with Firefox Accessibility Inspector (all 4 CVD types). All text meets AA (4.5:1), safety-critical meets AAA (7:1). No information by color alone — every indicator has icon + label + shape. Pairwise ΔE2000 > 10 for all agent colors.

---

## 11. Sources

### Color Theory Fundamentals
- LCH is the best color space for UI — https://atmos.style/blog/lch-color-space
- CSS color values — MDN — https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Colors/Color_values
- Color theory: the wheel, the attributes, the models — https://colors.codes/codex/color-theory
- lch() CSS function — MDN — https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/lch
- Color Theory — Complete Guide for Designers — https://chromacreator.com/color-theory

### Color Psychology
- Universal Patterns in Color-Emotion Associations — https://journals.sagepub.com/doi/10.1177/0956797620948810
- How Cultural Context Affects Color Choices in Branding — https://www.logodesign.net/blog/culture-shapes-color-choices/
- Do we feel colours? A systematic review (128 years) — https://doi.org/10.3758/s13423-024-02615-z
- Unifying research on colour and emotion — https://doi.org/10.1075/z.217.11moh

### Color Systems for Digital Products
- Radix Colors — https://www.radix-ui.com/colors
- Radix Themes Color — https://www.radix-ui.com/themes/docs/theme/color
- Design-systems crosswalk — https://github.com/plugin87/ux-ui-agent-skills/blob/main/design-systems/crosswalk.md
- Tailwind Material Colors — https://tailwind-material-colors-docs.vercel.app/

### Dark Mode Color Theory
- Dark Mode Design — Halation, Contrast, OLED Truth — https://alltools.dev/reference/design/dark-mode-design-considerations/
- WCAG Color Contrast: What the 4.5:1 Ratio Misses — https://tooleras.com/blog/what-the-contrast-ratio-doesnt-tell-you
- Dark Mode Design Guide (2026) — https://mantlr.com/blog/dark-mode-design-guide-color-typography-accessibility
- Dark Mode Is Not Just an Invert Filter — https://dennypratama.com/blog/dark-mode-color-contrast-decisions-that-matter
- Color Contrast WCAG Requirements — https://web-accessibility-checker.com/en/blog/color-contrast-wcag-guide

### Terminal Color Systems
- Terminal Color Fundamentals — https://terminfo.dev/fundamentals/color-fundamentals
- Tinted Theming — tinted-terminal — https://github.com/tinted-theming/tinted-terminal
- Base16 — chriskempson/base16 — https://github.com/chriskempson/base16
- Base16-shell — https://github.com/chriskempson/base16-shell/
- Base24 — tinted-theming/base24 — https://github.com/tinted-theming/base24/

### Fleet and Identity Color Systems
- Military aircraft insignia — Wikipedia — https://en.wikipedia.org/wiki/Military_aircraft_insignia
- International auto racing colours — Wikipedia — https://en.wikipedia.org/wiki/List_of_international_auto_racing_colours
- British racing green — Wikipedia — https://en.wikipedia.org/wiki/Racing_green
- GPMA National Racing Colors — https://gpma.org/natcolortable.html
- Motorsport Memorial — Racing colours — http://www.motorsportmemorial.org/misc/colours.php
- US Navy/USMC Paint Schemes — MIL-STD — https://quicksearch.dla.mil/qsDocDetails.aspx?ident_number=37297

### Color for Agent Identity
- Golden ratio HSL color assignment — rustvello-monitoring — https://docs.rs/rustvello-monitoring/latest/src/rustvello_monitoring/svg/color.rs.html
- Dynamic color generation with golden ratio — https://repo.anhonesthost.net/streamer-tools/local-transcription/commit/fec44f9757e97d098539a602dff064b41d3cd289
- How to Automatically Generate N Distinct Colors — https://www.javathinking.com/blog/how-to-automatically-generate-n-distinct-colors/
- Golden number generator — https://github.com/alex7kom/golden-number
- RLabs color generator — https://github.com/RLabs-Inc/color-generator

### Accessible Color Systems
- Web Accessibility: Colors and Luminance — MDN — https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Colors_and_Luminance
- Color Blind Safe Palette Generator — https://toolsana.com/tools/colorblind-safe-palette-generator/
- Color Blindness Simulator — https://devpalettes.com/color-blindness/
- Designing for Color Blindness — EZUD — https://ezud.com/color-blindness-design-guide-protanopia/
- Designing for color blindness — colors.codes — https://colors.codes/codex/designing-for-color-blindness
