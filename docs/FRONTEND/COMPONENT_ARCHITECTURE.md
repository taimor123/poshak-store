# Component Architecture — Poshak

**The rule: every screen is a composition of reusable components; no page contains one-off styled markup.** If a visual pattern appears once, it's a component candidate; twice, it's a component. This doc defines the layers, module boundaries, and contracts that make that real.

## Layer model (imports flow downward only)

```
app/ (routes)            pages compose features + shells; near-zero own markup
  ↓
components/features/     feature modules: self-contained slices (cart, checkout, pdp, admin-orders…)
  ↓
components/commerce/     domain components reused across features (ProductCard, PriceBlock, SizeSelector…)
  ↓
components/ui/           primitives (Button, Input, Sheet, Badge… — shadcn-derived, token-styled)
  ↓
lib/ (pure)              money, validation, utils — no JSX
```

- A layer may import from layers **below it only**. `ui/` imports nothing above `lib/`. Two features never import each other — shared logic gets promoted down a layer.
- Shells (`StorefrontShell`, `AdminShell`… — [PAGE_ARCHITECTURE.md](../UX_UI/PAGE_ARCHITECTURE.md)) live in `components/layout/`, same rank as features.

## Feature module anatomy (the reusable-module pattern)

```
components/features/cart/
├── index.ts              ← public API: exports ONLY what pages need (CartPage, MiniCartDrawer)
├── cart-page.tsx
├── mini-cart-drawer.tsx
├── cart-line.tsx          ← internal: not exported, not importable elsewhere
├── use-cart.ts            ← feature hook wrapping store + server actions
└── cart.test.tsx
```

Rules: pages import from `features/*/index.ts` barrels only (enforced by ESLint `no-restricted-imports` on deep paths). Internal files are private. A feature owns its hooks; cross-feature hooks graduate to `lib/hooks/`.

## Component contract (every component in `ui/` and `commerce/`)

1. **Token-only styling** — colors/fonts/spacing via tokens ([DESIGN_TOKENS.md](../DESIGN_SYSTEM/DESIGN_TOKENS.md)); zero literals. Variants via `cva` (class-variance-authority), never prop-driven inline styles.
2. **Typed, minimal props.** Domain components take domain data (`pricePaisa: number`), not pre-formatted strings — formatting happens inside (`PriceBlock` calls `formatPKR`). No `className` pass-through on commerce components except a `class` escape hatch for layout positioning only.
3. **All states implemented** per [UI_STATES.md](../DESIGN_SYSTEM/UI_STATES.md) + skeleton twin exported as `ComponentName.Skeleton`.
4. **No data fetching.** Server components receive data via props from route loaders; client components receive props + server actions ([DATA_FETCHING_STRATEGY.md](DATA_FETCHING_STRATEGY.md)).
5. **Server-first:** a component is a client component (`'use client'`) only if it holds interaction state — and the directive sits on the *leaf*, never on a wrapper that drags a subtree client-side.
6. **Accessibility pattern documented** in [COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md) row before merge.
7. **Composition over configuration:** slots/children over boolean-prop explosions. `ProductCard` takes a `badge` slot, not `showNewBadge` + `showSaleBadge` + …

## Naming & files
`kebab-case.tsx` files, `PascalCase` exports, one primary component per file. Variants co-located. Hooks `use-*.ts`. No `helpers.ts` dumping grounds — name by what it does.

## The catalog is law
[COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md) lists every `ui/` + `commerce/` component. Building an unlisted component = first add it to the doc (props, states, tokens) in the same PR. `/dev/components` renders the entire catalog in all states — it is the living style guide and the design-review surface.

## Reuse decision tree
Need UI → does a `ui/` or `commerce/` component fit? **Use it.** → Almost fits? **Extend it** (new variant in the same file + doc row) — never fork-and-tweak. → Doesn't exist? Is it domain-generic (commerce) or feature-private? Build at the lowest sensible layer. → One-off truly page-specific arrangement? Compose existing pieces inside the feature; still zero raw styling.
