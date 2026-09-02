# TUI / Terminal Design for HUMMBL Agent Interfaces

**Date:** 2026-09-02
**Tags:** `#tui` `#terminal` `#fleet` `#dashboard` `#hummbl-omarchy` `#ui-ux`

---

## Table of Contents

1. [Historical TUI Design](#1-historical-tui-design)
2. [Modern TUI Frameworks](#2-modern-tui-frameworks)
3. [TUI Color Systems](#3-tui-color-systems)
4. [TUI Layout Patterns](#4-tui-layout-patterns)
5. [Notable TUI Applications](#5-notable-tui-applications)
6. [TUI Typography](#6-tui-typography)
7. [Dashboard TUI Patterns](#7-dashboard-tui-patterns)
8. [TUI Accessibility](#8-tui-accessibility)
9. [HUMMBL-Specific TUI Needs](#9-hummbl-specific-tui-needs)
10. [Recommended TUI Stack for HUMMBL](#recommended-tui-stack-for-hummbl)
11. [Sources](#sources)

---

## 1. Historical TUI Design

### Overview

Terminal user interfaces predate graphical interfaces by decades. The foundational abstraction — a character-cell grid addressable via escape sequences — was established by the DEC VT100 (1978) and IBM 3270 (1971). The `curses` library, written by Ken Arnold at UC Berkeley around 1980 to make the roguelike game *Rogue* portable across terminals, became the standard abstraction. It tracks screen state, computes the minimal escape code sequence to update the display, and emits it efficiently — terminal bandwidth was precious in 1980. `ncurses`, its modern descendant, underpins `htop`, `vim`, `mutt`, `tmux`, and essentially every full-screen terminal application of the last forty years.

The IBM 3270 took a different path: a block-mode terminal communicating in structured data streams over SNA/SDLC rather than character-by-character. Its model — form fields, protected/unprotected regions, function keys — heavily influenced mainframe-era "green-screen" design. The evolution from green-screen to modern TUI is layering, not replacement: VT100 escape sequences from 1978 are still sent, `terminfo` databases still negotiate capabilities, and the character-cell grid remains the canvas.

### Key Examples

- **curses / ncurses**: Ken Arnold's original BSD curses (1980) for *Rogue*; Pavel Curtis's `pcurses` clone (1982); Zeyd Ben-Halim's `ncurses` (1993, v1.8.1). ncurses is the approved replacement for 4.4BSD curses, implementing X/Open Curses with wide-character support.
- **IBM 3270**: Block-mode terminal (1971); the 3274 control unit and 3290 display supported multisession operation. The 3270-PC offered screen windowing, keyboard macros, and file transfer — concepts mapping to modern TUI panes and keybindings.
- **VT100**: DEC's 1978 terminal established the ANSI X3.64 escape sequence standard (cursor positioning, color, scroll regions) that every modern terminal emulator still interprets. `ESC [ H` (cursor home) is identical today.

### Technical Details

- **terminfo / termcap**: Capability databases that describe what each terminal supports. `ncurses` queries `terminfo` at runtime; `$TERM` selects the entry (e.g., `xterm-256color`, `tmux-256color`, `foot`, `alacritty`).
- **Escape sequences**: VT100/ANSI sequences — `ESC [ row;col H` (cursor position), `ESC [ n m` (SGR styling), `ESC [ r` (scroll region), `ESC [ ?1049h` (alternate screen buffer). These are the atoms every TUI framework emits.
- **Alternate screen**: `ESC [ ?1049h` / `ESC [ ?1049l` switches to/from a separate buffer so full-screen TUIs don't destroy scrollback. Modern frameworks handle this automatically.
- **Double-buffering**: ncurses maintains an internal screen buffer, diffs it against the desired state, and emits only changed cells — the same technique modern frameworks (Ratatui, Bubble Tea) use.

### HUMMBL Crosswalk

HUMMBL's agent interfaces run in terminals on Delta (Arch/Omarchy, foot terminal) and over SSH to fleet nodes. The historical layering matters: HUMMBL TUIs must work over SSH connections to `hummbl-vps` (1.9G RAM, constrained) and `beachhead`, where bandwidth and rendering efficiency still count. The alternate-screen pattern is essential — fleet dashboards must not destroy operator scrollback when exited. The 3270's block-mode concept (structured data, not character streams) maps to HUMMBL's bus protocol: the TUI is a view layer over structured TSV bus messages, not a raw terminal passthrough.

---

## 2. Modern TUI Frameworks

### Overview

The TUI landscape has undergone a renaissance since 2020. Four frameworks now dominate, each the de facto standard in its language: **Ratatui** (Rust), **Bubble Tea** (Go), **Textual** (Python), and **Ink** (Node.js/React). They've displaced older libraries — cursive, blessed, prompt_toolkit, urwid — by bringing modern software architecture (Elm Architecture, immediate-mode rendering, CSS-like styling, React component models) to the terminal. The choice is mostly determined by language, but the philosophies differ: immediate-mode (Ratatui) gives full control with no built-in event loop; Elm Architecture (Bubble Tea) provides immutable state and message-driven updates; retained-mode with CSS (Textual) offers the most batteries-included widget system; React components (Ink) bring JSX and hooks to the CLI.

### Key Examples

- **Ratatui (Rust)**: Forked from Florian Dehau's `tui-rs` in 2023. As of 2026, v0.31.x with ~14k–22k stars and 2,100+ downstream crates. Immediate-mode rendering: you describe the entire UI every frame. Powers `atuin`, `gitui`, `yazi`, `bottom`, `television`, `bpftop` (Netflix), Amazon Q CLI. v0.30 added `no_std` support and `ratatui::run()` API.
- **Bubble Tea (Go)**: Charm's port of The Elm Architecture (TEA) into Go (2020). ~28k–40k stars. Single immutable model, `update` function producing new model from messages, `view` function rendering model as string. Powers `lazygit`, parts of `gh` CLI, `gum`, `soft-serve`, `agent-dashboard`.
- **Textual (Python)**: Built by Will McGugan (author of Rich). v5.x in 2026, ~28k–34k stars. CSS-like styling (`.tcss`), widget tree, event handlers, async-first. 60+ built-in widgets. Powers `posting` (HTTP client) and `harlequin` (SQL IDE).
- **Ink (React/Node)**: Vadim Demedes's React-for-CLIs. JSX and hooks; virtual DOM diff. Powers Claude Code, GitHub Copilot CLI, Gatsby CLI. ~14k stars, 3.9k downstream deps.

### Technical Details

| Dimension | Ratatui | Bubble Tea | Textual | Ink |
|---|---|---|---|---|
| Language | Rust | Go | Python | JS (React) |
| Render model | Immediate | Immediate (TEA) | Retained (CSS) | Component (React) |
| Layout | Constraint-based | Flexbox (Lip Gloss) | CSS Grid + flexbox | Yoga flex |
| Built-in widgets | ~15–20 | ~12 (Bubbles) | 60+ | 6 (+12 @inkjs/ui) |
| Async | `tokio` (manual) | `tea.Cmd` | `async def` native | async/await |
| Dependencies | 1+ (crossterm) | 0 (pure Go) | Many (Rich) | Many (React, Yoga) |

- **blessed-contrib (Node)**: Older Node.js dashboard library extending `blessed` with `drawille`-based widgets (line charts, bar charts, maps, gauges, donuts, sparklines, tables, trees, markdown). `npm install blessed blessed-contrib`. Largely superseded by Ink for new projects.
- **crossterm**: Cross-platform terminal manipulation library used by Ratatui and many Rust TUIs for input handling and raw mode. Pure Rust, no C dependencies.

### HUMMBL Crosswalk

HUMMBL's fleet is polyglot (Python skills, Go tooling, Rust for performance-critical paths). Framework choice should follow implementation language:
- **Fleet dashboard / bus monitor** (high-frequency, many panes): **Ratatui** — immediate-mode with double-buffering is optimal for real-time dashboards; Rust's performance matters when rendering 20+ agents at 10fps over SSH.
- **Car spec builder / governance receipt browser** (form-heavy, widget-rich, lower frequency): **Textual** — CSS-like styling and 60+ widgets make complex forms fast to build; Python integrates with HUMMBL's skill ecosystem.
- **Quick CLI tools / prompts**: **Bubble Tea** via `gum`-style components — Go tooling is already part of the fleet.
- **Node-based tooling**: **Ink** if a component must live in the Node ecosystem; otherwise prefer the above.

---

## 3. TUI Color Systems

### Overview

Terminal color is a three-generation layered system: ANSI 16-color (1980s), 256-color indexed (1990s), and truecolor / 24-bit (2000s). Each adds capability without breaking the previous. Almost every modern terminal supports truecolor, but applications must detect capability and degrade gracefully — naive truecolor on an older terminal produces mojibake. The `COLORTERM` environment variable signals 24-bit support; `NO_COLOR` signals the user wants no color. Color scheme formats vary by terminal (TOML for Alacritty/foot, conf for Kitty, plist for iTerm2), but community themes like Catppuccin and Dracula provide ports across all major terminals.

### Key Examples

- **ANSI 16-color**: 8 standard + 8 bright colors via SGR codes 30–37 (foreground), 40–47 (background), 90–97 (bright fg), 100–107 (bright bg). Maximum compatibility; the user's terminal theme wins. Can't pin specific shades.
- **256-color**: SGR `38;5;n` (foreground) / `48;5;n` (background), where n is 0–255. The palette is 16 ANSI + 216 colors on a 6×6×6 cube (steps of 51: 0, 95, 135, 175, 215, 255) + 24 grayscale. Nearly universal support since 1999.
- **Truecolor (24-bit)**: SGR `38;2;R;G;Bm` (foreground) / `48;2;R;G;Bm` (background). 16.7M colors, no palette indirection. Supported by iTerm2, Ghostty, Kitty, WezTerm, Alacritty, Windows Terminal, modern xterm, GNOME Terminal. Main exceptions: older macOS Terminal.app and some minimal emulators.
- **Catppuccin**: Four-palette theme (Latte/light, Frappé, Macchiato, Mocha) with ports to Alacritty (TOML), Kitty, iTerm2, foot, WezTerm, Ghostty, and more. The Mocha palette defines specific hex values: `#1e1e2e` (base/bg), `#cdd6f4` (text/fg), `#f38ba8` (red), `#a6e3a1` (green), `#f9e2af` (yellow), `#89b4fa` (blue), `#cba6f7` (mauve).

### Technical Details

- **Detection**: Check `COLORTERM=truecolor` (set by Kitty, Foot, WezTerm, iTerm2, GNOME Terminal ≥3.36, Alacritty). Check `NO_COLOR` (any value → disable color). Check `$TERM` for `*-256color` suffix. Tier-based rendering: detect at startup, emit the best tier supported.
- **Escape sequence formats**: Semicolon-separated (`38;2;R;G;B`) is the xterm original with widest support. Colon-separated (`38:2::R:G:B`) is ITU T.416, technically more correct but less supported. Use semicolon.
- **Synchronized output**: `DECSET ?2026h` / `?2026l` — atomic frame rendering to prevent tearing. Supported by iTerm2 (since 3.4.18, 2022), Kitty, WezTerm; emitted automatically by Ratatui, Textual, Bubble Tea.
- **Color scheme formats**:
  - **Alacritty**: TOML (`alacritty.toml`), `[colors.primary]`, `[colors.normal]`, `[colors.bright]` sections. Colors as `#RRGGBB`.
  - **Kitty**: `kitty.conf` with `color0`–`color255`, `foreground`, `background`. `kitty +kitten themes` for management.
  - **foot**: `foot.ini` with `[colors]` section, `foreground`, `background`, `regular0`–`regular7`, `bright0`–`bright7`.
  - **iTerm2**: `.itermcolors` plist (XML) or JSON, importable via Preferences → Profiles → Colors.
- **CIELAB downsampling**: When degrading truecolor to 256/16-color, perceptual color distance (CIELAB) gives better fallbacks than naive RGB distance. Some newer frameworks implement this; Ratatui and Bubble Tea use naive RGB distance.

### HUMMBL Crosswalk

Delta runs foot (locally patched 1.27.0-2). HUMMBL TUIs should:
1. **Detect at startup**: read `COLORTERM`, `NO_COLOR`, `$TERM` (expect `foot` or `foot-256color` on Delta, `xterm-256color` over SSH).
2. **Default to truecolor** on Delta/foot; degrade to 256-color over SSH to constrained hosts.
3. **Adopt Catppuccin Mocha** as fleet TUI theme — ports for foot, Alacritty, iTerm2 cover Delta, Anvil, and remote sessions. Map trust tiers to colors: TRUSTED = green `#a6e3a1`, MEDIUM-HIGH = blue `#89b4fa`, MEDIUM = yellow `#f9e2af`, PROBATIONARY = red `#f38ba8`.
4. **Always pair color with text/icons** — never color as sole signal (accessibility, §8).
5. **Emit synchronized output** (`?2026h`) for frequently-updating dashboard panes to prevent tearing over SSH.

---

## 4. TUI Layout Patterns

### Overview

TUI layout is constraint-based: you divide a rectangular area into sub-rectangles using constraints (fixed lengths, percentages, minimums, fill), then render widgets into each. Unlike web layout (flexbox/CSS Grid with automatic reflow), TUI layout is typically explicit — the developer specifies column widths and row heights, and the framework computes rectangles on the character grid. Common patterns: persistent multi-panel (all panes visible simultaneously), tab-based workspaces (tabs as navigation landmarks, split panes within each), master-detail (left list, right context), and three-column browser (parent / current / preview). Status bars and keybinding footers are near-universal — the goal is zero memorization: available actions are always visible.

### Key Examples

- **Persistent multi-panel (lazygit)**: 5 left panels (status, files, branches, commits, stash) + right detail. All views remain visible simultaneously. Left column acts as selector; right shows context. Contextual keybinding footer updates as focus changes. Popup layering for confirmation dialogs without losing spatial context.
- **Tab-based workspace (gitui / bottom)**: 5 top tabs (Status, Log, Files, Stashing, Stashes) provide persistent navigation landmarks. Each tab is a focused workspace with its own split panes.
- **Three-column browser (yazi / ranger)**: Parent / current / preview. Handles large directories without lag; preview pane shows syntax-highlighted code or image thumbnails in supported terminals.

### Technical Details

- **Ratatui layout**: `Layout::vertical([Constraint::Length(1), Constraint::Min(0), Constraint::Length(1)])` — header (1 row), content (fill), footer (1 row). Constraints: `Percentage(n)`, `Length(n)`, `Min(n)`, `Max(n)`. The 3-row global frame (header/content/footer) is canonical.
- **Multi-panel layouts** (from modelsdev TUI style guide):
  - Percentage 3-column: `20% | 45% | 35%` (sidebar + list + detail)
  - Fixed + Fill 2-column: `Length(32) | Min(0)` (list/detail)
  - Dynamic + Fill 2-column: `Length(computed) | Min(0)` (adaptive list width)
- **Scroll regions**: `ESC [ top;bottom r` sets scroll region; modern frameworks manage internally via double-buffering.
- **Modals/overlays**: Floating content with anchor-based constraints; modal dialogs capture input. Ratatui uses `Clear` widget + `Block` overlay.
- **Status bars**: Left/center/right segments. Keybinding hints update as focus changes.
- **Progress indicators**: `ProgressBar` widgets with Unicode block characters (`█▓▒░`); sparklines for time-series.
- **Navigation keybindings** (canonical): `j`/`↓` next, `k`/`↑` prev, `g` first, `G` last, `Ctrl+d`/`PageDown` page down, `Ctrl+u`/`PageUp` page up, `Enter` drill-in, `Esc` back.

### HUMMBL Crosswalk

HUMMBL's fleet dashboard should use the **persistent multi-panel pattern** (all agents visible simultaneously, like lazygit but for agent state). Recommended layout:
```
┌─────────────────────────────────────────────────┐
│ HUMMBL Fleet Dashboard          [F1]Help [q]Quit │ ← header (1 row)
├──────────┬──────────────────────┬────────────────┤
│ Agents   │ Selected Agent       │ Bus Monitor    │
│ (list)   │ (detail)             │ (live tail)    │
│ 20%      │ 45%                  │ 35%            │
├──────────┴──────────────────────┴────────────────┤
│ j/k navigate · Enter inspect · L logs · S SSH    │ ← footer (1 row)
└─────────────────────────────────────────────────┘
```
The **tab-based workspace** pattern fits HUMMBL's multiple viewer needs (Fleet / Bus / Cars / Sessions / Governance as tabs, each with internal splits). The **three-column browser** maps to the governance receipt browser (category / receipt list / receipt detail).

---

## 5. Notable TUI Applications

### Overview

The modern TUI ecosystem is rich with reference implementations. Studying these applications reveals proven patterns for system monitoring, git workflows, file management, Kubernetes management, and editor design — each demonstrating a different layout philosophy and interaction model.

### Key Examples

- **htop**: Cross-platform interactive process viewer. Scrollable process list, system-wide info (load average, swap, CPU bars), configurable display, interactive sort/filter. Keys: `/` search, `\` filter, `t` tree view, `k` kill, `F1` help. The canonical "one screen, everything visible" system monitor.
- **btop**: Rebuilds `top` from scratch. One screen: CPU load, per-core utilization, memory, disk I/O, network traffic, processes — with Unicode block-character graphs. In-app config, multiple themes, toggleable panels.
- **lazygit**: Simple terminal UI for git. Visual staging (individual lines), interactive rebase, cherry-pick, bisect, branch management. The defining multi-panel TUI.
- **helix**: Post-modern modal text editor (Rust). Kakoune-inspired: multiple selections, built-in LSP, tree-sitter syntax. No plugins required.
- **k9s**: Real-time Kubernetes cluster TUI. Multi-context, aliases, live log tailing, port-forwarding, YAML inspection. Master list + detail tabs with live ASCII resource graphs.
- **gh-dash**: GitHub PR/issue dashboard TUI. Configurable views, filters, PR reviews from the terminal.
- **yazi**: Rust file manager. Three-column layout (parent/current/preview), image previews in Kitty/WezTerm/iTerm2, fuzzy search, async I/O.
- **gdu**: Fast disk usage analyzer (Rust/Go). Interactive directory navigation with parallel traversal.

### Technical Details

- **htop**: C, ncurses. Build-time options for hwloc, libsensors, Performance Co-Pilot, delay accounting. `pcp-htop` variant for distributed monitoring.
- **btop**: C++, custom rendering. Unicode block characters for graphs: `█▓▒░│║╔╗╚╝`. TOML config with theme system.
- **lazygit**: Go, migrating from gocui to Bubble Tea. Configurable external editor, custom commands, worktree support.
- **helix**: Rust, custom rendering. Tree-sitter for syntax, `tokio` for async LSP. No plugins — batteries included.
- **k9s**: Go, `tview`. Aliases system, plugin support via shell commands.
- **yazi**: Rust, Ratatui + `tokio`. Image protocol detection (Kitty, iTerm2 OSC 1337, Sixel) for previews.

### HUMMBL Crosswalk

- **btop → fleet dashboard**: btop's "everything visible" philosophy with Unicode block-character graphs is the model for per-agent CPU/memory/token graphs as inline sparklines or block bars.
- **lazygit → car spec builder**: lazygit's multi-panel layout with contextual keybinding footer maps to a car spec builder: templates (left), spec editor (center), validation results (right).
- **k9s → session lifecycle viewer**: k9s's master-detail with live log tailing and YAML inspection is the model for agent sessions: session list (left) + live transcript/state (right) with tabs.
- **gh-dash → governance receipt browser**: gh-dash's configurable views and filters map to browsing governance receipts (DECISION/BLOCKED/MILESTONE) with filter-by-agent, filter-by-type, and drill-down.

---

## 6. TUI Typography

### Overview

Monospace fonts are the typographic foundation of terminal UIs — every character occupies the same width, enabling instant column alignment. The modern monospace landscape has evolved beyond utility: fonts now include programming ligatures (merging `=>`, `!==`, `>=` into single glyphs), Nerd Font icon glyphs (thousands of icons for file types, git status, etc.), and variable axes (weight, width, slope). Font choice affects readability, information density, and the ability to render icons and box-drawing characters consistently.

### Key Examples

- **JetBrains Mono**: Free, open-source from JetBrains. Increased x-height, optimized character shapes. Includes ligatures (toggleable) and a no-ligature variant (JetBrains Mono NL). Bundled in all JetBrains IDEs. The "balanced choice."
- **Fira Code**: Open-source by Nikita Prokopov. Gold standard for ligature support — 150+ programming ligatures. Nerd Font variant (`FiraCode NF`). Clear character distinction (`1`, `l`, `I` unambiguous).
- **Cascadia Code**: Microsoft's font, default in Windows Terminal. Variants: `Cascadia Code` (ligatures), `Cascadia Mono` (no ligatures), `Cascadia Code NF` (Nerd Font). Its Nerd Font implementation is the starting point for Monaspace's icon alignment.
- **Iosevka**: Open-source by Belleve Invis. "Versatile typeface for code, from code." 6 monospace subfamilies, 9 weights, 2 widths, 3 slopes. Highly customizable — build custom variants with specific ligature sets. Used in Catppuccin's Alacritty screenshots.
- **Monaspace**: GitHub Next's type superfamily. Five variable-axis typefaces (Neon, Argon, Xenon, Radon, Krypton), all metrics-compatible — mix them for "texture healing" (subtle width adjustments improving readability without breaking monospace alignment). Nerd Font variants as of v1.2.
- **Berkeley Mono**: Paid, proprietary. Cult favorite for clean, slightly condensed aesthetic. No ligatures by design.

### Technical Details

- **Ligatures**: OpenType `calt` feature. Enabled in VS Code via `"editor.fontLigatures": true`. Terminal ligature support varies: Kitty, WezTerm, Alacritty, foot support them; some don't.
- **Nerd Fonts**: Patches popular fonts with thousands of icons (Font Awesome, Devicons, Octicons, Powerline symbols). Installed as `JetBrainsMono Nerd Font`, etc. Essential for TUIs displaying file-type icons, git status glyphs, or custom UI icons. Monaspace's Nerd Font variants use Cascadia Code's implementation, with icons resized and centered to match Monaspace's metrics.
- **Box-drawing characters**: `─│┌┐└┘├┤┬┴┼` (light), `━┃┏┓┗┛┣┫┳┻╋` (heavy), `╔╗╚╝║═` (double). Unicode U+2500–U+257F, must render at exactly 1 cell width.
- **Block elements**: `█▓▒░` (U+2580–U+2593) for progress bars and graphs. `▀▄▐▌` for half-blocks (drawille sub-cell resolution).
- **foot config**: `foot.ini` `[main]` section: `font=JetBrainsMono Nerd Font:size=12`.

### HUMMBL Crosswalk

Delta runs foot — font config at `~/.config/foot/foot.ini`. Recommended fleet standard:
1. **Primary: JetBrains Mono Nerd Font** — balanced readability, ligatures (toggleable), Nerd Font icons for agent status glyphs and bus message type indicators.
2. **Alternative: Iosevka Term Nerd Font** — narrower, more information-dense. `Term` spacing variant optimized for terminals.
3. **Define a HUMMBL icon glyph set** using Nerd Font codepoints: agent states (running, blocked, waiting, review), bus message types (DECISION, BLOCKED, MILESTONE), trust tiers. Document the codepoint mapping.
4. **Box-drawing consistency**: light borders (`─│┌┐└┘`) for standard panes, heavy borders (`━┃┏┓┗┛`) for focused/active panes — a visual focus indicator independent of color.

---

## 7. Dashboard TUI Patterns

### Overview

Dashboard TUIs aggregate multiple real-time data streams into a single screen of panels, graphs, and status indicators. The pattern is well-established in system monitoring (btop, htop, Glances) and extended to fleet management (fleettui, agent-dashboard, AgEnD Terminal) and container orchestration (k9s, lazydocker, oxker). Key challenges: concurrent data collection (parallel fetching from all nodes/agents), efficient rendering (double-buffering, synchronized output), and information density without overwhelm (cards vs. table views, filtering, drill-down).

### Key Examples

- **fleettui**: Go + Charm stack. Real-time monitoring of multiple server nodes. Each node as a card with progress bars and status indicators (CPU, RAM, network, uptime, systemd). Compact table view for many nodes. Interactive SSH panel (`S`) and live logs panel (`L`) with follow/pause, filter, wrap mode, yank-to-clipboard. Parallel metric collection via goroutines with long-lived SSH connections. YAML config for metrics and refresh rate.
- **agent-dashboard**: Bubble Tea TUI for monitoring AI coding agents (Claude Code, Codex). Agents grouped by state (blocked, waiting, running, review, PR, merged). Live tmux pane capture via `tmux capture-pane`. Subagent tree, conversation history, split-pane diff viewer. Per-agent token/cost dashboard with rate-limit bars. Search palette (`/`) resumes orphaned sessions. Full GitHub PR workflow from the TUI.
- **claude-agent-tui**: 5-panel layout — Arena (agent cards), Timeline (event stream), Graph (task tree), Inspector (event details), Footer (metrics). Live monitoring via fsnotify. JSONL replay with original timing. 12 agent role colors, 6 state indicators. Ring buffer (10K events). Circuit breaker with exponential backoff. PII redaction.

### Technical Details

- **Data collection**: Parallel fetch via goroutines (Go) or `tokio::spawn` (Rust). fleettui reuses SSH connections. File watching via `fsnotify`/`inotify` for real-time event detection. Ring buffers (fixed-size circular, claude-agent-tui uses 10K events) prevent unbounded memory growth.
- **Rendering**: Cards (one per entity, bordered with progress bars) for <20 entities; table/list view for many. `Tab` toggles between card and table views (fleettui).
- **Log aggregation**: Multiplexed live tail. `hl` piping for colored output. `/` substring filter, `g`/`G` top/bottom, `y` yank via OSC-52.
- **Refresh rates**: Configurable (fleettui defaults 5s). Balance freshness vs. SSH/host load.
- **State grouping**: agent-dashboard groups agents by state (blocked, waiting, running, review, PR, merged) — immediately shows "what needs attention."

### HUMMBL Crosswalk

HUMMBL's fleet dashboard should combine patterns from all three examples:
1. **Agent cards view** (fleettui pattern): one card per agent (devin, codex, opencode, claude-code, apex, nexus, hermes, pi, kai, gemini, agy) showing trust tier, current state, host, last bus message timestamp, token/cost. Color-coded by trust tier (Catppuccin mapping).
2. **State grouping** (agent-dashboard pattern): agents grouped by state — `running`, `blocked`, `waiting`, `idle`, `offline` — so the operator immediately sees what needs attention.
3. **Bus monitor panel** (claude-agent-tui timeline pattern): live tail of the coordination bus, filtered by agent or message type. Ring buffer (10K messages). Highlighting for message types (DECISION, BLOCKED, STATUS).
4. **Parallel collection**: fetch agent state from all fleet hosts concurrently via SSH (Delta → anvil, hummbl-vps, beachhead, slate). Reuse SSH connections. 5s refresh default.
5. **Drill-down**: `Enter` on an agent → session lifecycle viewer; `L` → live logs; `S` → SSH to host.

---

## 8. TUI Accessibility

### Overview

TUI accessibility is an emerging but critical concern. Terminal UIs have inherent advantages: a character grid is inherently more screen-reader-friendly than a visual layout, keyboard navigation is the default, and there are no mouse-keyboard mode switches. But TUIs also create barriers: color is often the sole signal for state, low-contrast themes are common, and animations can cause vestibular issues. Modern frameworks are beginning to address this with accessibility trees (ARIA-like semantic descriptions), high-contrast modes, reduced-motion toggles, and WCAG contrast checking. The `NO_COLOR` environment variable is a baseline accessibility signal.

### Key Examples

- **FrankenTUI `ftui-a11y`**: An accessibility layer that lets widgets describe themselves to screen readers via an ARIA-like tree of nodes, rebuilt each render pass and diffed. 23 `A11yRole` variants (Button, TextInput, Checkbox, RadioButton, Slider, Tab, MenuItem, Window, Dialog, List, Table, Label, ProgressBar, ScrollBar, etc.). `A11yRole::is_interactive()` returns true for focusable roles. Opt-in — widgets that don't implement `Accessible` are treated as presentational. Includes an accessibility panel demo with high-contrast, reduced-motion, and large-text toggles, plus a WCAG contrast checker.
- **GitHub TUIKit foundations**: Documents accessibility as a first-class concern. Key principles: "A character grid is inherently more screen-reader friendly than a visual layout." "Avoid using color as the only signal. Pair it with text, icons, or patterns." Covers screen readers, keyboard navigation, and contrast.
- **ricecoder-tui accessibility module**: Provides `ScreenReaderAnnouncer` for state changes, `FocusManager` for keyboard navigation, `KeyboardNavigationManager`, `AccessibilityConfig` with high-contrast mode and animation controls, `TextAlternative` for visual elements.

### Technical Details

- **Screen reader compatibility**: Terminal screen readers (Orca on Linux, NVDA on Windows) read text content. Alternate screen buffer can be problematic — inline mode (UI at top/bottom while logs scroll above) is more compatible.
- **Keyboard navigation**: Full functionality without mouse is the TUI default. Canonical: `j`/`k`/`h`/`l` (vim-style), `Tab` between panels, `Enter` select, `Esc` back. Focus indicators must be visible (border style, not just color).
- **Color blindness**: ~8% of men have color vision deficiency. Never color as sole signal. Pair red/green with text ("FAIL"/"OK") or icons (✗/✓). Catppuccin's palette is designed with color-blind-considerate contrast.
- **High-contrast mode**: Toggle to maximally-contrastive palette (black/white or high-contrast ANSI 16). Detectable via environment or runtime toggle.
- **Reduced motion**: Respect `NO_COLOR`. Provide reduced-motion mode disabling animations, blinking cursors, spinning spinners.
- **WCAG contrast**: WCAG 2.1 AA requires 4.5:1 for normal text, 3:1 for large text. FrankenTUI's contrast checker computes ratios against the active theme.
- **OSC 133 / accessibility zones**: Some terminals support semantic zones via OSC 133 sequences.

### HUMMBL Crosswalk

HUMMBL TUIs must be accessible to the operator and any fleet agent consuming TUI output programmatically:
1. **Never color-only signals**: Trust tier shown as both color AND text label. Agent state shown as color AND icon AND text.
2. **High-contrast mode**: `--high-contrast` flag; respect `NO_COLOR`. Fall back to ANSI 16.
3. **Keyboard-first**: Every action reachable via keyboard. In-app help (`?`/`F1`). Status bar shows context-relevant keybindings.
4. **Focus indicators**: Border style (heavy vs. light) for focus, not just color — helps over SSH where color degrades.
5. **Reduced motion**: Disable spinner animations and blinking. Sparklines and graphs static.
6. **Screen reader testing**: Test with `orca` on Delta or ensure all state is conveyed in text.

---

## 9. HUMMBL-Specific TUI Needs

### Overview

HUMMBL requires five distinct TUI surfaces, each purpose-built for managing a multi-agent AI fleet with a coordination bus, car-based task specifications, session lifecycles, and governance receipts. Each has different update frequencies, interaction modes, and data shapes.

### Agent Fleet Dashboard

- **Purpose**: Real-time overview of all fleet agents across all hosts.
- **Data**: Agent name, trust tier, current state, host, last bus message, token/cost, session count.
- **Layout**: Persistent multi-panel — left: agent list grouped by state; center: selected agent detail; right: bus monitor live tail; bottom: keybinding footer.
- **Framework**: Ratatui (Rust) — performance for 11+ agents at 5s refresh over SSH.
- **Keys**: `j/k` navigate, `Enter` inspect, `L` logs, `S` SSH to host, `r` refresh, `/` filter, `q` quit.

### Bus Protocol Monitor

- **Purpose**: Live tail and search of the coordination bus (`messages.tsv` on hummbl-vps).
- **Data**: Bus messages (timestamp, from, to, type, message). Types: PROPOSAL, ACK, STATUS, SITREP, BLOCKED, DECISION, QUESTION, MILESTONE, SKILL_INVOKE.
- **Layout**: Full-screen log with filter bar, color-coded by type, ring buffer (10K).
- **Framework**: Ratatui (standalone) or embedded in fleet dashboard.
- **Keys**: `/` filter, `f` follow, `g/G` top/bottom, `y` yank, `Enter` expand.

### Car Spec Builder

- **Purpose**: Interactive construction of "car" specifications (HUMMBL's task spec format).
- **Layout**: Three-panel — templates | editor | validation.
- **Framework**: Textual (Python) — form-heavy, widget-rich, CSS styling.
- **Keys**: `Tab` panels, `Enter` edit, `Ctrl+s` save, `Ctrl+v` validate, `?` help.

### Session Lifecycle Viewer

- **Purpose**: View/manage agent sessions — creation, state, transcript, termination, orphan recovery.
- **Layout**: Master-detail — left: session list; right: tabs (Transcript | State | Bus | Metrics).
- **Framework**: Ratatui — live transcript rendering needs performance (k9s model).
- **Keys**: `j/k` navigate, `Tab` tabs, `Enter` transcript, `Ctrl+r` resume orphan, `K` kill (confirm).

### Governance Receipt Browser

- **Purpose**: Browse/search governance receipts — DECISION, BLOCKED, MILESTONE with full context and audit trail.
- **Layout**: Three-column browser (category | list | detail). Filter by agent, type, date. Full-text search.
- **Framework**: Textual (Python) — table widgets, filtering, search.
- **Keys**: `j/k` navigate, `Enter` view, `/` search, `f` filter, `y` yank ID, `q` back.

---

## Recommended TUI Stack for HUMMBL

### Frameworks

- **Primary — Ratatui (Rust)**: For the fleet dashboard, bus protocol monitor, and session lifecycle viewer. Immediate-mode rendering with double-buffering is optimal for 5–10fps dashboards over SSH. Use `crossterm` for input, `tokio` for async SSH/data collection.
- **Secondary — Textual (Python)**: For the car spec builder and governance receipt browser. 60+ widgets and CSS-like styling for form-heavy surfaces. Integrates with HUMMBL's Python skill ecosystem.

### Color

- **Detection**: Tier-based — check `COLORTERM`, `NO_COLOR`, `$TERM` at startup. Truecolor on Delta (foot), degrade to 256-color over SSH.
- **Theme**: Catppuccin Mocha. Semantic mapping: TRUSTED `#a6e3a1`, MEDIUM-HIGH `#89b4fa`, MEDIUM `#f9e2af`, PROBATIONARY `#f38ba8`, DECISION `#cba6f7`, BLOCKED `#f38ba8`, STATUS `#89dceb`.
- **Synchronized output**: Emit `?2026h`/`?2026l` for dashboard panes.

### Typography

- **Font**: JetBrains Mono Nerd Font (primary), Iosevka Term Nerd Font (alternative).
- **Icons**: Define HUMMBL Nerd Font glyph set for agent states, bus types, trust tiers.
- **Borders**: Light for unfocused panes, heavy for focused — color-independent focus indicator.

### Layout

- **Fleet dashboard**: Persistent multi-panel (20% | 45% | 35%). Header (1 row) + content + footer (1 row).
- **Bus monitor**: Full-screen log with filter bar, ring buffer (10K).
- **Car spec builder**: Three-panel (templates | editor | validation).
- **Session viewer**: Master-detail with tabs (Transcript | State | Bus | Metrics).
- **Governance browser**: Three-column (category | list | detail).

### Accessibility

- Never color-only signals — pair with text and icons.
- `--high-contrast` flag; respect `NO_COLOR`. Reduced-motion mode.
- Heavy/light border focus indicators. In-app help (`?`/`F1`). Full keyboard navigation.

### Terminal Target

- **Primary**: foot on Delta. Config at `~/.config/foot/foot.ini`.
- **SSH**: `xterm-256color` fallback. Detect truecolor per-host.
- **Testing**: Validate on foot, Alacritty, Kitty, and SSH to hummbl-vps.

---

## Sources

- ncurses — Wikipedia: https://en.wikipedia.org/wiki/NCurses
- curses library — Wikipedia: https://en.wikipedia.org/wiki/Curses_%28programming_library%29
- NCURSES FAQ: https://invisible-island.net/ncurses/ncurses.faq.html
- The Curses Library — VT100 Incantations: https://www.igoroseledko.com/blog-post/the-curses-library-terminal-uis-powered-by-ancient-vt100-incantations/
- Evolution of the IBM 3270: https://bitsavers.org/pdf/ibm/3270/history/Evolution_of_the_3270_CW_Jan1985.pdf
- TUI Renaissance 2026 — Deep Dive: https://www.youngju.dev/blog/culture/2026-05-14-tui-development-ratatui-bubbletea-ink-textual-terminal-ui-renaissance-deep-dive-2026.en
- Terminal Renaissance — Production TUIs: https://blog.teliaz.com/2026/08/14/the-terminal-renaissance-building-production-tuis-with-bubble-tea-ratatui-and-textual/
- ratatui vs bubbletea vs textual: https://wiki.charleschen.ai/ai/processed/wiki/llm-core/cli/comparisons/ratatui-vs-bubbletea-vs-textual
- Terminal Color Fundamentals — Terminfo.dev: https://terminfo.dev/fundamentals/color-fundamentals
- 24-bit truecolor — Terminfo.dev: https://terminfo.dev/extensions/24-bit-truecolor
- iTerm2 ANSI escape code support: https://ansicode.eversources.app/en/terminal/iterm2
- Alacritty Feature Support — Terminfo.dev: https://terminfo.dev/terminals/alacritty
- True Color, Image Protocols: https://linuxjunkies.org/guides/terminal-true-color-and-images
- Terminal.Gui common patterns: https://github.com/tui-cs/Terminal.Gui/blob/develop/.claude/cookbook/common-patterns.md
- modelsdev TUI style guide: https://docs.rs/crate/modelsdev/latest/source/.claude/rules/tui-style-guide.md
- hyperskills TUI app-patterns: https://github.com/hyperb1iss/hyperskills/blob/main/skills/tui-design/references/app-patterns.md
- htop — GitHub: https://www.github.com/htop-dev/htop
- lazygit — GitHub: https://github.com/jesseduffield/lazygit
- helix editor — GitHub: https://github.com/helix-editor/helix/
- Best TUI Apps for Linux (2026): https://www.thetechbasket.com/best-tui-apps/
- JetBrains Mono — GitHub: https://github.com/JetBrains/JetBrainsMono/
- Cascadia Code — GitHub: https://github.com/microsoft/cascadia-code
- Iosevka — GitHub: https://github.com/be5invis/Iosevka
- Monaspace — GitHub: https://github.com/githubnext/monaspace
- Customizing Editor Coding Fonts: https://blog.openreplay.com/customizing-editor-coding-fonts/
- fleettui — GitHub: https://github.com/JustAlternate/fleettui
- agent-dashboard — GitHub: https://github.com/bjornjee/agent-dashboard
- AgEnD Terminal TUI: https://github.com/suzuke/agend-terminal/blob/6ee09c14/docs/FEATURE-tui.md
- claude-agent-tui — GitHub: https://github.com/tmdry4530/claude-agent-tui
- FrankenTUI accessibility tree: https://docs.frankentui.com/a11y-i18n/a11y-tree
- ftui-a11y — Docs.rs: https://docs.rs/crate/ftui-a11y/latest
- GitHub TUIKit foundations: https://github.com/github/TUIKit/blob/main/docs/foundations.md
- ricecoder-tui accessibility: https://docs.rs/ricecoder-tui/latest/ricecoder_tui/accessibility/index.html
- blessed-contrib — npm: https://www.npmjs.com/package/blessed-contrib
- blessed — GitHub: https://github.com/chjj/blessed
- Catppuccin for Alacritty: https://github.com/catppuccin/alacritty/
- Alacritty theme format — DeepWiki: https://deepwiki.com/alacritty/alacritty-theme/3.1-theme-file-format
- alacritty-theme — GitHub: https://github.com/alacritty/alacritty-theme
- Tinted Terminal theming: https://github.com/cmorgannorris/tinted-terminal
- alacritty(5) — Arch man pages: https://man.archlinux.org/man/extra/alacritty/alacritty.5.en
