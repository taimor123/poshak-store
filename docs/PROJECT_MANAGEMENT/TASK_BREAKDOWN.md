# Task Breakdown — Poshak

Phase tasks at trackable granularity (½–2 days each). Checkboxes are the working state; phases and gates in [DEVELOPMENT_PHASES.md](DEVELOPMENT_PHASES.md).

## Phase 0 — Scaffold
- [ ] create-next-app (TS strict, Tailwind, App Router) + pnpm + repo hygiene (.nvmrc, editorconfig, husky)
- [ ] `tokens.css` from [DESIGN_TOKENS.md](../DESIGN_SYSTEM/DESIGN_TOKENS.md) + tailwind.config mapping + next/font wiring (the single theming file, verified by smoke test)
- [ ] shadcn/ui init restyled to tokens; `/dev/components` route scaffold
- [ ] Docker compose PG + Prisma init + `lib/{db,env,logger,money,dates}.ts`
- [ ] CI quick gate (typecheck/lint/unit) + Vercel project + Neon wiring

## Phase 1 — Foundation
- [ ] Schema per [DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md) + hand-written SQL (tsvector trigger, CHECKs, partial indexes) + ERD sync
- [ ] Seed script (idempotent, DEMO-coded) — categories, charts, attribute sets, zones, config, 30 products
- [ ] `sizing.service.resolveChart` + exhaustive unit tests (the override logic)
- [ ] Validation primitives (`zPakPhone` etc.) + tests
- [ ] `inventory.service.adjust` + ledger + tests · `config.service` + cache
- [ ] Component library core: Button/Input/Sheet/Badge/Toast/Skeleton + PriceBlock, ProductCard(+skeleton), ProductBadge, SizeSelector, QuantityStepper, SizeChartModal, FabricContentsTable, FitNote, EmptyState — all states on `/dev/components`

## Phase 2 — Catalog
- [ ] StorefrontShell (announcement/header/nav/footer) + mobile drawer
- [ ] Home per mockups (hero, tiles, rails, value props, fit-trust, festive banner)
- [ ] Category page: grid, `parseCatalogParams`, FilterPanel (sheet/sidebar), SortSelect, facet counts, cursor infinite scroll
- [ ] Search (tsquery + synonyms + zero-result logging) · PDP stitched (gallery, fit zone, chart modal, related) · PDP unstitched (contents table)
- [ ] Cloudinary loader + width buckets + LCP priority · SEO baseline (metadata, JSON-LD, sitemap, robots, canonicals)
- [ ] Lighthouse CI wired with budgets

## Phase 3 — Cart → COD orders
- [ ] Cart service+actions (guest cookie/localStorage mirror, merge, revalidation flags) + cart page + MiniCartDrawer + FreeShippingMeter
- [ ] CheckoutShell + form (RHF+zod, sessionStorage persistence, city→fee quote)
- [ ] `order.service.place()` — the transaction (conditional decrements, snapshot, order#, idempotency) + **oversell & duplicate-submit integration tests**
- [ ] `order.service.transition()` + table + events + tests
- [ ] Confirmation + tracking pages (guest HMAC token) · cancellation flow (+restock)
- [ ] notification.service + Resend adapter + react-email templates (placed/confirmed/shipped/delivered/cancelled) + NotificationLog + retry queue
- [ ] Rate limiting (Upstash) on checkout/auth · E2E: E1, E2, E3, E7

## Phase 4 — Accounts
- [ ] Auth.js: credentials (argon2, lockout curve) + Google + sessionVersion · register/login/reset pages (AuthShell)
- [ ] AccountShell: orders history, addresses CRUD (≤5, default), profile · guest-order claim · checkout prefill · E4

## Phase 5 — Admin
- [ ] AdminShell + role gates (middleware+layout+actions) + AdminAuditLog helper
- [ ] Dashboard (action cards, revenue tiles, recent orders)
- [ ] Product form both modes + SizeChartEditor (override highlight/reset) + ImageUploader (signed uploads, validation) + publish gates + duplicate action
- [ ] Inventory table + StockAdjustDialog + low-stock filter · nightly audit cron
- [ ] Order queue/detail + OrderTransitionButtons + packing slip print + refund recording
- [ ] Taxonomy editors (guardrails) + StoreConfig/zones editor · E5, E6

## Phase 6 — Hardening & launch
- [ ] Owner enters real products (form shakedown → fixes) · demo purge script
- [ ] Domain: purchase, Vercel DNS, Resend SPF/DKIM/DMARC, canonical host
- [ ] Sentry + alerts test-fired · uptime monitor · backup workflow + first restore drill
- [ ] [OWASP_CHECKLIST.md](../SECURITY/OWASP_CHECKLIST.md) pass · [QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md) pass · legal pages · launch

Tracking: this file's checkboxes tick via PRs (each task names its PR); anything added mid-phase goes through [CHANGE_MANAGEMENT.md](CHANGE_MANAGEMENT.md).
