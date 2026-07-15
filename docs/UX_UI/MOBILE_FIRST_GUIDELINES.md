# Mobile-First Guidelines — Poshak

The storefront is designed at **360×800 first** and enhanced upward — never desktop-shrunk-down. Breakpoint behavior lives in [RESPONSIVE_STRATEGY.md](RESPONSIVE_STRATEGY.md); this doc is the working method and the mobile-specific rules.

## The method (per feature)
1. Design/build the 360px layout completely — including all UI states — before any `md:`/`lg:` styles.
2. Add breakpoint enhancements as *additions* (`md:grid-cols-3`), never mobile overrides of a desktop base.
3. Verify on a throttled real device profile (4× CPU, Fast 4G) before review — Chrome DevTools "Moto G Power" class.
4. Exception: `/admin` is desktop-first; mobile admin must be *usable* (no horizontal page scroll, tables collapse to cards), not optimized.

## Hard rules

| Area | Rule |
|---|---|
| Touch targets | ≥ 44×44px; ≥ 8px between adjacent targets |
| Thumb zone | Primary action per screen in bottom third (`StickyActionBar`); destructive actions NOT adjacent to primary |
| Typography | Body ≥ 15px; inputs ≥ 16px effective (kills iOS zoom-on-focus); nothing < 13px ever |
| Inputs | Correct `inputmode`/`autocomplete` per field (tel for phone, numeric where digits-only); labels above fields, never placeholder-as-label |
| Overlays | Bottom sheets, swipe-down dismissible, over centered modals; sheet max-height 90dvh with internal scroll |
| Navigation | Burger drawer for categories; search one tap from anywhere; cart badge always visible |
| Gestures | Swipe for gallery and sheet-dismiss only — no custom gestures that fight browser back/scroll |
| Keyboard (soft) | Focused input never hidden under keyboard — scroll-into-view with `space-4` clearance; sticky bars yield while keyboard open |
| Safe areas | `env(safe-area-inset-*)` padding on sticky bars and sheets |
| Data cost | Respect it: responsive srcset, lazy-load below fold, no autoplay video, JS budget per [PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md) |
| Offline/flaky | Actions queue a retry toast on network failure ("Couldn't add — tap to retry"); never silently drop |

## Mobile-specific compositions
- **PDP**: sticky bottom bar = price + Add to Cart; appears after fit zone scrolls past, so the price is always one glance away.
- **Checkout**: summary collapses to a always-visible total row; sections stack with generous `space-8`; Place Order is the sticky bar.
- **Filters**: full bottom sheet with internal facet accordions; Apply button shows result count live ("Show 34 items").
- **Tables** (size chart): horizontal scroll inside the card with edge-fade affordance — the page never scrolls sideways.

## Review gate
A storefront PR isn't reviewable without a 360px screenshot/recording. QA matrix: [QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md) · [RESPONSIVE_STRATEGY.md §Testing](RESPONSIVE_STRATEGY.md).
