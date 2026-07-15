# CLAUDE.md — Poshak

Single-vendor ecommerce site selling **Pakistani ladies' eastern wear** (unstitched suits, ready-to-wear pret, formals, bridal) to Pakistani customers. Admin adds dresses; customers buy them. Currently in the documentation/design phase — no application code exists yet.

## Hard scope rules (do not violate)

- **No rentals. Ever.** Items are sold only. Do not add rental features, deposits, or booking calendars.
- Pakistani market only: PKR currency, Pakistan shipping zones, COD as the *default* payment method.
- Single vendor, single warehouse. No marketplace/multi-vendor concepts.
- Money is **integer paisa** everywhere; format to PKR only at render via `formatPKR()`. Never floats, never client-side money math.

## Documentation map (read before building the related area)

| Area | Docs |
|---|---|
| Product | [docs/PRODUCT/](docs/PRODUCT/) — PRODUCT_VISION, PRD, USER_PERSONAS, USER_FLOWS, FEATURE_SPECIFICATION |
| Ecommerce logic | [docs/ECOMMERCE_CORE/](docs/ECOMMERCE_CORE/) — ORDER_LIFECYCLE, CART_FLOW, CHECKOUT_FLOW, PAYMENT_FLOW, INVENTORY_FLOW |
| Fashion domain | [docs/FASHION_DOMAIN/](docs/FASHION_DOMAIN/) — CATEGORY_TAXONOMY, PRODUCT_ATTRIBUTE_SYSTEM, SIZE_SYSTEM, IMAGE_GUIDELINES |
| Design | [docs/DESIGN_SYSTEM/](docs/DESIGN_SYSTEM/) — BRAND_GUIDELINES, COLOR_SYSTEM, TYPOGRAPHY_SYSTEM, COMPONENT_LIBRARY, RESPONSIVE_STRATEGY |
| Engineering | [docs/PROJECT_MANAGEMENT/](docs/PROJECT_MANAGEMENT/) — FRONTEND_ARCHITECTURE, BACKEND_ARCHITECTURE, DATABASE_SCHEMA, API_ENDPOINTS |

When docs and code disagree, the docs are the spec until the user says otherwise — flag the conflict rather than silently picking one.

## Stack (decided — don't re-litigate)

Next.js 15 App Router + TypeScript strict · Tailwind + shadcn/ui · Prisma + PostgreSQL · Auth.js v5 (credentials + Google) · Zustand (UI state only) · zod (shared client/server validation) · Cloudinary (images) · Resend (email) · card gateway behind a provider adapter (Safepay/PayFast — Stripe is unavailable in Pakistan).

## Domain invariants (the load-bearing rules)

1. **Never oversell:** stock decrements use conditional UPDATE (`WHERE stock >= qty`) inside the order transaction — never read-then-write. [INVENTORY_FLOW.md](docs/ECOMMERCE_CORE/INVENTORY_FLOW.md)
2. **Order status changes only via `order.service.transition()`**, which enforces the transition table and writes an `OrderEvent` in the same transaction. [ORDER_LIFECYCLE.md](docs/ECOMMERCE_CORE/ORDER_LIFECYCLE.md)
3. **Stock changes only via `inventory.service.adjust()`**, which always writes `InventoryLedger`.
4. **COD decrements stock at placement; online payments reserve** (60-min TTL) and convert on webhook confirmation. Webhooks are signature-verified and idempotent by `providerRef`. [PAYMENT_FLOW.md](docs/ECOMMERCE_CORE/PAYMENT_FLOW.md)
5. **Size system is three-level:** global size labels → category measurement chart → sparse per-product cell overrides (`override ?? categoryCell`). Unstitched products have **no size UI** — fabric contents table instead, single default variant. [SIZE_SYSTEM.md](docs/FASHION_DOMAIN/SIZE_SYSTEM.md)
6. **Orders snapshot** prices/names/images at placement; catalog changes never touch placed orders.
7. **The cart is not a reservation and not a price lock** — revalidated on every view, current price always wins. [CART_FLOW.md](docs/ECOMMERCE_CORE/CART_FLOW.md)
8. Services own domain logic and transactions; route handlers/server actions stay thin and never touch Prisma directly. [BACKEND_ARCHITECTURE.md](docs/BACKEND/BACKEND_ARCHITECTURE.md)

## Conventions

- Components consume **semantic design tokens only** (`tokens.css`); no raw hex outside [COLOR_SYSTEM.md](docs/DESIGN_SYSTEM/COLOR_SYSTEM.md).
- New UI components must exist in [COMPONENT_LIBRARY.md](docs/DESIGN_SYSTEM/COMPONENT_LIBRARY.md) first, with loading/empty/error states.
- Mobile-first at 360 px for the storefront; desktop-first for `/admin`. [RESPONSIVE_STRATEGY.md](docs/DESIGN_SYSTEM/RESPONSIVE_STRATEGY.md)
- Filters/sort/pagination state lives in the URL, not stores.
- No dark patterns: no fake urgency, "only N left" only when literally true. [BRAND_GUIDELINES.md](docs/DESIGN_SYSTEM/BRAND_GUIDELINES.md)
- Business numbers (free-shipping threshold, low-stock threshold, return window) come from `StoreConfig`, never hard-coded.
- Order numbers: `PSK-YYYYMM-NNNN`. SKUs: `PSK-{code}-{SIZE}[-{COLOR}]`.
- Phone numbers normalized to `+923…`; it's the primary customer contact key.

## When implementation starts

- Scaffold: `create-next-app` (TS, Tailwind, App Router) + Prisma + the directory layout in [FRONTEND_ARCHITECTURE.md §Directory](docs/FRONTEND/FRONTEND_ARCHITECTURE.md).
- Local DB: Docker Postgres; seed script per [BACKEND_ARCHITECTURE.md §Environments](docs/BACKEND/BACKEND_ARCHITECTURE.md).
- Build order that has been agreed: tokens/components → catalog (read) → cart → checkout/COD → admin products+inventory → orders admin → online payments → returns.
- Tests that gate release are listed in [PRD.md §8](docs/PRODUCT/PRD.md) — the concurrency tests (oversell, duplicate submit) are non-negotiable.
