# Design System — Poshak (overview)

The design system is the contract that keeps Poshak's UI consistent, rebrandable from one file, and buildable from reusable parts. This page is the entry point; each area has its own spec.

## The three laws

1. **One theming file.** All colors and fonts resolve to `src/styles/tokens.css` — [DESIGN_TOKENS.md](DESIGN_TOKENS.md). Change the brand there; nowhere else.
2. **Components, not markup.** Screens are compositions of library components — [COMPONENT_LIBRARY.md](COMPONENT_LIBRARY.md) (inventory) + [COMPONENT_ARCHITECTURE.md](../FRONTEND/COMPONENT_ARCHITECTURE.md) (how they're built). A new visual pattern enters the library before it enters a page.
3. **Every state is designed.** Default, hover, focus, active, loading, empty, error, disabled — [UI_STATES.md](UI_STATES.md). A component missing states is unfinished.

## Map

| Spec | Owns |
|---|---|
| [BRAND_GUIDELINES.md](BRAND_GUIDELINES.md) | Personality, voice, imagery direction, logo, don'ts |
| [DESIGN_TOKENS.md](DESIGN_TOKENS.md) | The tokens.css contract — colors, fonts, space, radius, shadow, motion values |
| [COLOR_SYSTEM.md](COLOR_SYSTEM.md) | Palette meaning, usage rules, contrast pairs |
| [TYPOGRAPHY_SYSTEM.md](TYPOGRAPHY_SYSTEM.md) | Families, scale, role rules |
| [SPACING_SYSTEM.md](SPACING_SYSTEM.md) | 4px grid, layout rhythm, component density |
| [ICONOGRAPHY.md](ICONOGRAPHY.md) | Icon set, sizes, usage |
| [MOTION_GUIDELINES.md](MOTION_GUIDELINES.md) | Durations, easings, what animates and what never does |
| [COMPONENT_LIBRARY.md](COMPONENT_LIBRARY.md) | The component inventory and per-component contracts |
| [UI_STATES.md](UI_STATES.md) | State matrix every component must satisfy |
| [../UX_UI/](../UX_UI/) | Page-level: architecture, screen specs, responsive, accessibility |

## Governance

- **Adding a component:** spec it in COMPONENT_LIBRARY.md (props, states, tokens used) → build in `src/components/ui|commerce` → render all states on `/dev/components` → use.
- **Changing a token:** protocol in [DESIGN_TOKENS.md §Change protocol](DESIGN_TOKENS.md).
- **Design review checklist (every PR touching UI):** tokens only (no literals) · library components only · all states present · 360px verified · focus visible · copy per [BRAND_GUIDELINES.md §Voice](BRAND_GUIDELINES.md).
- The homepage mockups in [mockups/](mockups/) are the visual north star for density, warmth, and hierarchy.
