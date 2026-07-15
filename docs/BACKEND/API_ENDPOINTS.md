# API Endpoints — Poshak

Most mutations are **Server Actions** (typed, co-located, [FRONTEND_ARCHITECTURE.md §Data flow](../FRONTEND/FRONTEND_ARCHITECTURE.md)); HTTP route handlers exist only where an external caller or special transport needs them. Both are listed — this is the complete surface area.

Conventions: JSON; errors `{ error: { code, message, fieldErrors? } }`; money integer paisa; auth via session cookie; admin surface requires `role=ADMIN` (server-checked every call); rate limits per [BACKEND_ARCHITECTURE.md §Security](BACKEND_ARCHITECTURE.md).

## HTTP route handlers

| Method & path | Auth | Purpose |
|---|---|---|
| `POST /api/webhooks/payment` | Gateway signature | Payment events; idempotent by providerRef ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |
| `POST /api/uploads/sign` | Admin | Signed Cloudinary upload params (folder, transforms) |
| `GET /api/cron/release-reservations` | Cron secret header | Expire reservations, cancel stale PENDING_PAYMENT orders |
| `GET /api/cron/reconcile-payments` | Cron secret | Poll gateway for stuck PENDING payments |
| `GET /api/cron/daily` | Cron secret | Complete orders past return window; ledger audit; low-stock digest |
| `GET /api/health` | Public | Liveness (DB ping) |
| `GET /sitemap.xml`, `GET /robots.txt`, `GET /api/og/[slug]` | Public | SEO assets |

## Server actions — storefront

### Cart (`lib/actions/cart.ts`) — guest or user
| Action | Input (zod) | Behavior / errors |
|---|---|---|
| `addToCart` | `{ variantId, qty }` | Clamps to stock; returns cart summary. `VARIANT_GONE` 410-equivalent |
| `updateCartLine` | `{ lineId, qty }` | qty 0 ⇒ remove; clamps; returns revalidated cart |
| `removeCartLine` | `{ lineId }` | |
| `getCart` | — | Full revalidation per [CART_FLOW.md §Pricing & validation](../ECOMMERCE_CORE/CART_FLOW.md) |
| `mergeGuestCart` | (auto on login) | Union, guest qty wins, returns diff for banner |

### Checkout & orders (`lib/actions/orders.ts`)
| Action | Input | Behavior / errors |
|---|---|---|
| `getShippingQuote` | `{ city }` | `{ feePaisa, estimateText, freeOverPaisa }` |
| `placeOrder` | `{ contact, address, paymentMethod, idempotencyKey, clientTotalPaisa }` | The atomic transaction ([CHECKOUT_FLOW.md §Place Order](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)). Errors: `STOCK_CONFLICT` (per-line detail), `PRICE_MISMATCH`, `VALIDATION`, `RATE_LIMITED`. Returns `{ orderNo, next: 'confirmed' | 'gateway' | 'bank' , redirectUrl? }` |
| `getOrder` | `{ orderNo, guestToken? }` | Owner or valid token only |
| `listMyOrders` | `{ cursor? }` | |
| `cancelOrder` | `{ orderNo, reason }` | Only PENDING/CONFIRMED ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)); `ILLEGAL_TRANSITION` |
| `requestReturn` | `{ orderNo, items[], reason, photos?, bankDetails? }` | ≤ 7 days post-delivery; `RETURN_WINDOW_CLOSED`, `ITEM_FINAL_SALE` |
| `uploadPaymentProof` | `{ orderNo, proofUrl }` | Bank transfer only; extends hold ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |

### Account (`lib/actions/account.ts`)
`register`, `requestPasswordReset`, `resetPassword`, `updateProfile`, `addAddress` / `updateAddress` / `deleteAddress` / `setDefaultAddress`, `toggleWishlist`, `subscribeBackInStock { variantId, email }`.

### Catalog reads
Server components query `catalog.service` directly (no action indirection): `getCategoryPage(path, filters, sort, cursor)`, `getProduct(slug)` (includes resolved size chart via `sizing.service.resolveChart`), `searchProducts(q, filters)`, `getCollection(slug)`. Facet counts computed in SQL with active-filter awareness ([FEATURE_SPECIFICATION.md §1.2](../PRODUCT/FEATURE_SPECIFICATION.md)).

## Server actions — admin (`lib/actions/admin/*`)

### Products
| Action | Notes |
|---|---|
| `createProduct` / `updateProduct` | Full form payload; publish runs validation gates (images ≥ 3, required attributes, unstitched contents rows — [PRODUCT_ATTRIBUTE_SYSTEM.md §Validation](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md)) |
| `duplicateProduct` | Copies everything except stock (0) and status (DRAFT) |
| `archiveProduct` / `restoreProduct` | Archive warns on remaining stock |
| `setVariants` | Reconciles offered sizes/colors ⇒ creates/removes variants (remove blocked if variant has order history — archived instead) |
| `setSizeOverrides` | `{ productId, overrides: [{sizeId, dimension, valueInches}] , fitNote? }` — sparse upsert/delete per [SIZE_SYSTEM.md §Level 3](../FASHION_DOMAIN/SIZE_SYSTEM.md) |
| `saveImages` | Attach/reorder/cover/alt; enforces [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md) validations |

### Inventory
`adjustStock { variantId, delta, reason, note? }` — the only stock-writing action; writes ledger ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)). `listInventory { filter: low|all, cursor }`.

### Orders
`listOrders { statusTab, q, cursor }` · `transitionOrder { orderNo, to, note?, courier?, trackingNo? }` (legal-transition guard; SHIPPED requires courier+tracking) · `recordBankPayment { orderNo, approve, reason? }` · `initiateRefund { orderNo, amountPaisa, method, reference?, reason }` · `decideReturn { returnId, approve, note }` · `receiveReturn { returnId, items: [{id, qcOutcome}] }` (restocks SELLABLE, triggers refund).

### Taxonomy & settings
`createCategory` / `updateCategory` / `deleteCategory` (guards per [CATEGORY_TAXONOMY.md §Admin guardrails](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md)) · `saveSizeChart` / `saveAttributeSet` / `saveAttributeOptions` · `saveCollection` · `updateStoreConfig` · `saveShippingZones`.

### Dashboard
`getDashboard` → `{ actionCounts: { toConfirm, toShip, lowStock, pendingBankProofs }, revenue: { today, d7, d30 }, recentOrders[] }`.

## Error codes (shared enum)
`VALIDATION · UNAUTHORIZED · FORBIDDEN · NOT_FOUND · VARIANT_GONE · STOCK_CONFLICT · PRICE_MISMATCH · ILLEGAL_TRANSITION · RETURN_WINDOW_CLOSED · ITEM_FINAL_SALE · RATE_LIMITED · GATEWAY_DOWN · IDEMPOTENT_REPLAY`

## Versioning & compatibility
Server actions deploy atomically with the UI — no versioning needed. The only stable external contracts are the webhook endpoint and cron paths; changes there require gateway/config coordination and are treated as breaking.
