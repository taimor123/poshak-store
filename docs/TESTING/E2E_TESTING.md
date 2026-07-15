# E2E Testing — Poshak

Playwright against a full local build + seeded Postgres. E2E is expensive — it covers the golden paths and the flows where only a real browser tells the truth (sticky bars, sheets, hydration, back-button).

## The suite (kept deliberately small)

| # | Flow | Key assertions |
|---|---|---|
| E1 | **F1 guest COD purchase** (mobile viewport 360×800) | Category filter → PDP size select (disabled chip untappable) → add to cart → checkout validation (bad phone rejected, city sets fee) → place order → confirmation shows order # → DB order exists with correct paisa totals → tracking link (guest token) renders timeline |
| E2 | **F3 unstitched purchase** | Unstitched PDP shows contents table, no size UI → packet qty → same checkout |
| E3 | **Checkout race** (two contexts, last unit) | One confirmation, one stock-conflict banner naming the item — the E2E twin of the integration invariant |
| E4 | **Account journey** | Register → verify banner → guest order claimed (same email) → address saved → logged-in checkout pre-filled → cancel order self-serve → restock verified via admin |
| E5 | **F7 admin lists both product modes** | Stitched w/ chart override (edited cell highlighted, persists) + unstitched w/ contents rows → publish gates fire on missing images → products live on storefront |
| E6 | **F8 admin fulfils** | Confirm → packed → ship (tracking required — blocked without) → delivered; illegal transition buttons absent; OrderEvent timeline complete; emails recorded in NotificationLog |
| E7 | **Cart resilience** | Add → admin zeroes stock → cart shows warning, checkout blocked → resolve → proceeds. Back-button: checkout form state survives navigation ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)) |
| E8 | **Search & filters** | "lawn kurti" finds attribute matches; facet URL shareable (open in new context = same state); zero-result page shows rescue rails |

## Cross-cutting assertions baked into the runs
- **axe scan** on home/category/PDP/cart/checkout during E1/E2 — violations fail ([ACCESSIBILITY_GUIDELINES.md](../UX_UI/ACCESSIBILITY_GUIDELINES.md)).
- Skeleton→content swap causes no layout shift (Playwright CLS probe on category + PDP).
- No console errors on any visited page (hard assertion).
- Screenshot on failure + trace retained; flaky tests get quarantined-with-issue within a day, never retried-into-green silently.

## Mechanics
`tests/e2e/` · runs on PR-to-main + nightly against preview deploys ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)) · seeded via the same factories/seed script (`DEMO-` data) · two projects: `mobile` (Pixel-class, default) and `desktop` (1366×768, admin suites) · email side effects asserted via NotificationLog/DB, not real inboxes (Resend stub in test env) · Lighthouse CI runs as a sibling job on the same preview URL ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)).
