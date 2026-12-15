# Design Reference

A shared creative design reference library for HUMMBL. Contains research
documents analyzing design across domains — games, music videos, architecture,
film, fashion, typography, industrial design, UI/UX, photography, art, and
code aesthetics — with crosswalks to HUMMBL intellectual property.

## Structure

```
design-reference/
  music-videos/        — Directors, visual language, editing techniques
  car-design/          — Automotive design, NFS tuning aesthetics, form language
  ui-ux/               — Interface design, interaction patterns, dashboards
  architecture/        — Spatial design, materials, structural aesthetics
  fashion/             — Style, silhouette, color theory, cultural signaling
  typography/          — Typefaces, lettering, layout, grid systems
  industrial-design/   — Product design, hardware, materials, ergonomics
  game-design/         — Game UI, world design, mechanics-as-aesthetics
  film/                — Cinematography, color grading, framing, editing
  photography/         — Composition, lighting, subject, mood
  art/                 — Painting, sculpture, illustration, mixed media
  code-aesthetics/     — Code as visual artifact, ASCII art, TUI design, generative
```

## Conventions

- Each research doc is a markdown file named `YYYY-MM-DD-topic.md`
- Docs include: source links, visual descriptions, key takeaways, and tags
- Tags connect inspirations to projects (e.g., `#garage`, `#hummbl-omarchy`)
- Images/screenshots stored alongside docs when needed
- Documents may contain HUMMBL IP crosswalks (agent names, fleet structure,
  bus protocol references) — this is a **private** repo for that reason

## Sync

Delta and Anvil both have a clone at `~/PROJECTS/inspiration/`.
Sync via git push/pull.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
