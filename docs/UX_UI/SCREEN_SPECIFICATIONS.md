# Screen Specifications — Poshak

Section-by-section composition of each key screen, referencing library components ([COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md)). Mobile order listed; desktop variations noted. Home is fully specified by the approved mockups in [../DESIGN_SYSTEM/mockups/](../DESIGN_SYSTEM/mockups/).

## Home `/`
1. `AnnouncementBar` (free shipping + COD) → 2. Header → 3. Seasonal hero (headline, sub, primary CTA; 4:5 mobile / split 16:9 desktop) → 4. Category tiles (2×2 mobile / 4-col desktop) → 5. "New In" rail (horizontal scroll mobile w/ edge-peek, 4-col grid desktop) → 6. Festive/collection banner (maroon band, single gold accent) → 7. "Bestsellers" → 8. Value-props strip (COD, size charts, returns, delivery) → 9. Fit-trust section (headline + live `SizeChartModal` content as inline card) → 10. Footer.
**Rules:** exactly one primary CTA above the fold; hero image budgeted as the LCP element; rails show 2.2 cards on mobile (peek affordance).

## Category `/c/[...path]`
1. Breadcrumbs → 2. Title (`display-lg`) + result count → 3. Toolbar: `SortSelect` + filter trigger (opens `FilterPanel` — bottom sheet mobile / left sidebar desktop) → 4. Applied-filter chips (dismissible, clear-all) → 5. `ProductCard` grid (2/3/4 col) → 6. Infinite scroll w/ cursor URLs; "You've seen all N" end-cap → related categories.
**States:** skeleton grid (6 cards); filtered-to-zero (keep filters visible, show clear-CTA + bestsellers); category-empty ("coming soon" + siblings).

## PDP `/p/[slug]`
1. Breadcrumbs → 2. `ProductGallery` (edge-to-edge swiper mobile; sticky left column desktop) → 3. Name (`heading-md` serif) + `PriceBlock` + badges → 4. **Fit zone** — stitched: `FitNote` (if any) + `SizeSelector` + "Size chart" link (`SizeChartModal`); unstitched: `FabricContentsTable` + packet note → 5. `QuantityStepper` + Add to Cart (in `StickyActionBar` on mobile) → 6. Delivery estimate row (city-aware later; zone text v1) + COD/returns reassurance icons → 7. Attributes block (fabric, work, care, SKU) — accordion on mobile → 8. Description (prose, 65ch) → 9. Related products (8, same leaf) → 10. Recently viewed (P1).
**Rules:** Add-to-cart disabled until size chosen (stitched) with helper text "Select a size"; sold-out size chips visible-but-struck; whole fit zone renders above the fold on 360px after gallery.

## Cart `/cart`
1. Title + line count → 2. `CartLine` list (thumb, name, variant, `PriceBlock`, `QuantityStepper`, remove) with per-line warnings → 3. `FreeShippingMeter` → 4. Summary card: subtotal, shipping estimate ("calculated by city at checkout" when unknown), total → 5. Checkout button (sticky bottom mobile) → 6. "Continue shopping" ghost link.
**States:** empty (illustration + "see what's new" → bestsellers); any blocked line disables checkout with a banner naming the item.

## Checkout `/checkout` (CheckoutShell)
Single page, three `heading-sm` sections: **1. Contact** (phone `inputmode=tel`, email) → **2. Shipping** (name, address, searchable city select → fee + estimate appear in summary instantly, notes) → **3. Payment** (`PaymentMethodPicker`, COD pre-selected, method explainer line) → Summary (collapsed accordion on mobile w/ total always visible; sticky right card desktop) → Place Order button with total in label ("Place order — PKR 7,450").
**Rules:** inline validation on blur; submit scrolls to first error; sessionStorage persistence; logged-in users get `AddressCard` picker instead of blank form. Full logic: [CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md).

## Order confirmed `/order/confirmed/[no]`
1. Success mark + "Shukriya!" + order number (copyable) → 2. Expectation setter ("We'll confirm by SMS/email, keep PKR X ready") → 3. Item summary (compact) → 4. Track-order button (token link) → 5. Guest: one-tap account creation card (email prefilled) → 6. Continue shopping.

## Order tracking `/order/[no]`
1. Order number + placed date → 2. `OrderStatusTimeline` (vertical; cancelled branch styling) → 3. Tracking number + courier link row (when shipped) → 4. Items (snapshot images) → 5. Amounts breakdown → 6. Address + payment method → 7. Contextual actions: Cancel (PENDING/CONFIRMED, reason dialog), Return (≤7d post-delivery, post-launch UI) → 8. Help row (WhatsApp link).

## Admin: Dashboard `/admin`
1. Four `ActionQueueCard`s (Confirm N / Ship N / Low stock N / Pending proofs N — each links to filtered queue) → 2. Revenue `StatCard` row (today / 7d / 30d) → 3. Recent orders `DataTable` (10 rows) → 4. Low-stock list.

## Admin: Product form `/admin/products/new|[id]`
Sections per [USER_FLOWS.md F7](../PRODUCT/USER_FLOWS.md): Basics (category select drives everything below) → Variants (stitched: size checkboxes + stock matrix; unstitched: `FabricContent` rows + packet stock) → `SizeChartEditor` (stitched only; overridden cells highlighted, per-cell reset) → Attributes (from category's set; required ones marked) → `ImageUploader` (validation per [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)) → footer bar: Save draft / Publish (publish runs validation gate, errors listed with jump links).

## Admin: Orders queue & detail
Queue: status tabs with counts → `DataTable` (order#, customer, city, total, age, `StatusPill`) → row click = detail. Detail: header (order# + `StatusPill` + `OrderTransitionButtons` showing only legal moves) → items w/ SKUs → payment card (method, state, refund action) → address + phone (tap-to-call/WhatsApp) → shipping card (courier + tracking input on "ship") → `AuditLogList` (OrderEvents) → print packing slip.

Every screen: states per [UI_STATES.md](../DESIGN_SYSTEM/UI_STATES.md), spacing per [SPACING_SYSTEM.md](../DESIGN_SYSTEM/SPACING_SYSTEM.md), breakpoints per [RESPONSIVE_STRATEGY.md](RESPONSIVE_STRATEGY.md).
