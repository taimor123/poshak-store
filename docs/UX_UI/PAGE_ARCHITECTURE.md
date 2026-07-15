# Page Architecture — Poshak

Every page in the product, its purpose, and its composition from shared shells. Screen-level detail: [SCREEN_SPECIFICATIONS.md](SCREEN_SPECIFICATIONS.md). Routes/implementation: [ROUTING_STRUCTURE.md](../FRONTEND/ROUTING_STRUCTURE.md).

## Shells (layout components — built once)

| Shell | Composition | Used by |
|---|---|---|
| `StorefrontShell` | AnnouncementBar + Header (nav/search/cart) + `<main>` + Footer | All customer pages |
| `CheckoutShell` | Minimal header (logo + "secure checkout" + back-to-cart) — no nav, no footer distractions | Checkout only |
| `AccountShell` | StorefrontShell + account sub-nav (Orders / Addresses / Profile) | Account pages |
| `AdminShell` | Sidebar nav + topbar (search, admin identity) + content pane; desktop-first | All `/admin` |
| `AuthShell` | Centered card on `--bg-page`, logo above | Login/register/reset |

## Storefront pages

| Page | Route | Job (one sentence) | Primary action |
|---|---|---|---|
| Home | `/` | Route shoppers into categories/season within one screen | Tap category/hero |
| Category | `/c/[...path]` | Narrow to a shortlist fast | Open PDP |
| Search results | `/search?q=` | Same as category with query context | Open PDP |
| Collection | `/collections/[slug]` | Seasonal edit landing (P1) | Open PDP |
| PDP | `/p/[slug]` | Resolve fit doubt, add to cart | Add to cart |
| Cart | `/cart` | Verify lines, proceed | Checkout |
| Checkout | `/checkout` | Complete purchase in < 2 min | Place order |
| Order confirmed | `/order/confirmed/[no]` | Reassure + set expectations + account nudge | Track order |
| Order tracking | `/order/[no]` | Answer "where is it?" without contacting us | (cancel / return when eligible) |
| Auth | `/login` `/register` `/forgot-password` | Frictionless entry | Submit |
| Account | `/account/orders` `/addresses` `/profile` | Self-serve history & details | — |
| Static | `/about` `/contact` `/shipping-returns` `/privacy` | Trust & policy | — |
| 404 / error | — | Recover, never strand ([EMPTY_LOADING_ERROR_STATES.md](EMPTY_LOADING_ERROR_STATES.md)) | Bestsellers rail |

## Admin pages (`/admin`)

| Page | Job |
|---|---|
| Dashboard | Today's to-do list: confirm / ship / low stock + revenue tiles |
| Products list / edit / new | Catalog CRUD; form switches stitched/unstitched mode by category |
| Inventory | Stock table, adjustment dialog, low-stock filter |
| Orders list / detail | Queue by status tab; detail = items, payment, guarded transitions, packing slip |
| Taxonomy | Categories, attribute sets, size charts |
| Settings | StoreConfig: shipping zones, thresholds, bank details |

## Global architecture rules
1. **Three-tap rule:** home → any purchasable product in ≤ 3 taps (home → category → PDP).
2. **Header is sacred:** logo (home), search, cart with count — present on every storefront page except checkout (focus) at identical positions.
3. **Breadcrumbs** on category + PDP (also feeds SEO `BreadcrumbList` — [STRUCTURED_DATA.md](../SEO/STRUCTURED_DATA.md)); collapse to "‹ Parent" on mobile.
4. **URL carries state** (filters, sort, cursor, search query) — every page state is shareable/restorable ([FILTER_SYSTEM.md](../SEARCH_DISCOVERY/FILTER_SYSTEM.md)).
5. Checkout is a cul-de-sac by design: the only exits are back-to-cart and place-order.
6. Every page declares its four screen states per [UI_STATES.md §Screen-level](../DESIGN_SYSTEM/UI_STATES.md).
