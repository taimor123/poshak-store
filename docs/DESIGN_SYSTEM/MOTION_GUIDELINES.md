# Motion Guidelines — Poshak

Motion is functional: it explains where things came from and confirms what happened. Poshak's brand is "measured grace" — movement is small, quick, and settled. Nothing bounces, nothing floats endlessly.

## Tokens ([DESIGN_TOKENS.md](DESIGN_TOKENS.md))

| Token | Value | Use |
|---|---|---|
| `duration-fast` | 120ms | Hovers, presses, toggles, chip selection |
| `duration-base` | 200ms | Drawers, dropdowns, toasts, accordion, fades |
| `duration-slow` | 320ms | Bottom sheets, modals, page-level reveals |
| `ease-standard` | cubic-bezier(0.2,0,0,1) | Anything entering AND leaving (default) |
| `ease-out` | cubic-bezier(0,0,0.2,1) | Entrances (drawer in, toast in) |

## What animates

| Pattern | Spec |
|---|---|
| Mini-cart drawer / filter sheet | Slide from edge, `duration-slow` + `ease-out`; scrim fades `duration-base`; exit reverses at `duration-base` |
| Add-to-cart confirm | Button label → spinner (fast); on success, cart badge count ticks with a single 1.1× scale pulse (fast). No flying-product animation. |
| Toast | Slide+fade up from bottom, `duration-base`; auto-dismiss 4s; exit fade `duration-fast` |
| Accordion (filters, footer mobile) | Height auto-animate `duration-base`; chevron rotates in sync |
| Size chip / radio selection | Background/border transition `duration-fast` — instant feel |
| Skeletons | Shimmer sweep 1.6s linear infinite; skeleton→content swap is a `duration-base` fade (no layout shift, containers pre-sized) |
| Image gallery | Native swipe momentum; desktop thumb-switch cross-fades `duration-base` |
| Order status timeline | Current-step dot: gentle 2s opacity pulse — the only ambient animation in the product |

## What never animates
Prices and money values (they update instantly — animating money reads as manipulation) · form validation errors (appear immediately) · page navigations (no route transition theatrics; speed IS the transition) · product card hover beyond a `duration-fast` shadow/scale-1.01 lift · anything looping for decoration (except skeleton shimmer + timeline pulse above).

## Rules
1. **`prefers-reduced-motion: reduce`** collapses all transforms/slides to opacity fades ≤ 120ms and stops shimmer/pulse. Non-negotiable, tested in QA ([QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md)).
2. Animate only `transform` and `opacity` (compositor-friendly); never `width/height/top` except the accordion pattern, which uses the FLIP technique or `grid-template-rows` trick.
3. Motion never blocks: a user can tap through/into a drawer before its entrance finishes.
4. One orchestrated moment per view maximum; if two things move at once, they share one duration and easing.
5. Implementation: CSS transitions first; `framer-motion` only where CSS can't express it (accordion FLIP, drag-to-dismiss sheets) — it's already in the bundle budget, add nothing else.
