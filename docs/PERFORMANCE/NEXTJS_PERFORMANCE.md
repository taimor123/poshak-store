# Next.js Performance — Poshak

Framework-level tactics that keep the budgets ([PERFORMANCE_BUDGET.md](PERFORMANCE_BUDGET.md)) met. Caching policy proper: [CACHING_STRATEGY.md](CACHING_STRATEGY.md).

## Rendering & streaming
- Catalog surfaces ISR/tag-cached → most requests are edge HTML hits (TTFB budget met by not computing).
- **Streaming with Suspense:** shell + above-fold render first; related-products/recently-viewed rails stream behind skeletons — LCP never waits for a rail.
- `loading.tsx` skeletons everywhere async ([EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md)); zero-shift swap is a CLS budget line.
- Parallel data: `Promise.all` in page loaders; React `cache()` dedupes shell queries (nav categories fetched once per request, not per component).

## JS discipline (how ≤ 170 KB stays true)
- Server components by default; the client-component list is short and known ([COMPONENT_ARCHITECTURE.md §rule 5](../FRONTEND/COMPONENT_ARCHITECTURE.md)) — new `'use client'` files get review scrutiny.
- Dynamic import for interaction-gated weight: gallery lightbox/zoom, admin chart tiles, the filter sheet's facet internals — loaded on intent, not on page load.
- Per-icon lucide imports ([ICONOGRAPHY.md](../DESIGN_SYSTEM/ICONOGRAPHY.md)); no moment/lodash-class libraries (date-fns-tz only, tree-shaken); `size-limit` diff on every PR.
- framer-motion only where CSS can't ([MOTION_GUIDELINES.md](../DESIGN_SYSTEM/MOTION_GUIDELINES.md)) and only inside dynamically-imported islands.

## Assets
- Fonts: next/font self-hosted, variable, latin subset, `display:swap`, preloaded — one round trip, no CLS from font swap (fallback metrics tuned via `adjustFontFallback`).
- Images: next/image + Cloudinary loader, width buckets, priority only on the LCP element ([IMAGE_OPTIMIZATION.md](../MEDIA/IMAGE_OPTIMIZATION.md)).
- `next/script` unused at launch (zero third-party) — if ever added: `strategy="lazyOnload"` minimum bar.

## Navigation feel
- `<Link>` prefetch default on viewport for cards (catalog → PDP is the hot path); prefetch disabled on admin tables (hundreds of rows of links = wasted work).
- Router cache + tag revalidation give back/forward instant restores; scroll restoration verified on category ↔ PDP loops (cursor URLs — [FEATURE_SPECIFICATION.md §1.1](../PRODUCT/FEATURE_SPECIFICATION.md)).
- Optimistic UI on the three sanctioned actions ([STATE_MANAGEMENT.md §Optimistic](../FRONTEND/STATE_MANAGEMENT.md)) — perceived speed where real speed is impossible.

## Build & runtime hygiene
`next build` output reviewed on release: route sizes, first-load JS table · no `force-dynamic` without justification comment · middleware kept trivial (runs on every request) · Node runtime pinned for data routes; edge only where stateless ([NODEJS_GUIDELINES.md](../BACKEND/NODEJS_GUIDELINES.md)).
