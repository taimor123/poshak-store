# Component Library — Poshak

The storefront and admin build from this inventory — built on **shadcn/ui primitives + Tailwind**, restyled with Poshak tokens ([COLOR_SYSTEM.md](COLOR_SYSTEM.md), [TYPOGRAPHY_SYSTEM.md](TYPOGRAPHY_SYSTEM.md)). Rule: **if a component isn't listed here, propose it in this doc before building it.** No one-off styled divs.

Token source of truth: `src/styles/tokens.css` (colors + type). Components consume semantic tokens only.

## Primitives (shadcn-derived, restyled once)

`Button`, `Input`, `Select`, `Checkbox`, `RadioGroup`, `Textarea`, `Dialog`, `Sheet` (bottom sheet on mobile / side sheet desktop), `Toast`, `Badge`, `Tabs`, `Accordion`, `Skeleton`, `Table`, `DropdownMenu`, `Form` (react-hook-form + zod wiring).

### Button variants
| Variant | Style | Use |
|---|---|---|
| `primary` | `--bg-brand` fill, `--text-on-brand` | One per view: add to cart, place order |
| `secondary` | outline `--border-default`, ink text | Continue shopping, view cart |
| `ghost` | text-only maroon | Tertiary links-as-actions |
| `destructive` | danger fill | Cancel order, delete (admin) |
Sizes `md` 44 px / `lg` 52 px (sticky bars). Loading state = spinner + retained label, disabled while pending.

## Commerce components (custom)

| Component | Contract & rules |
|---|---|
| `ProductCard` | 3:4 image, name (2-line clamp), `PriceBlock`, badge slot. Whole card is the link; no buttons inside (mobile mis-taps). Skeleton twin required. |
| `PriceBlock` | Renders price / sale pair per [TYPOGRAPHY_SYSTEM.md §Prices](TYPOGRAPHY_SYSTEM.md). Props: `pricePaisa, compareAtPaisa?`. Formats PKR internally — **no component formats money itself.** |
| `ProductBadge` | `new / sale / soldout / pieces` variants mapped to badge tokens. Max 2 per card, priority: soldout > sale > new > pieces. |
| `ProductGallery` | Swiper + pinch-zoom + thumbnails (desktop), edge-peek, `fetchpriority=high` on first image. |
| `SizeSelector` | Chip group; states: default / selected / low-stock (with "only N left" hint) / disabled-struck (sold out). Emits `variantId`. Never renders for unstitched ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)). |
| `SizeChartModal` | Resolved measurement table (override-aware), how-to-measure diagram, tolerance note. Bottom sheet on mobile. |
| `FabricContentsTable` | Unstitched PDP: piece / fabric / yardage / detail rows. |
| `FitNote` | Amber-tinted inline note above SizeSelector when `product.fitNote` exists. |
| `QuantityStepper` | 44 px targets, min/max from stock rules ([CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md)), disabled-with-reason tooltip. |
| `CartLine` | Thumb, name, variant text ("M · Navy"), `PriceBlock`, stepper, remove; warning slot for stock/price flags. |
| `MiniCartDrawer` | Sheet, last-added highlight, ≤ 3 lines + "and N more", subtotal, two CTAs. |
| `FreeShippingMeter` | Gold progress fill; reads threshold from config; hides when threshold unset. |
| `FilterPanel` | Desktop sidebar / mobile bottom sheet; facet groups with counts; applied-filter chips with clear-all. URL is the state ([FEATURE_SPECIFICATION.md §1.2](../PRODUCT/FEATURE_SPECIFICATION.md)). |
| `SortSelect` | The four sorts; syncs to URL. |
| `OrderStatusTimeline` | Vertical stepper of `OrderEvent`s; current pulsing, future ghosted; maps statuses per [ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md). |
| `AddressForm` / `AddressCard` | Validation rules from [CHECKOUT_FLOW.md §Field rules](../ECOMMERCE_CORE/CHECKOUT_FLOW.md); card shows default tag. |
| `PaymentMethodPicker` | Radio cards (COD pre-selected, gateway-down state disables CARD with notice). |
| `StickyActionBar` | Mobile bottom bar (PDP add-to-cart, checkout place-order); safe-area padded. |
| `EmptyState` | Illustration slot, message, single CTA — used for empty cart/search/orders (dead-end rule, [USER_FLOWS.md](../PRODUCT/USER_FLOWS.md)). |
| `NotifyMeForm` | Email capture per variant (back-in-stock). |

## Admin components

| Component | Notes |
|---|---|
| `DataTable` | Sort, filter row, pagination, row actions; column-collapse to cards < md. |
| `StatusPill` | Order/payment/product statuses; colors from status tokens — one mapping file, used everywhere. |
| `StatCard` | Dashboard tiles (label, value, delta). |
| `ActionQueueCard` | "5 orders to confirm" cards linking to filtered queues. |
| `ProductForm` | Multi-section per [USER_FLOWS.md F7](../PRODUCT/USER_FLOWS.md); switches stitched/unstitched mode by category. |
| `SizeChartEditor` | Inline resolved chart; overridden cells highlighted with per-cell reset ([SIZE_SYSTEM.md §Level 3](../FASHION_DOMAIN/SIZE_SYSTEM.md)). |
| `ImageUploader` | Drag-drop, client-side validation + crop per [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md), reorder, cover pick. |
| `StockAdjustDialog` | Delta + reason (required) — the only path to stock edits ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)). |
| `OrderTransitionButtons` | Renders only legal next transitions for current status; confirmation on destructive ones. |
| `AuditLogList` | InventoryLedger / OrderEvent renderer. |

## Cross-cutting rules

1. **States are part of the component.** Every component ships default + loading (skeleton) + empty + error states; PRs adding a component without them are incomplete.
2. **Accessibility baked in:** focus ring token on all interactives, `aria-live=polite` on cart count and toast, Dialog/Sheet trap focus, SizeSelector is a radiogroup.
3. **No component fetches.** Server components receive data; client components receive props + server actions ([FRONTEND_ARCHITECTURE.md](../FRONTEND/FRONTEND_ARCHITECTURE.md)).
4. **Money enters components as integer paisa** and is formatted by `PriceBlock`/`formatPKR()` only.
5. Storybook (or a `/dev/components` route) renders every component in every state — the visual review surface for this doc.
