# Product Requirements Document — Poshak

Status: Draft v1 · Owner: Taimoor Rehman · Last updated: 2026-07-10

## 1. Overview
Poshak is a single-vendor ecommerce web application selling Pakistani ladies' eastern wear (unstitched suits, ready-to-wear pret, formals). Admins manage catalog, inventory, and orders; customers browse and buy. See [PRODUCT_VISION.md](PRODUCT_VISION.md) for the why; this document defines the what.

## 2. Goals
- G1: Customers can find, evaluate (especially fit and fabric), and purchase dresses with minimal friction on mobile.
- G2: Admins can manage the full product/order lifecycle from a web panel with no developer involvement.
- G3: The size system eliminates label ambiguity via measurement charts with per-product overrides, and handles unstitched products correctly (no size selection; fabric details instead).
- G4: COD works end-to-end including cancellation/refund paths. *(Online payments: post-launch — see [IMPLEMENTATION_PLAN.md](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md).)*

## 3. Non-goals (v1)
- Rentals of any kind, multi-vendor support, mobile native apps, internationalization/multi-currency, tailoring services, live chat, AI recommendations.

## 4. User roles
| Role | Description | Auth |
|---|---|---|
| Guest | Browses, holds a local cart, can check out (guest checkout) | None |
| Customer | Registered buyer; order history, saved addresses, wishlist | Email/password + Google OAuth |
| Admin | Full catalog/order/inventory management | Email/password, role flag, admin-only routes |

## 5. Functional requirements

### 5.1 Catalog (customer-facing)
- FR-C1: Browse products by hierarchical category ([CATEGORY_TAXONOMY.md](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md)) — unstitched, ready-to-wear, formals as top-level splits.
- FR-C2: Filter by size, color, price range, fabric, occasion, pieces (1/2/3-piece), availability. Filters combine (AND across facets, OR within a facet).
- FR-C3: Sort by newest, price ↑/↓, popularity.
- FR-C4: Full-text search over product name, description, and attribute values.
- FR-C5: Product detail page (PDP) shows: image gallery, price (+ compare-at price), size selector with per-size stock state (stitched only), measurement chart, fit note, fabric/work/includes details, delivery estimate, related products. Unstitched PDPs show fabric contents and yardage per piece instead of a size selector.
- FR-C6: Out-of-stock sizes are visible but disabled; fully out-of-stock products show "Notify me" email capture.

### 5.2 Cart & checkout
- FR-C7: Guest cart persists in localStorage; merges into account cart on login ([CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md)).
- FR-C8: Checkout collects contact, shipping address, shipping method, payment method ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)).
- FR-C9: Payment methods: Cash on Delivery, card/wallet via gateway, bank transfer with proof upload ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)).
- FR-C10: Stock is validated at cart view and re-validated atomically at order placement.

### 5.3 Orders
- FR-C11: Customers see order history with live status ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)).
- FR-C12: Customers can cancel while status is PENDING or CONFIRMED.
- FR-C13: Email notifications on placement, confirmation, shipment (with tracking number), delivery, cancellation, refund.

### 5.4 Admin panel
- FR-A1: CRUD products with variants (size/color), images, attributes, size-chart overrides, and an unstitched flag that switches the product form to fabric-contents mode.
- FR-A2: Inventory view: stock per variant, low-stock alerts, manual stock adjustment with reason ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).
- FR-A3: Order queue grouped by status; admins advance status, record payments, print packing slip, add tracking number.
- FR-A4: Category and attribute management.
- FR-A5: Dashboard: today's orders, revenue (7/30 days), low-stock list, orders awaiting action.

### 5.5 Accounts
- FR-U1: Register/login (email+password, Google). Password reset via email.
- FR-U2: Profile: saved addresses (multiple, one default), order history, wishlist.

## 6. Non-functional requirements
| Area | Requirement |
|---|---|
| Performance | PDP LCP < 2.5s on 4G mobile; catalog pages server-rendered and cached |
| Availability | Graceful degradation: if payment gateway is down, COD still works |
| Security | OWASP top-10 hygiene; admin routes role-gated server-side; payment secrets never client-side; rate limiting on auth + checkout |
| Data | Prices stored as integer paisa; all money math server-side; timestamps UTC, displayed in PKT |
| Accessibility | WCAG 2.1 AA on storefront; keyboard-navigable checkout |
| SEO | SSR product/category pages, structured data (Product, Offer), sitemap |
| Compliance | Order data retained 7 years; customer can request account deletion (orders anonymized, not deleted) |

## 7. Assumptions & constraints
- Single warehouse/dispatch location. Shipping via courier (TCS/Leopards/PostEx) with manual tracking-number entry in v1 — no live courier integration.
- Stripe is unavailable in Pakistan; the card gateway is abstracted behind a provider interface (Safepay/PayFast pluggable). See [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md).
- Product photography is supplied by the admin per [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md).

## 8. Release criteria (v1 launch)
1. A customer can complete a COD purchase end-to-end on a mobile phone, receiving all lifecycle emails.
2. Admin can list a stitched product with 4 sizes and a size-chart override, and an unstitched 3-piece product, each in under 5 minutes.
3. Placing orders for the last unit from two sessions simultaneously oversells zero units.
4. Lighthouse mobile score ≥ 85 on home, category, and product pages.
5. *(Post-launch gate, before enabling card payments: an online payment succeeds, fails, and refunds correctly in gateway sandbox.)*

## 9. Open questions
- OQ1: Which card gateway first — Safepay or PayFast? (Abstraction makes this deferrable.)
- OQ2: Free-shipping threshold at launch — PKR 5,000 or 7,500?
- OQ3: Are sale items final-sale by default?
