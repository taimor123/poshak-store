# Implementation Plan — Poshak V1

Status: Agreed 2026-07-10 · Supersedes nothing — this sequences the existing docs into a build order. When this plan and a spec doc disagree on *scope*, this plan wins for v1; the spec docs remain the source for *behavior*.

## Locked launch decisions (from owner Q&A, 2026-07-10)

| Decision | Choice | Consequence |
|---|---|---|
| Payments at launch | **COD only** | Payment provider adapter is stubbed (interface + COD implementation). No reservations needed at launch — every order decrements stock at placement. Card/bank land post-launch behind the existing [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md) design. |
| Scope | **Lean MVP** | Self-serve returns, back-in-stock, wishlist, collections UI deferred. Returns handled by admin manually (cancel/refund tools still exist). |
| Inventory | **Real products, < 50 SKUs** | No bulk import. Product form must be excellent; seed script used only for development. |
| Infrastructure | **Free tiers** | Vercel Hobby + Neon free + Cloudinary free + Resend free. Watch: Neon cold starts, Resend 100 emails/day cap — fine at launch volume. |
| Accounts | **Guest checkout + customer accounts** | Auth.js v5 with credentials + Google. This is the largest optional chunk kept in scope (~1 extra week) — order history, saved addresses, password reset included. |
| Categories at launch | **Unstitched, Ready to Wear, Formals** (no Bridal) | Both product modes needed from day one (fabric-contents AND full size system). Bridal category hidden until stocked. |
| Domain | **Will buy soon** | Build domain-ready; until verified with Resend, customer emails only work to test inboxes — launch blocker is buying the domain, not code. |
| Timeline | **ASAP — weeks** | Sequence below optimizes for "sellable store live", not spec completeness. |

## Build phases

### Phase 0 — Scaffold (days 1–2)
create-next-app (TS strict, Tailwind, App Router) · Prisma + Docker Postgres · `tokens.css` from [COLOR_SYSTEM.md](../DESIGN_SYSTEM/COLOR_SYSTEM.md)/[TYPOGRAPHY_SYSTEM.md](../DESIGN_SYSTEM/TYPOGRAPHY_SYSTEM.md) · shadcn/ui init · directory layout per [FRONTEND_ARCHITECTURE.md](../FRONTEND/FRONTEND_ARCHITECTURE.md) · CI (typecheck, lint, vitest) · Vercel + Neon wired.

### Phase 1 — Domain foundation (days 2–5)
Prisma schema from [DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md) (skip Reservation, ReturnRequest tables' UI but keep tables — migrations are cheap now, painful later) · seed: categories ([CATEGORY_TAXONOMY.md](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md) minus Bridal), attribute sets, size charts, 20 demo products · services skeleton: `catalog`, `sizing.resolveChart` (the override logic — unit-test this first), `inventory.adjust` + ledger, `config`.

### Phase 2 — Catalog, read-only storefront (week 2)
Home (per the approved mockups in [docs/design/mockups/](../DESIGN_SYSTEM/mockups/)) · category pages with filters/sort in URL · search · PDP with size selector + override-aware chart (stitched) and fabric-contents table (unstitched) · Cloudinary rendering pipeline. **Milestone: browsable store with demo data on vercel.app.**

### Phase 3 — Cart → COD checkout → orders (week 3)
Cart (guest localStorage + server, merge rules per [CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md)) · single-page checkout ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)) · `order.service.place()` — atomic conditional-decrement transaction + idempotency key · order confirmation + guest-token tracking page · emails: placed/confirmed/shipped/delivered/cancelled (Resend, react-email) · **the two concurrency tests (oversell, duplicate submit) — non-negotiable before anything sells.**

### Phase 4 — Accounts (week 3–4, parallel-ish)
Auth.js: credentials + Google, password reset · saved addresses, order history · guest-order claim on matching verified email · checkout pre-fill.

### Phase 5 — Admin panel (week 4)
Role-gated `/admin` · product form (both modes, size-chart override editor, image upload with validation) · inventory table + adjust dialog · order queue with guarded transitions + packing slip · dashboard action cards · StoreConfig editor (shipping zones, thresholds).

### Phase 6 — Launch hardening (week 5)
Real products entered by owner (form usability shakedown) · buy domain → Vercel + Resend verification · rate limiting · Sentry · Lighthouse ≥ 85 pass on 360px · seed data wiped from prod · launch checklist below.

## Launch checklist (gate)
1. COD purchase end-to-end on a real phone, all emails received.
2. Concurrency tests green (no oversell, no duplicate orders).
3. Admin lists one stitched + one unstitched product in < 5 min each.
4. Domain live, emails delivering to non-test addresses.
5. Order cancel → restock → ledger balances verified.
6. Legal pages published (shipping/returns policy, privacy).

## Post-launch fast-follows (rough priority)
1. Bank transfer + proof upload (unlocks Farah-persona high-value orders).
2. Self-serve returns flow.
3. Card gateway (Safepay or PayFast — decide when merchant account approved) + reservation flow.
4. Back-in-stock notifications, wishlist.
5. Collections/landing pages (Eid Edit, seasonal), WhatsApp notifications.
6. Bridal category when stocked.

## Spec deltas this plan creates
- [PRD.md](../PRODUCT/PRD.md) G4 (online payments) and release criterion 2 → moved to post-launch (annotated there).
- [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md) CARD/BANK sections are design-complete but dormant until fast-follow 1/3.
- [FEATURE_SPECIFICATION.md](../PRODUCT/FEATURE_SPECIFICATION.md) items marked P1 that are now post-launch: back-in-stock, wishlist, collections, bank transfer.
