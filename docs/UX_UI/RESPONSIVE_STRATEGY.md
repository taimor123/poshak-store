# Responsive Strategy — Poshak

Mobile-first is literal here: ~80% of Pakistani ecommerce traffic is Android phones on 4G ([PRODUCT_VISION.md §Principles](../PRODUCT/PRODUCT_VISION.md)). Design at 360 px, enhance upward. The admin panel inverts this: desktop-first, functional-not-optimized on mobile.

## Breakpoints (Tailwind defaults, used semantically)

| Token | Width | Meaning |
|---|---|---|
| base | < 640 | Phones — **the design target** |
| `sm` | ≥ 640 | Large phones / small tablets |
| `md` | ≥ 768 | Tablets — layout starts to breathe |
| `lg` | ≥ 1024 | Laptops — desktop nav, multi-column |
| `xl` | ≥ 1280 | Max content width kicks in |

Content max-width: 1280 px, centered, 16 px gutters (24 px ≥ md, 32 px ≥ lg).

## Layout per surface

| Surface | base (mobile) | md | lg+ |
|---|---|---|---|
| Header | Logo + burger + cart icon; search icon expands to full-width bar | same | Full nav bar with category menus, persistent search |
| Home | Stacked: hero banner (4:5 crop), category tiles 2-col, collection rails (horizontal scroll) | tiles 3-col | hero 16:9, tiles 4-col, rails become grids |
| Category grid | **2 columns**, filter/sort in a bottom-sheet | 3 columns | **4 columns**, filters in left sidebar (sticky) |
| PDP | Gallery edge-to-edge swiper → info stacked below; sticky bottom add-to-cart bar (price + button) | gallery 60% width | Two-column: gallery left (sticky), info right; no bottom bar |
| Cart | Full page, line items stacked | same | Two-column: lines left, summary sticky right |
| Checkout | Single column, summary collapsed at top (expandable) | same | Form left, sticky summary right |
| Order tracking | Vertical status timeline | same | same (no need to differ) |
| Admin | Table→card collapse, nav drawer | full tables | Sidebar nav + dense tables — **designed here** |

## Touch & interaction rules

- Touch targets ≥ 44×44 px: size chips, quantity steppers, filter checkboxes, carousel dots.
- Thumb-zone placement: primary actions (add to cart, place order) live in a **sticky bottom bar** on mobile — never require scrolling back up.
- Galleries: swipe with momentum + edge peek of next image; pinch-zoom on PDP images; no hover-dependent anything (hover states are enhancements, `@media (hover: hover)` only).
- Bottom sheets (filters, size chart, mini-cart on mobile) instead of modals — reachable, dismissible by swipe-down, and they preserve scroll position underneath.
- Form inputs: 16 px font (no iOS zoom), correct `inputmode` (`tel` for phone, `numeric` for OTP), autocomplete attributes (`shipping address-line1` etc.).

## Performance = responsiveness (4G budget)

- Images: responsive `srcset` from CDN widths 400/800/1200/1600 ([IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)); `sizes` per grid column count; lazy-load below the fold; cover image of PDP is `fetchpriority=high`.
- LCP target < 2.5 s on 4G / mid-range Android ([PRD §6](../PRODUCT/PRD.md)): SSR everything customer-facing, zero blocking third-party scripts, fonts preloaded + `swap`.
- JS budget: < 170 KB gzipped on storefront routes; carousels and bottom sheets are the only client-heavy components ([FRONTEND_ARCHITECTURE.md](../FRONTEND/FRONTEND_ARCHITECTURE.md)).
- Skeletons for grid/PDP while streaming; no layout shift: image containers pre-sized by 3:4 ratio (CLS < 0.1).

## Responsive content rules

- Banner art ships as crop pairs: 16:9 desktop + 4:5 mobile ([IMAGE_GUIDELINES.md §Non-product](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)); art direction via `<picture>`, not CSS cropping of one asset.
- Tables (measurement charts, admin) scroll horizontally inside their container on mobile with a visible edge-fade affordance — the page never scrolls sideways.
- Truncation tightens on mobile (product names 2-line clamp everywhere; breadcrumbs collapse to "‹ Parent" on base).

## Testing matrix (release gate)

| Device class | Viewport | Must pass |
|---|---|---|
| Small Android (majority) | 360×800, 4× CPU throttle, Fast 4G | Golden path F1 ([USER_FLOWS.md](../PRODUCT/USER_FLOWS.md)), Lighthouse ≥ 85 |
| iPhone SE/13 class | 375×667 / 390×844 | F1 + no input zoom |
| Tablet | 768×1024 | Grid/PDP layouts |
| Laptop | 1366×768 | Full nav, checkout, **entire admin panel** |
