# AGENTS.md — hummbl-io/design-reference

## Project

**hummbl-io/design-reference** — HUMMBL creative design reference library.
Research documents analyzing design across domains (games, music videos,
architecture, film, fashion, typography, industrial design, UI/UX, photography,
art, code aesthetics) with crosswalks to HUMMBL intellectual property.

## Visibility

**Private repo.** Documents may contain HUMMBL IP crosswalks including agent
names, fleet host names, internal paths, trust tier names, bus protocol
references, and skill/MCP counts. Do not publish or share externally without
redaction.

## Scope

- In scope: research documents (`.md`), README, AGENTS.md, .gitignore
- Out of scope: raw media files (images, video, audio) — use URLs in docs
  instead of committing binaries. See .gitignore for blocked extensions.

## Conventions

- **Document naming:** `YYYY-MM-DD-topic.md`
- **Document structure:** title, date, tags, source links, analysis,
  HUMMBL IP crosswalks (where relevant), action items
- **Tags:** connect inspirations to projects (e.g., `#garage`,
  `#hummbl-omarchy`, `#fleet`)
- **Commit format:** Conventional Commits (`docs:`, `feat:`, `fix:`, etc.)
- **Branch naming:** `type/<short-desc>` (e.g., `docs/top-25-games-index`)
- **No binaries:** images/screenshots referenced by URL, not committed
- **No secrets:** no API keys, tokens, passwords, or internal credentials

## Setup

```bash
git clone git@github.com:hummbl-io/design-reference.git
cd design-reference
```

No build step. Documents are plain markdown.

## Sync

Delta and Anvil both maintain clones at `~/PROJECTS/design-reference/`.
Sync via standard git push/pull over Tailscale SSH.

## Fleet Hosts

| Host | Path | Notes |
|------|------|-------|
| delta | `/work/active/design-reference/` | Primary working copy |
| anvil | `C:\Users\Owner\PROJECTS\design-reference\` | Synced via git pull |
