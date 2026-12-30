# editorial-design-md

A production-tested, brand-neutral `DESIGN.md` and `starter.css` template for crisp, high-contrast editorial web applications (news feeds, blogs, reading views, mobile shells, and optional admin panels).

Built around warm paper (`#F3F2EE`) and warm charcoal (`#0F0F0D`) surfaces, single-accent discipline, verified WCAG AA/AAA contrast, touch-first sizing, inner focus rings, and zero-jank motion.

- **English:** [DESIGN.md](DESIGN.md)
- **Türkçe:** [DESIGN.tr.md](DESIGN.tr.md)
- **Drop-in CSS:** [starter.css](starter.css)

## Quick Start (60 seconds)

1. Copy `DESIGN.md` (or `DESIGN.tr.md`) and `starter.css` into your project root.
2. Answer the 8 brand questions in **Section 13** (brand name, default theme, accent color, fonts, tone, optional category palette, glass usage, max width).
3. Paste this prompt into your AI coding assistant (Cursor, Antigravity, Claude Code, Codex, etc.):

```text
Follow DESIGN.md as the design contract for this project.
- Keep every [CORE] rule intact (spacing, ≥11px type floor, WCAG contrast, 44px touch targets, inner focus rings, prefers-reduced-motion).
- Replace every [BRAND] token with my values below and keep dark/light contrast ≥4.5:1 (normal text) and ≥3:1 (large text/icons).
- Reuse starter.css variables and classes; do not introduce unapproved colors, nested borders, or decorative drop shadows.

My brand values:
1) Name / domain: ...
2) Default theme & surface warmth: ...
3) Signature accent (light / dark): ...
4) Display & body fonts: ...
5) Voice & form of address: ...
6) Category palette needed?: ...
7) Frosted glass chrome?: ...
8) Breakpoints / max content width: ...
```

## File Structure

```text
editorial-design-md/
├── DESIGN.md       # Full brand-neutral design specification (English, 13 sections)
├── DESIGN.tr.md    # Full brand-neutral design specification (Turkish, 13 sections)
├── starter.css     # Ready-to-use CSS variables, reset, focus, touch, motion & core components
├── README.md       # Usage guide & AI prompt
├── LICENSE         # MIT
└── .gitignore
```

## What Is Included

- Warm paper (light) & warm charcoal (dark) semantic tokens with **Editorial Cobalt** as a replaceable sample accent (`[BRAND]`).
- Pre-calculated **WCAG 2.1 contrast table** covering light and dark modes (6.26:1–18.13:1).
- Matte-velvet card system + restrained frosted glass rules (disabled cleanly on touch devices).
- Complete **layout blueprints** (3-column stream, article reader, mobile bottom bar).
- Optional **admin panel patterns** (single-purpose cards, 4-tier confirmation, responsive tables, KPI tiles).
- Motion curves, `prefers-reduced-motion`, loading/empty/error states, accessibility checklist, and UI microcopy rules.

## License

MIT © 2026 IzzmooPro — free to use, adapt, and share for personal and commercial projects.
