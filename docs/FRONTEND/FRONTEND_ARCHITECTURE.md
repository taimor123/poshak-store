# Frontend Architecture — Poshak

## Stack

| Concern | Choice | Why |
|---|---|---|
| Framework | **Next.js 15, App Router, TypeScript strict** | SSR for SEO + 4G performance ([RESPONSIVE_STRATEGY.md](../UX_UI/RESPONSIVE_STRATEGY.md)); one codebase for storefront + admin |
| Styling | Tailwind CSS + `tokens.css` | Token pipeline from [COLOR_SYSTEM.md](../DESIGN_SYSTEM/COLOR_SYSTEM.md) |
| Components | shadcn/ui primitives, custom commerce set | [COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md) |
| Client state | **Zustand** (cart drawer, gallery, UI state only) | Server owns all truth; client state is ephemeral UI |
| Forms | react-hook-form + **zod** (schemas shared with server) | One validation source |
| Data mutations | **Server Actions** for storefront; route handlers for webhooks/uploads | Fewer API round-trips, progressive enhancement |
| Auth session | Auth.js (NextAuth v5) | [BACKEND_ARCHITECTURE.md §Auth](../BACKEND/BACKEND_ARCHITECTURE.md) |
| Images | next/image + Cloudinary loader | [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md) |

## Route map (App Router)

```
app/
├── (storefront)/
│   ├── page.tsx                       # Home: hero, collections, rails
│   ├── c/[...categoryPath]/page.tsx   # Category (aggregates descendants)
│   ├── p/[slug]/page.tsx              # PDP
│   ├── search/page.tsx
│   ├── collections/[slug]/page.tsx
│   ├── cart/page.tsx
│   ├── checkout/page.tsx              # client-heavy island
│   ├── order/
│   │   ├── confirmed/[orderNo]/page.tsx
│   │   └── [orderNo]/page.tsx         # tracking (auth or ?t= guest token)
│   ├── account/{orders,addresses,wishlist}/page.tsx
│   └── (static)/{about,contact,shipping-returns,privacy}/page.tsx
├── (auth)/{login,register,forgot-password}/page.tsx
├── admin/                             # layout gate: server-side role check
│   ├── page.tsx                       # dashboard
│   ├── products/…  inventory/  orders/  taxonomy/  settings/
└── api/
    ├── webhooks/payment/route.ts      # gateway callbacks (raw body)
    ├── uploads/sign/route.ts
    └── cron/{release-reservations,complete-orders,stock-audit}/route.ts
```

Route groups split storefront/admin layouts (different nav, fonts subset, analytics). Middleware handles: admin role gate (redirect), guest-cart cookie issuance, canonical host redirect.

## Rendering strategy per route

| Route | Strategy |
|---|---|
| Home, static pages | ISR (`revalidate: 300`) |
| Category, PDP, collections | **SSR + tag-based cache** — `revalidateTag('product:{id}')` / `('category:{id}')` fired by admin mutations; stock display revalidates on order events |
| Search | SSR dynamic (no cache) |
| Cart, checkout, account, admin | Dynamic, no cache |
| Sitemap/robots/OG images | Route handlers, daily ISR |

Stock-sensitive UI (size chip states, "only 2 left") renders server-side per request on PDP; add-to-cart re-verifies server-side anyway ([CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md)) so slight staleness is safe.

## Data flow rules

1. **Server Components fetch, Client Components interact.** Data enters via props. No `useEffect`-fetching; no client-side Prisma, obviously.
2. **Mutations are Server Actions** (`'use server'`) validated with the same zod schemas as the forms: `addToCart`, `updateCartLine`, `placeOrder`, `cancelOrder`, `requestReturn`, admin CRUD. Each action re-checks auth/role — never trust the caller.
3. **Cart state:** server cart is truth; Zustand mirrors line count + drawer open state, hydrated from a server component; guest carts per [CART_FLOW.md §Storage](../ECOMMERCE_CORE/CART_FLOW.md).
4. **Checkout** is one client island with sessionStorage persistence and an idempotency key per [CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md).
5. **URL is state** for filters/sort/pagination — no filter state in stores ([FEATURE_SPECIFICATION.md §1.2](../PRODUCT/FEATURE_SPECIFICATION.md)).

## Directory layout (src/)

```
src/
├── app/                  # routes only — thin, compose from below
├── components/{ui,commerce,admin,layout}/
├── lib/
│   ├── actions/          # server actions (cart.ts, orders.ts, admin/*.ts)
│   ├── services/         # domain logic shared with route handlers (BACKEND_ARCHITECTURE.md)
│   ├── validation/       # zod schemas (shared client/server)
│   ├── money.ts          # formatPKR, paisa math — the only money code
│   ├── auth.ts  db.ts  cloudinary.ts
├── stores/               # zustand (ui-only state)
└── styles/tokens.css
```

## Error & loading UX
- Route-level `error.tsx` (friendly, retry CTA) + `not-found.tsx` (404 with bestsellers rail); `loading.tsx` skeletons on grid/PDP.
- Server actions return typed results `{ ok } | { error: { code, fieldErrors? } }` — never throw across the wire for expected failures (stock conflict, validation); toasts/inline errors map from `code`.

## Performance budget (enforced in CI via Lighthouse CI)
- Storefront JS < 170 KB gzip; LCP < 2.5 s (throttled mobile); CLS < 0.1 ([RESPONSIVE_STRATEGY.md §Performance](../UX_UI/RESPONSIVE_STRATEGY.md)).
- Client components are the exception, not the rule — gallery, size selector, cart drawer, checkout, filter sheet, admin forms. Everything else stays server.

## Testing
- Unit: vitest for lib/ (money, validation, size-chart resolution).
- Component: testing-library for stateful commerce components (SizeSelector, QuantityStepper).
- E2E: Playwright — golden path F1, checkout races (two browsers, last unit), admin product listing (F7). Runs against a seeded local DB.
