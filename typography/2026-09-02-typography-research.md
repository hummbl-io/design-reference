# Typography for HUMMBL — Code, TUI, and Brand

**Date:** 2026-09-02
**Author:** Design Research Agent, HUMMBL fleet
**Tags:** `typography` `fonts` `monospace` `branding` `tui` `design-research` `hummbl`

---

## Table of Contents

1. [Monospace font landscape](#1-monospace-font-landscape)
2. [Programming ligatures](#2-programming-ligatures)
3. [Nerd Fonts](#3-nerd-fonts)
4. [Variable fonts](#4-variable-fonts)
5. [Terminal font rendering](#5-terminal-font-rendering)
6. [Sans-serif fonts for UI](#6-sans-serif-fonts-for-ui)
7. [Display/typeface design for branding](#7-displaytypeface-design-for-branding)
8. [Non-Latin script support](#8-non-latin-script-support)
9. [HUMMBL typography needs](#9-hummbl-typography-needs)
10. [Recommended typography stack for HUMMBL](#recommended-typography-stack-for-hummbl)
11. [Sources](#sources)

---

## 1. Monospace font landscape

### Overview

Monospace (fixed-pitch) fonts are the substrate of developer tooling: every glyph occupies an identical advance width, which keeps columns, indentation, and box-drawing aligned across editors, terminals, logs, and diffs. For a multi-agent fleet like HUMMBL — where agents emit structured logs, render TUIs, and produce code artifacts that humans scan side-by-side — the monospace choice is not cosmetic. It governs scan speed at small sizes, glyph disambiguation (`0/O`, `1/l/I`) in agent output, and how much horizontal real estate a 200-column trace consumes on a dashboard.

The 2026 landscape is bifurcated between **free, OFL-licensed workhorses** (JetBrains Mono, Fira Code, Cascadia Code, IBM Plex Mono, Iosevka, Monaspace, Maple Mono) and **commercial "designer" monos** (Berkeley Mono, Söhne Mono, Suisse Int'l Mono). The free tier is mature and, in several cases, stagnant; the commercial tier sells taste and restraint.

### Key examples

- **JetBrains Mono** (JetBrains, 2020). The consensus all-rounder. Tallest x-height of the popular monos (≈0.55 em), heavier stroke weight tuned for dark themes where halation thins glyphs, 138 ligatures. 8 weights, Thin→ExtraBold. License: **SIL OFL 1.1**. Last release 2.304 (Jan 2023); repo alive but releases frozen.
- **Fira Code** (Nikita Prokopov, 2014). The ligature pioneer — ~200+ ligatures, the largest set of any mainstream mono. Medium x-height (0.526), 6 weights. License: **SIL OFL 1.1**. Last release 6.2 (Dec 2021); effectively unmaintained.
- **Iosevka** (be5invis, ongoing). The narrowest popular mono (cell width 0.5 em vs 0.6 for JetBrains), fitting ~20% more code per line. 9 weights, 2 widths, 3 slopes; ships Default / Term / Fixed spacing variants and quasi-proportional Aile/Etoile siblings. License: **SIL OFL 1.1**. Extremely active (v34.7, June 2026).
- **Monaspace** (GitHub Next, 2023). A five-family superfamily — Neon (neo-grotesque), Argon (humanist), Xenon (slab), Radon (handwriting), Krypton (mechanical) — all metrics-compatible so they can be mixed per-token. 3 variable axes, >220 languages, ~6,000 unique glyphs. License: **SIL OFL 1.1**.
- **Berkeley Mono** (Berkeley Graphics / U.S. Graphics, 2023). The commercial darling — "a love letter to the golden era of computing," *NIX T-shirt aesthetic. Variable weight axis; v2.000 adds width (UltraCondensed→Normal) and slant axes. License: **proprietary, non-transferable**; tiered commercial pricing by company size; explicitly **disallows embedding in IDEs/terminals without a separate inquiry**.

### Technical details

| Font | x-height | Cell width | Ligatures | Weights | License | Maintained |
| --- | --- | --- | --- | --- | --- | --- |
| JetBrains Mono | 0.55 | 0.60 | Yes (138) | 8 | OFL 1.1 | Stagnant |
| Fira Code | 0.526 | 0.60 | Yes (~200) | 6 | OFL 1.1 | Frozen |
| Cascadia Code | 0.518 | 0.586 | Yes | Variable | OFL 1.1 | Dormant |
| IBM Plex Mono | 0.516 | 0.60 | No | 7 | OFL 1.1 | Active (2.5, Jun 2026) |
| Iosevka | 0.52 | 0.50 | Yes | 9 | OFL 1.1 | Very active |
| Monaspace (×5) | — | 0.60 | Yes (stylistic sets) | Variable | OFL 1.1 | Active |
| Maple Mono | — | 0.60 | Yes | Variable | OFL 1.1 | Active |
| Victor Mono | — | — | Yes (cursive italic) | 4 | OFL 1.1 | Light |
| Hack | high | 0.60 | No | 4 | MIT + Bitstream | Light |
| Source Code Pro | — | 0.60 | No | 7 | OFL 1.1 | Adobe, light |
| Berkeley Mono | 0.522 | — | No | 11 + width + slant | Proprietary | Active |

### HUMMBL crosswalk

HUMMBL agents produce dense, machine-generated output that humans triage at speed. The fleet's default code/terminal font should optimize for **glyph disambiguation and small-size crispness over ligature expressiveness**. JetBrains Mono's tall x-height and heavier stroke win on dark dashboards; Iosevka's narrowness wins when an agent dumps a 220-column stack trace. Recommend standardizing on **JetBrains Mono** as the fleet default with **Iosevka Term** as the dense-log fallback, and reserving Monaspace's five voices for agent-identity typography (see §9). Berkeley Mono's EULA forbids terminal embedding without a custom inquiry, so it is **out of scope** for the runtime stack regardless of aesthetic appeal.

---

## 2. Programming ligatures

### Overview

Programming ligatures are OpenType `calt`/`dlig`/`ss01–ss20` substitutions that fuse multi-character operators (`=>`, `!=`, `<=`, `>=`, `->`, `::`, `||`) into single, more legible glyphs. They were popularized by Fira Code (2014) and are now near-universal in new monospace releases. The controversy is real and long-running: ligatures trade *token shape* for *operator semantics*, which can confuse readers who do not know the language, break copy-paste of sub-token selections, and obscure the actual characters in a string literal.

### Key examples

- **Fira Code** — the largest ligature set (~200), enabled via `calt` by default. Covers Haskell, F#, Elm, and most C-family operators.
- **JetBrains Mono** — 138 conservative ligatures; the `!==`/`!=` shapes were reworked in 2.304 after a multi-year issue thread (`JetBrainsMono#287`) argued the originals implied `=/=` and caused "order confusion" on selection. The fix lives in stylistic set `ss19`.
- **Monaspace** — ligatures are **off by default**, organized into `ss01`–`ss10` language-specific sets so the user opts in per language. This is the most disciplined model.
- **Maple Mono** — lets you bake ligature choices into the font file itself at build time, plus "status-label" ligatures that render plain-text tags like `[INFO]` as badges.

### Technical details

Empirical research is thin. A 2023 *Journal of Systems and Software* systematic review (Rode et al.) found only 15 human-centric studies on code formatting legibility, with many null and contradictory results — the area is "immature." The ETH Zürich study *The Effect of Richer Visualizations on Code Comprehension* (Asenov et al., 2016) showed richer visualizations reduce response times without visual overload, but did not isolate ligatures. The code-comprehension compendium by Andre Casal notes ligatures "can reduce the time it takes to identify errors" but cites no controlled ligature-only trial. In short: **no peer-reviewed study conclusively proves ligatures help or harm comprehension**; the debate is aesthetic and ergonomic.

The strongest *engineering* argument against ligatures is selection/copy semantics: selecting the `!` in a ligatured `!=` may visually highlight the `=`. Terminals that ligature (Kitty, WezTerm, foot with `fontfeatures`) inherit this. Editors that disable `calt` (or use `ss19`-style "safe" sets) avoid it.

### HUMMBL crosswalk

HUMMBL output is read by both humans and downstream tooling (parsers, diff viewers, log shippers). Ligatures that mutate token shape risk breaking grep-and-paste workflows on agent artifacts. **Recommendation: ship ligatures OFF by default** in fleet editor/terminal configs, expose them as a per-agent or per-user toggle, and prefer fonts whose ligatures live in opt-in stylistic sets (Monaspace, JetBrains Mono `ss19`) over `calt`-default fonts. For TUI status lines, Maple Mono's status-label ligatures are a tempting brand device but should be confined to non-parseable UI chrome.

---

## 3. Nerd Fonts

### Overview

Nerd Fonts is a project (Ryan McIntyre, `ryanoasis/nerd-fonts`) that augments existing fonts with ~11,000+ extra glyphs: Powerline arrows, Devicons, Font Awesome, Octicons, Seti, Weather, and a consolidated "Nerd Font" icon range (Material Design Icons, etc.). This is what lets a prompt, `starship`, `powerlevel10k`, `lazygit`, or a TUI show a Git branch icon, a language glyph, or a folder symbol without a separate icon font. There are two delivery models: **patched fonts** (pre-baked TTFs with icons merged in) and **symbol-only fonts + fontconfig** (install `Symbols Nerd Font Mono` once and let fontconfig fall back to it).

### Key examples

- **MesloLGS NF** — the recommended font for `powerlevel10k`; a patched Apple Menlo derivative, battle-tested across iTerm2, Terminal.app, Alacritty, Kitty, Windows Terminal. Distributed as four TTFs (Regular/Bold/Italic/BoldItalic) from the p10k media repo.
- **JetBrainsMonoNerdFont** — JetBrains Mono patched with the full Nerd Font glyph set; the most popular patched font for developer terminals in 2026. Auto-built variants exist (`Zhaopudark/JetBrainsMonoNerdFonts`) that patch only Regular to keep install small.
- **FiraCodeNerdFont** — Fira Code + Nerd Font glyphs; preserves Fira's ligatures (since Nerd Fonts v2.1.0, ligatures are preserved even in `Nerd Font Mono` variants).

### Technical details

Nerd Fonts ships three width classes per family: **`Nerd Font Mono` (NFM)** — icons forced to single cell, for strict-monospace terminals; **`Nerd Font` (NF)** — icons ~1.5 cells wide, accepted by most modern terminals; **`Nerd Font Propo` (NFP)** — proportional, for GUI/HTML contexts. On fontconfig systems, install `10-nerd-font-symbols.conf` to enable symbol fallback without patching. License: the **patcher scripts are GPL-3.0**, but patched-font binaries inherit the upstream font license (OFL for most). Caveat: Nerd Font Mono fonts are large (often 2–6 MB each) because they embed the entire icon set; Monaspace's official NF package is 315 MB.

### HUMMBL crosswalk

HUMMBL TUIs and dashboards will lean heavily on icons (agent state, tool type, severity). Standardize on the **symbol-font + fontconfig** approach for Linux fleet hosts (one `Symbols Nerd Font Mono` install, no per-font patching) and ship **JetBrainsMonoNerdFont** as the bundled fallback for macOS/Windows dev boxes and for any surface that cannot rely on fontconfig fallback (browser canvas, screenshots). Pin the Nerd Fonts version in the fleet bootstrap so icon codepoints stay stable across agents — Nerd Fonts has historically renumbered glyphs between major versions, which silently breaks TUIs.

---

## 4. Variable fonts

### Overview

A variable font packs an entire family — every weight, width, slant, and optical-size instance — into a single OpenType file via the `fvar` table and a set of **variation axes**. The OpenType Design-Variation Axis Registry defines five registered axes (`wght`, `wdth`, `slnt`, `ital`, `opsz`) plus unlimited custom four-letter axes. CSS exposes registered axes via `font-weight`, `font-stretch`, `font-style`, `font-optical-sizing`; custom axes use `font-variation-settings: "AXIS" value`. For a fleet, variable fonts mean one webfont download instead of nine, and the ability to dial weight per surface (lighter for dense logs, heavier for hero headlines) without shipping more files.

### Key examples

- **Monaspace** — three axes per family (weight, width, italic), one variable file per family (Neon/Argon/Xenon/Radon/Krypton). The five families are metrics-compatible, so a dashboard can set Radon (handwriting voice) for agent signatures and Neon (neo-grotesque) for system text without reflow.
- **Iosevka** — fully variable across weight, width, and slope; the build system lets you compile a custom subset with only the axes and character variants you want, producing a fleet-specific font binary.
- **Recursive** (Arrow Type, commissioned by Google Fonts) — the most ambitious mono variable font: **five axes** — `wght` (300–1000), `slnt` (0 to −15), `CASL` (Casual 0→1, the signature axis that morphs letterforms from linear/serious to brushy/playful), `MONO` (0 proportional → 1 fixed-width), and `CRSV` (roman/auto/cursive). "Superplexed" metrics mean text never reflows as you animate across axes. License: **SIL OFL 1.1**.

### Technical details

Registered axes and their CSS mappings: `wght`→`font-weight` (1–999), `wdth`→`font-stretch` (%), `slnt`→`font-style: oblique <angle>`, `ital`→`font-style: italic`, `opsz`→`font-optical-sizing`. Custom axes (e.g. Recursive's `CASL`, `MONO`, `CRSV`) are only reachable via `font-variation-settings`. Caveat: **VS Code does not yet support variable fonts or multi-font mixing** (per Monaspace README); terminals vary — Kitty and foot support `fontfeatures` and variable instances, Alacritty relies on fontconfig. `font-variation-settings` overrides the basic properties in the cascade, so set axes via the basic properties where possible for maintainability.

### HUMMBL crosswalk

Variable fonts are a strong fit for HUMMBL's brand-on-one-file requirement. **Recursive** is uniquely compelling: its `MONO` axis lets a single font serve dashboard UI (proportional) and code/TUI (fixed-width) with identical metrics, and its `CASL` axis could encode agent "personality" — a strict linear cut for system agents, a casual cut for creative agents — as a typographic signal. **Monaspace** offers the cleanest per-agent voice mapping (five named families). Recommend evaluating both for the brand system; use Recursive's `MONO=1` cut as a candidate unified code/TUI font and Monaspace's five voices for agent-identity badges.

---

## 5. Terminal font rendering

### Overview

A terminal renders glyphs to a grid of fixed cells, which constrains how antialiasing, hinting, and subpixel positioning can work. Unlike an editor (which can use proportional fallback and rich text), a terminal must place every glyph on a cell boundary and blend it against an arbitrary background color — including under transparency and background images. This is why terminal font rendering looks different from the same font in VS Code, and why subpixel rendering is contentious in terminals.

### Key examples

- **foot** (Wayland) — uses fontconfig for font location and fallback; supports `fontfeatures=` per-font in `foot.ini` (e.g. `Iosevka:fontfeatures=cv01=1:fontfeatures=cv06=1`), explicit fallback chains (`Meslo LG S:size=12, Noto Color Emoji:size=12`), `dpi-aware` mode that re-sizes per monitor, and color emoji via freetype. Default font: `monospace:size=8`.
- **Alacritty** — GPU-accelerated; defers antialiasing/hinting/subpixel to fontconfig (`hintstyle`, `antialias`, `lcdfilter`, `rgba`). Subpixel RGB requires the `/etc/fonts/conf.d/10-sub-pixel-rgb.conf` symlink. macOS uses `use_thin_strokes` for retina.
- **Kitty** — powerful font management (`kitten choose-fonts` UI, per-character font overrides, `font_features` for OpenType); **deliberately does not support subpixel rendering** because it triples glyph-cache size and per-channel blend cost, and is unnecessary on high-DPI displays (maintainer's position in `kitty#214`).

### Technical details

**Hinting** aligns glyph control points to the pixel grid for crisp small-size rendering; modern FreeType with `hintstyle=hintslight` + autohint gives the best balance. **Subpixel rendering** exploits LCD sub-pixel geometry (RGB/BGR/V-RGB/V-BGR) to triple horizontal resolution but assumes an opaque, known background — which breaks under terminal transparency, hence Kitty's refusal and Alacritty's background-correction shader work (`alacritty#2`). **Editor vs terminal differences**: editors (VS Code, JetBrains) render via the OS text stack (DirectWrite/CoreText/freetype+harfbuzz) with proportional fallback and can reflow; terminals grid-lock glyphs, so a font with a tall x-height (JetBrains Mono) reads larger at the same point size than a short one (IBM Plex Mono). On HiDPI, prefer greyscale AA + `hintslight`; on low-DPI, subpixel RGB + `hintfull` can recover crispness.

### HUMMBL crosswalk

Fleet terminals should standardize on **foot** (Wayland) and **Alacritty** (cross-platform) with a shared fontconfig profile: `JetBrainsMono Nerd Font:size=13`, `hintstyle=hintslight`, `rgba=rgb` (subpixel on low-DPI hosts, greyscale on ≥2x), `Noto Color Emoji` as explicit fallback. Pin `dpi-aware=yes` on foot for mixed-DPI multi-monitor operator stations. Document the exact `fontfeatures` string (e.g. disable `calt`, enable `ss19` for safe ligatures) in the fleet terminal config so every agent TUI renders identically.

---

## 6. Sans-serif fonts for UI

### Overview

The dashboard and marketing surfaces of HUMMBL need a proportional sans-serif. The 2026 default for developer-facing products is a rational neo-grotesque with a tall x-height, variable-weight support, and broad script coverage. The field splits into **free/OFL** (Inter, Geist, IBM Plex Sans, system fonts) and **commercial** (Söhne, Aktiv Grotesk, Suisse Int'l, Neue Haas Grotesk).

### Key examples

- **Inter** (Rasmus Andersson) — the de facto free UI sans; variable (100–900 + italic), 7 script groups (Latin, Latin-ext, Cyrillic, Cyrillic-ext, Greek, Greek-ext, Vietnamese), x-height 0.546. **OFL 1.1**. ~500M requests/month. **Linear uses Inter** (not a custom font, despite widespread assumption).
- **Geist** (Vercel × Basement Studio, 2023) — Vercel's house sans + mono + pixel; OFL-licensed, variable (100–900), 9 weights, 18 variants, Cyrillic + Vietnamese. The free "Söhne alternative" for developer brands. **Vercel's brand font.**
- **Söhne** (Kris Sowersby, Klim Type Foundry, 2019) — the commercial reference for premium dev-tool UI; **Stripe's brand font**. No variable version, commercial license, Latin + Latin-ext only.
- **Aktiv Grotesk** (Dalton Maag) — corporate/UI grotesque, commercial, no variable version; an Inter alternative for brands that want paid exclusivity.
- **System fonts** — SF Pro (Apple), Segoe UI (Windows), Roboto (Android). Zero download, instant first paint, but inconsistent across platforms — suitable only as the final fallback layer.

### Technical details

| Font | License | Variable | Scripts | Used by |
| --- | --- | --- | --- | --- |
| Inter | OFL 1.1 | Yes (2 axes) | 7 | Linear |
| Geist | OFL 1.1 | Yes (1 axis) | 4 (cyr, viet, latin, latin-ext) | Vercel |
| IBM Plex Sans | OFL 1.1 | Yes | 11 (incl. Arabic, Devanagari, Hebrew, CJK) | IBM |
| Söhne | Commercial | No | 2 | Stripe |
| Aktiv Grotesk | Commercial | No | 4 | — |
| Suisse Int'l | Commercial | Partial | — | — |
| Neue Haas Grotesk | Commercial | — | — | — |

### HUMMBL crosswalk

For a fleet whose dashboards must render identically across operator browsers and embedded webviews, **Inter** is the safest primary (broadest script coverage, variable, free) with **Geist** as the brand-distinctive alternative if HUMMBL wants to signal "developer tool" lineage. Recommendation: **Inter as primary UI sans**, **Geist Mono** as the dashboard's inline-code font (pairs with Geist's brand story if adopted), and a system-font stack (`-apple-system, Segoe UI, Roboto, sans-serif`) as the load-failure fallback. If HUMMBL ever commissions a custom brand face, Söhne is the aesthetic benchmark to beat.

---

## 7. Display/typeface design for branding

### Overview

Brand typography is the most concentrated signal a product sends before a user reads a word. The Stripe/Linear/Vercel axis defined the 2020s developer-brand template: high contrast, monochrome base + one accent, and **tight geometric/neo-grotesque type that reads as "infrastructure built by engineers who care about craft."** Monospace as a brand signal — not just a code font — has become a deliberate move: it codes the product as a tool, not a consumer app.

### Key examples

- **Stripe** — Söhne (Klim/Sowersby) for all surfaces; restrained, editorial, "closer to The Economist than a tech startup." Type pairing is deliberate and minimal.
- **Linear** — Inter in product (not custom), monospace in the product UI for status/IDs, tight grotesque on marketing; "reading Linear's documentation feels like reading a well-kerned terminal." Brand is defined by refusal: no gradient, no illustration, single electric-violet accent.
- **Vercel** — Geist Sans + Geist Mono + Geist Pixel, all OFL; high-contrast black/white, accent as punctuation. The first major brand to ship its own OFL mono as part of the identity.

### Technical details

The shared architecture across these three (per Mantlr's synthesis) is a **four-layer stack**: primary family, optional secondary, monospace, system-font fallback. Custom typefaces are rare and expensive (12–18 months, $50k–$500k+); off-the-shelf with disciplined pairing usually wins. **Variable-font branding** is now viable: one file, every weight, animatable axes for motion design. **Monospace as brand identity** works because it signals precision and tool-ness, but it sacrifices long-form readability — reserve it for short-form surfaces (logos, status, code, IDs), not body copy.

### HUMMBL crosswalk

HUMMBL is a multi-agent *fleet* — the brand should read as infrastructure, not a chatbot. Adopt the Linear/Vercel discipline: monochrome base + one accent, monospace for agent identity and status, grotesque sans for prose. Concretely: use **monospace in the HUMMBL wordmark and agent identifiers** (signals "tool"), **Inter/Geist for marketing and docs**, and treat the choice of mono (Recursive's `CASL` axis or Monaspace's five voices) as the variable that gives each agent class a typographic fingerprint without commissioning custom faces.

---

## 8. Non-Latin script support

### Overview

A fleet that ingests and emits global content needs script coverage beyond Latin: CJK (Chinese/Japanese/Korean), Arabic (and Nastaliq for Urdu), Devanagari, Hebrew, Thai, and emoji. The hard parts are **complex text layout (CTL)** — Arabic and Devanagari require a shaping engine (HarfBuzz) to apply contextual forms and ligatures — and **CJK width**: CJK glyphs are inherently double-width, which breaks monospace grid alignment unless the font enforces a 2:1 ratio.

### Key examples

- **Noto Sans CJK** (Google + Adobe) — the canonical CJK superfamily; variable OTF/TTF per region (SC/TC/JP/KR/HK), with a **Mono** variant that uses half-width ASCII for code alignment. OFL 1.1. Pair with a Latin mono that has a 2:1 CJK ratio (Maple Mono, Sarasa Gothic) so mixed log/agent output stays column-aligned.
- **Noto Naskh Arabic** — modulated Naskh, 1,598 glyphs, 1,122 chars across 6 Unicode blocks; pairs with serif Latin. For UI sans, **IBM Plex Sans Arabic** (OFL) matches Plex's Latin metrics. **Amiri** (OFL) is the calligraphic Naskh choice for body text and Quranic verses; relies on contextual alternates, not encoded ligatures.
- **Noto Color Emoji** — CBDT/CBLC color font, 3,113 glyphs, Unicode 13+; works on Android, Chrome, Windows 10+, Linux with fontconfig tweaking. **OpenMoji** is the open-source monochrome/SVG alternative (OFL/CC-BY-SA). Note: Noto Color Emoji uses CBDT — some older terminals render it as tofu; foot and Kitty support it, Alacritty support is partial.

### Technical details

Arabic is RTL and requires shaping (initial/medial/final/isolated forms, contextual alternates, diacritic stacking). CJK needs both a shaping engine and width discipline: a Latin mono at 0.6 em cell pairs with CJK at 1.2 em to hold the 2:1 ratio. Emoji color fonts (CBDT/COLRv1/SVG) need terminal/editor support — COLRv1 (Noto's newer format) is the modern path. Unicode coverage should be verified per font: Berkeley Mono covers only Basic Latin + Latin-1 Supplement + Latin Extended-A/B — **no CJK, no Arabic, no Cyrillic** — so it cannot be a fleet-wide sole font.

### HUMMBL crosswalk

HUMMBL agents will process multilingual inputs. Standardize a **fallback chain** in every rendering surface: primary mono → `Noto Sans Mono CJK` (region-tagged) → `Noto Naskh Arabic` / `IBM Plex Sans Arabic` → `Noto Color Emoji`. For dashboards, set `font-variant-emoji: emoji` and include `Noto Color Emoji` last in the stack. Reject Berkeley Mono for any surface that may render agent-translated output (insufficient script coverage). Document the 2:1 CJK pairing rule (Maple Mono or Sarasa Gothic) for TUIs that must keep tables aligned with mixed CJK/Latin agent logs.

---

## 9. HUMMBL typography needs

### Overview

HUMMBL is a multi-agent AI fleet: agents write code, emit structured logs, render TUIs, populate dashboards, and present a brand to operators. Typography must serve five distinct surfaces with different constraints, plus a sixth need — **agent identity** — that is novel to a fleet context.

### The five surfaces + agent identity

1. **Code font** — what agents and humans see in editors, diffs, and code artifacts. Requirements: glyph disambiguation, small-size crispness, parseable (ligatures off by default), broad script coverage for multilingual code/comments. → **JetBrains Mono** (default), Iosevka Term (dense logs).
2. **TUI font** — what renders in foot/Alacritty/Kitty for agent TUIs (status panels, task boards, log tails). Requirements: fixed grid, Nerd Font icons, stable codepoints, 2:1 CJK ratio, color emoji support. → **JetBrainsMonoNerdFont** (bundled) + `Symbols Nerd Font Mono` (fontconfig fallback) + Noto CJK/Arabic/Emoji chain.
3. **Dashboard font** — the web UI operators use. Requirements: variable weights, broad script coverage, fast first paint, brand coherence. → **Inter** primary, **Geist Mono** inline code, system-font fallback.
4. **Brand font** — wordmark, marketing, docs. Requirements: signal "infrastructure tool," monospace as brand device, disciplined pairing. → Monospace wordmark (Recursive `MONO=1` or Monaspace Neon), Inter/Geist for prose.
5. **Agent identity typography** — a per-agent-class typographic signal. This is HUMMBL's novel lever: use **Monaspace's five voices** (Neon=system, Argon=analyst, Xenon=knowledge, Radon=creative, Krypton=ops) or **Recursive's `CASL` axis** (linear=strict agents, casual=creative agents) to give each agent class a recognizable type voice in TUI headers and dashboard cards — without commissioning custom faces.

### HUMMBL crosswalk (consolidated)

| Surface | Primary | Fallback | Ligatures | License |
| --- | --- | --- | --- | --- |
| Code (editor/diff) | JetBrains Mono | Iosevka Term | Off (ss19 opt-in) | OFL |
| TUI (terminal) | JetBrainsMonoNerdFont | Symbols Nerd Font Mono → Noto CJK/Arabic/Emoji | Off | OFL + GPL patcher |
| Dashboard (web) | Inter | Geist Mono (code) → system | n/a | OFL |
| Brand (wordmark/docs) | Monaspace Neon / Recursive MONO=1 | Inter | Off | OFL |
| Agent identity | Monaspace ×5 voices OR Recursive CASL axis | — | Per-agent | OFL |

---

## Recommended typography stack for HUMMBL

**Architecture: four layers + agent-identity axis.**

1. **Primary UI sans — Inter (OFL).** Variable, 7 scripts, the Linear-proven default. Used for dashboard chrome, docs, marketing body. Fallback: `-apple-system, Segoe UI, Roboto, Inter, sans-serif`.
2. **Primary mono — JetBrains Mono (OFL).** Fleet default for editors, diffs, code artifacts, TUI base. Ligatures off; expose `ss19` as opt-in "safe ligatures." Fallback: `Iosevka Term` for dense/long-line contexts.
3. **Icon layer — Nerd Fonts (symbol-font + fontconfig on Linux; JetBrainsMonoNerdFont bundled elsewhere).** Pin the Nerd Fonts version in fleet bootstrap; never auto-upgrade without a TUI audit.
4. **Fallback chain for non-Latin — Noto Sans Mono CJK (region-tagged) → IBM Plex Sans Arabic / Noto Naskh Arabic → Noto Color Emoji.** Last in every stack; enforces 2:1 CJK ratio via Maple Mono or Sarasa Gothic where TUI table alignment matters.
5. **Brand + agent-identity axis — Monaspace five voices (OFL) as the default agent-identity system, with Recursive (OFL) as the alternative if a single-file variable brand face is preferred.** Map agent classes to Monaspace families: Neon (system/infra), Argon (analyst/research), Xenon (knowledge/docs), Radon (creative/gen), Krypton (ops/exec). In dashboards, render each agent's header card in its assigned voice; in TUIs, use the voice for the agent's status banner.

**Configuration principles.**
- Ligatures **off by default** across all fleet surfaces; opt-in per agent/user via documented `fontfeatures` strings.
- Variable fonts for web/dashboard; static + Nerd Font patched for terminals.
- One fontconfig profile shared across foot/Alacritty/Kitty: `hintstyle=hintslight`, `rgba=rgb` on low-DPI, greyscale on ≥2x, `dpi-aware=yes`.
- Reject commercial-restricted fonts (Berkeley Mono) for any runtime surface due to EULA terminal-embedding restrictions and insufficient script coverage.
- Pin every font version in the fleet manifest; treat font changes as breaking changes requiring a TUI/dashboard audit.

**Why this stack.** It is entirely OFL-licensed (no commercial EULA risk across embedded terminals, IDEs, web, and redistributable Docker images), covers >220 languages via the Noto/Plex fallback chain, gives every agent a typographic identity without custom typeface commissioning, and matches the visual discipline of the developer-brand references (Linear, Vercel, Stripe) that HUMMBL's audience already reads as "serious infrastructure."

---

## Sources

- JetBrains Mono vs Fira Code vs Cascadia Code (2026) — https://moltamp.com/blog/jetbrains-mono-vs-fira-code-vs-cascadia-2026/
- Best Coding Fonts in 2026 (41 Tested) — FavTutor — https://favtutor.com/best-coding-fonts
- Customizing Your Editor with Better Coding Fonts — OpenReplay — https://blog.openreplay.com/customizing-editor-coding-fonts/
- Fira Code vs JetBrains Mono — DevCrea — https://www.devcrea.com/fira-code-vs-jetbrains-mono
- Cascadia Code vs JetBrains Mono — FontsWiki — https://fontswiki.com/comparisons/cascadia-code-vs-jetbrains-mono-font-family
- Monaspace — GitHub Next — https://github.com/githubnext/monaspace/
- Monaspace site — https://monaspace.githubnext.com/
- Monaspace releases — https://github.com/githubnext/monaspace/releases
- Monaspace v1.400 — https://github.com/githubnext/monaspace/releases/tag/v1.400
- Berkeley Mono — U.S. Graphics — https://usgraphics.com/products/berkeley-mono
- Berkeley Mono Commercial License (PDF) — https://cdn.berkeleygraphics.com/static/legal/licenses/commercial-license.pdf
- Berkeley Mono datasheet (PDF) — https://cdn.berkeleygraphics.com/static/typefaces/berkeley-mono/datasheet/DX-102-10.pdf
- Introducing Berkeley Mono — Neil Panchal — https://neil.computer/notes/introducing-berkeley-mono/
- Systematic literature review on code formatting legibility — JSS — https://dl.acm.org/doi/10.1016/j.jss.2023.111728
- Code comprehension research compendium — Andre Casal — https://github.com/andrecasal/code-comprehension-research-compendium
- The Effect of Richer Visualizations on Code Comprehension — ETH Zürich — https://pm.inf.ethz.ch/publications/AsenovHilligesMueller16.pdf
- Safe stylistic ligatures — JetBrainsMono#287 — https://github.com/JetBrains/JetBrainsMono/issues/287
- Nerd Fonts — ryanoasis/nerd-fonts — https://github.com/ryanoasis/nerd-fonts
- Meslo Nerd Font patched for Powerlevel10k — romkatv/powerlevel10k font.md — https://github.com/romkatv/powerlevel10k/blob/master/font.md
- JetBrainsMonoNerdFonts (auto-built) — https://github.com/Zhaopudark/JetBrainsMonoNerdFonts
- OpenType Design-Variation Axis Registry — Microsoft Learn — https://learn.microsoft.com/en-us/typography/opentype/otspec182/dvaraxisreg
- Variable fonts — MDN — https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fonts/Variable_fonts
- font-variation-settings — MDN — https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/font-variation-settings
- fvar — Font Variations Table — Microsoft Learn — https://learn.microsoft.com/en-us/typography/opentype/otspec181/fvar
- Alacritty subpixel antialiasing issue — https://github.com/alacritty/alacritty/issues/4059
- kitty.conf — https://sw.kovidgoyal.net/kitty/conf/
- Kitty sub-pixel anti-aliasing issue — https://github.com/kovidgoyal/kitty/issues/214
- Alacritty subpixel background correction — https://github.com/alacritty/alacritty/issues/2
- foot.ini(5) — Arch manpages — https://man.archlinux.org/man/foot.ini.5.en
- foot — Codeberg — https://codeberg.org/dnkl/foot
- Inter vs Aktiv Grotesk — FontAlternatives — https://fontalternatives.com/compare/inter-vs-aktiv-grotesk/
- Geist vs Inter — FontFYI — https://fontfyi.com/compare/geist-vs-inter/
- Söhne vs Geist — FontAlternatives — https://fontalternatives.com/compare/sohne-vs-geist/
- Inter vs Söhne — FontAlternatives — https://fontalternatives.com/compare/inter-vs-sohne/
- Recreating Stripe, Linear, Vercel design systems with DESIGN.md — Open Designer — https://opendesigner.io/blog/recreating-stripe-linear-vercel-design-systems-with-design-md
- How Stripe, Linear, and Vercel Ship Premium UI — Mantlr — https://mantlr.com/blog/stripe-linear-vercel-premium-ui
- The Typography Stack That Works Everywhere (2026) — Mantlr — https://mantlr.com/blog/typography-stack-everywhere
- Four design principles behind Stripe, Linear, and Vercel — PixelDarts — https://www.pixeldarts.com/en/post/four-design-principles-behind-stripe-linear-and-vercel
- Linear's Brand System — WeLoveDaily — https://welovedaily.net/projects/linear-brand-system-speed-as-language
- Iosevka — be5invis/Iosevka — https://github.com/be5invis/Iosevka
- Iosevka package list — https://github.com/be5invis/Iosevka/blob/main/doc/PACKAGE-LIST.md
- Maple Mono site — https://font.subf.dev/en/
- Maple Mono — subframe7536/maple-font — https://github.com/subframe7536/maple-font
- Victor Mono — rubjo/victor-mono — https://github.com/rubjo/victor-mono
- Recursive — arrowtype/recursive — https://github.com/arrowtype/recursive/
- Recursive, for Google Fonts — ArrowType — https://www.arrowtype.com/custom/recursive
- Recursive — Google Fonts — https://fonts.google.com/specimen/Recursive
- Recursive Sans & Mono specimen (PDF) — https://www.recursive.design/assets/arrowtype-recursive-sansmono-specimen.pdf
- IBM Plex — IBM/plex — https://github.com/IBM/plex
- IBM Design Language — Typeface — https://www.ibm.com/design/language/typography/typeface/
- Inconsolata — googlefonts/Inconsolata — https://github.com/googlefonts/Inconsolata
- Hack — source-foundry/Hack — https://github.com/source-foundry/Hack
- Source Code Pro — Font Squirrel — https://www.fontsquirrel.com/fonts/source-code-pro
- Noto Sans CJK — notofonts/noto-cjk — https://github.com/notofonts/noto-cjk/blob/main/Sans/README.md
- Noto Emoji — googlefonts/noto-emoji — https://github.com/googlefonts/noto-emoji
- Noto Color Emoji — Google Fonts — https://fonts.google.com/noto/specimen/Noto+Color+Emoji
- Noto Naskh Arabic — Noto docs — https://notofonts.github.io/noto-docs/specimen/NotoNaskhArabic/
- Noto Naskh Arabic — Google Fonts — https://fonts.google.com/noto/specimen/Noto+Naskh+Arabic
- Amiri — aliftype/amiri — https://github.com/aliftype/amiri
- Amiri — Google Fonts — https://fonts.google.com/specimen/Amiri
