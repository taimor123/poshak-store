# Routing Structure — Poshak

Complete route tree (App Router). URL rules & SEO implications: [URL_STRATEGY.md](../SEO/URL_STRATEGY.md). Page purposes: [PAGE_ARCHITECTURE.md](../UX_UI/PAGE_ARCHITECTURE.md).

```
app/
├── layout.tsx                     # html/body, next/font vars, Toaster (THE font file — DESIGN_TOKENS.md)
├── (storefront)/                  # StorefrontShell layout
│   ├── page.tsx                                  /
│   ├── c/[...path]/page.tsx                      /c/ready-to-wear/kurtis   (full category path)
│   ├── p/[slug]/page.tsx                         /p/gulnar-embroidered-lawn-3pc-0417
│   ├── search/page.tsx                           /search?q=lawn+kurti
│   ├── collections/[slug]/page.tsx               /collections/lawn-26     (P1)
│   ├── cart/page.tsx                             /cart
│   ├── order/
│   │   ├── confirmed/[orderNo]/page.tsx          /order/confirmed/PSK-202607-0042
│   │   └── [orderNo]/page.tsx                    /order/PSK-202607-0042?t=<guestToken>
│   ├── account/                   # AccountShell nested layout; auth-guarded
│   │   ├── orders/page.tsx  addresses/page.tsx  profile/page.tsx
│   ├── about|contact|shipping-returns|privacy/page.tsx
│   └── not-found.tsx
├── (auth)/                        # AuthShell
│   ├── login|register|forgot-password/page.tsx
│   └── reset-password/[token]/page.tsx
├── checkout/                      # CheckoutShell (own group: no storefront chrome)
│   ├── page.tsx                  bank-instructions/[orderNo]/page.tsx (dormant until bank transfer ships)
├── admin/                         # AdminShell; layout enforces role=ADMIN server-side
│   ├── page.tsx                   products/ inventory/ orders/ taxonomy/ settings/
│   │   products/{page,new/page,[id]/page}.tsx
│   │   orders/{page,[orderNo]/page}.tsx
└── api/
    ├── webhooks/payment/route.ts   uploads/sign/route.ts
    ├── cron/{release-reservations,reconcile-payments,daily}/route.ts
    └── health/route.ts  ·  sitemap.ts  robots.ts  og/[slug]/route.tsx
```

## Rules

1. **Params are validated at the edge of every dynamic route** (zod on `params`/`searchParams`); invalid → `notFound()`, never a crash.
2. **Category paths** resolve the full slug chain and 301 old slugs via the redirect table ([CATEGORY_TAXONOMY.md §URL](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md)).
3. **Guest order access:** `?t=` token HMAC-checked server-side; wrong token → generic not-found (no order-existence oracle — [BACKEND_SECURITY.md](../BACKEND/BACKEND_SECURITY.md)).
4. **Auth guards:** `account/*` redirects to `/login?next=…`; `next` param whitelist-validated (relative paths only). Admin gate lives in `admin/layout.tsx` + middleware (both — defense in depth).
5. **Search params carry list state** (`?size=M&fabric=lawn&sort=new&after=cursor`); typed accessor `parseCatalogParams()` shared by category/search/collection pages — one parser, no drift.
6. Route handlers are for machines (webhooks, cron, feeds); humans get pages + server actions ([API_DESIGN.md](../BACKEND/API_DESIGN.md)).
7. No route nesting deeper than the tree above without a doc change — depth is a UX smell ([PAGE_ARCHITECTURE.md §Three-tap rule](../UX_UI/PAGE_ARCHITECTURE.md)).
