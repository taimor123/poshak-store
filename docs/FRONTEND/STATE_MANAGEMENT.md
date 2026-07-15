# State Management — Poshak

**The server is the source of truth for everything that matters.** Client state is a thin, ephemeral layer for interaction feel. Adding client state requires justifying why the server or URL can't own it.

## Where each kind of state lives

| State | Home | Why |
|---|---|---|
| Catalog, prices, stock | Server (DB → RSC props) | Truth; freshness rules in [CACHING_STRATEGY.md](../PERFORMANCE/CACHING_STRATEGY.md) |
| Cart contents | Server cart (+ localStorage mirror for guests) | [CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md); client shows count optimistically |
| Filters, sort, search, pagination cursor | **URL query params** | Shareable, back-button-safe, SEO ([FILTER_SYSTEM.md](../SEARCH_DISCOVERY/FILTER_SYSTEM.md)) |
| Session/auth | Auth.js cookie | Never duplicated into a store |
| Checkout form draft | react-hook-form + sessionStorage persistence | Survives refresh; dies with tab |
| UI ephemera (drawer open, gallery index, selected size pre-cart, mobile nav) | **Zustand** `ui` store / local `useState` | Disposable; loses nothing if wiped |
| Toasts | Toaster component state | — |
| StoreConfig (thresholds) | Server, cached 60s | Never hard-coded client-side |

## Zustand rules
- One small store: `stores/ui.ts` (`cartCount`, `isCartDrawerOpen`, `isNavOpen`, transient flags). **No domain data** — no product objects, no prices, no cart lines in the store, ever.
- Hydration: server layout renders real `cartCount` into a hydrator client component that seeds the store — no flash of zero.
- Selectors at call sites (`useUi(s => s.cartCount)`) to avoid re-render storms; actions defined in the store, components never `setState` shapes directly.
- Persistence middleware only for the guest cart mirror (`poshak.cart.v1` key, versioned, schema-validated with zod on read — corrupt = discard).

## Optimistic updates (the only three)
1. **Add to cart:** count bumps + drawer opens instantly; server action result reconciles (clamp/error → toast + correction).
2. **Cart line qty change:** line + totals update locally; revert on failure.
3. **Wishlist toggle** (post-launch).
Everything else (checkout, cancellation, admin transitions) is pessimistic: spinner in button, server confirms, UI reflects result. Money and stock states are never optimistic.

## Derived state
Computed at render from source (cart totals from lines, facet counts from server) — never stored twice. If two states can disagree, one of them is a bug.

## Forbidden
Redux/RTK, React Query/SWR (RSC + actions cover it), context for app state, syncing URL ↔ store (URL *is* the store for list state), persisting anything but the guest cart mirror, storing server entities in Zustand.
