# Feature Specification — Poshak

Behavior-level specification for every v1 feature. Each feature lists rules and acceptance criteria (AC). Requirements trace to [PRD.md](PRD.md); flows to [USER_FLOWS.md](USER_FLOWS.md).

Priorities: **P0** = launch blocker · **P1** = launch-adjacent · **P2** = fast-follow.

---

## 1. Catalog

### 1.1 Category browsing — P0
- Categories are hierarchical (max 3 levels, see [CATEGORY_TAXONOMY.md](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md)). A category page shows its own products plus all descendants'.
- Grid: 2 columns mobile, 4 desktop. Card = cover image, name, price (compare-at struck through), badges (`New` ≤ 14 days, `Sale`, `Sold out`, and for unstitched: pieces badge e.g. `3-Pc`).
- Pagination: infinite scroll with URL cursor (`?after=`) so back/refresh restores position.
- **AC:** navigating to a mid-level category shows leaf products; sold-out products appear last within any sort.

### 1.2 Filtering & sorting — P0
- Facets: size, color, price range, fabric, occasion, pieces (1/2/3-piece), availability. Facet values come from the attribute system, not hard-coded lists.
- Facet counts reflect other active filters. Filters serialize to URL query params (shareable).
- Size filter matches products having that size **in stock**, not merely defined; it never matches unstitched products.
- Sorts: Newest (default), Price low→high, Price high→low, Popularity (30-day order count).
- **AC:** filter `size=M&fabric=lawn&price=0-5000` returns only in-stock-M lawn items ≤ 5,000 PKR; removing one filter updates counts.

### 1.3 Search — P0
- Postgres full-text over name, description, category name, attribute values; prefix matching for partial words; typo tolerance P2.
- Search page reuses category grid + filters. Empty results show top categories + bestsellers.
- **AC:** "lawn kurti" matches products with fabric=Lawn in category Kurtis even if the title contains neither word.

### 1.4 Product detail page (PDP) — P0
- Gallery: swipeable, pinch-zoom, 3–8 images ordered per admin. First image = cover.
- Price block: current price; if compare-at > price, show struck-through with "-X%".
- **Stitched products:** size chips for every defined size; states = available / low stock ("only 2 left" when ≤ 2) / disabled (out of stock). No size pre-selected. Size chart modal shows this product's measurement table (override-aware, [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)) + how-to-measure diagram. Optional fit note ("Runs small — size up") above the selector.
- **Unstitched products:** no size UI at all; a fabric-contents table (piece, fabric, yardage, detail) renders where the selector would be; quantity = packets.
- Attributes block: fabric, work, pieces/includes, care, SKU.
- Related products: same leaf category, 8 max, excluding self.
- **AC:** Add to Cart on a stitched product is disabled until a size is chosen; choosing a disabled size is impossible; the size chart shows override values when they exist, category defaults otherwise; an unstitched PDP renders no size selector.

### 1.5 Back-in-stock notification — P1
- Email capture per variant (per packet for unstitched). One email sent when stock transitions 0 → >0; subscription then cleared.

### 1.6 Seasonal collections — P1
- Admin-curated collections ("Lawn '26", "Eid Edit") with a banner slot on home; a collection is a manual product list + landing page, not a category.

## 2. Cart — P0
Rules in [CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md). Key behaviors:
- Line item = variant (product + size [+ color], or unstitched packet) + quantity. Max quantity per line: min(stock, 10).
- Mini-cart drawer on add; full cart page with quantity steppers, remove, and per-line stock warnings.
- Prices in cart always reflect *current* catalog price (repricing on view; the cart is not a price lock).
- Free-shipping progress bar ("Add PKR 1,500 more for free shipping") when threshold configured.
- **AC:** a cart item whose variant went out of stock shows a warning and blocks checkout until removed/adjusted.

## 3. Checkout — P0
Rules in [CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md). Key behaviors:
- Single page, three sections (contact / shipping / payment), inline validation, mobile-first.
- Phone number: Pakistani format validated (`03XX-XXXXXXX` or `+92`); it's the primary contact key.
- Shipping fee by city zone table; free over threshold. Delivery estimate text per zone.
- Order placement is atomic: stock decrement + order creation in one transaction ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).
- **AC:** two concurrent checkouts of the last unit produce exactly one order and one clear error.

## 4. Payments — P0
Rules in [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md). Methods: COD (default), card/wallet via gateway abstraction, bank transfer + proof upload (P1).

## 5. Accounts — P0
- Email+password (bcrypt/argon2), Google OAuth, password reset (30-min single-use token).
- Profile: multiple addresses with default; order history; wishlist (P1).
- Guest orders attach a `guestEmail`/`guestPhone`; account creation post-purchase claims prior guest orders matching verified email.
- **AC:** guest checkout followed by registration with the same email shows the guest order in history.

## 6. Orders (customer-facing) — P0
- Order number: `PSK-YYYYMM-NNNN` (sequential per month).
- Detail page: status timeline, items with images, amounts breakdown, address, payment state, tracking number linkified to courier site.
- Guest access via signed token link in email.
- Cancellation allowed in PENDING/CONFIRMED; restocks automatically; refunds per [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md).
- Returns per [ORDER_LIFECYCLE.md §Returns](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md): window 7 days post-delivery; sale items final (configurable flag).

## 7. Admin panel — P0
- Route prefix `/admin`, server-side role check on every request.
- **Products:** list (search, status filter), create/edit per [F7](USER_FLOWS.md), draft/published/archived states, duplicate-product action, unstitched mode switch driven by category.
- **Inventory:** variant-level stock table, inline adjust (+reason, audit-logged), low-stock filter (≤ threshold, default 3).
- **Orders:** status-tab queue, detail with full history log, status advancement with guarded transitions (only legal moves shown), packing-slip print view, refund initiation.
- **Taxonomy:** category CRUD (guard: cannot delete category with products), attribute set editor per [PRODUCT_ATTRIBUTE_SYSTEM.md](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md).
- **Dashboard:** action cards (to confirm / to ship / low stock) + revenue tiles (today, 7d, 30d) + recent orders.
- **AC:** an admin cannot move an order DELIVERED → SHIPPED; every stock change appears in the audit log with actor and reason.

## 8. Notifications — P0
Transactional email (Resend/SES). Events: order placed, confirmed, shipped (+tracking), delivered, cancelled, refund issued, return decision, password reset, back-in-stock. Templates carry brand styling per [BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md). WhatsApp notifications are P2.

## 9. Content & SEO — P1
- Static pages: About, Contact, Shipping & Returns policy, Privacy.
- `Product` + `Offer` JSON-LD, OpenGraph images per product, XML sitemap, canonical URLs.

## 10. Explicitly deferred (do not build in v1)
Rentals (permanently out of scope), reviews & ratings, promo codes, loyalty points, multi-currency, live courier API integration, stitching service, gift cards, admin analytics beyond dashboard tiles.
