# Integration Testing — Poshak

Services against **real Postgres** (Dockerized, per-CI-run) — because our highest-stakes bugs are transactional and only reproduce on a real database. This suite owns the release-gating invariants.

## The non-negotiables (release-blocking, from [PRD §8](../PRODUCT/PRD.md))

| Test | Method |
|---|---|
| **No oversell** | Seed variant stock=1 → fire 10 concurrent `placeOrder` calls (Promise.all, real transactions) → exactly 1 order exists, stock=0, 9 clean `STOCK_CONFLICT`s, ledger sums correctly |
| **No duplicate orders** | Same idempotency key twice concurrently → one order, second call returns the replay result |
| **Transition table is closed** | Every illegal transition attempt (scripted from the enum × enum matrix minus legal pairs) throws `IllegalTransitionError`; DB status unchanged; no stray OrderEvent |
| **Ledger balances** | Random walk of 50 mixed operations (orders, cancels, adjustments, returns) → `stock == Σ delta` per variant, `balanceAfter` chain consistent |
| **Snapshot immutability** | Place order → change product price/name/archive it → order items unchanged, order renders |
| **Concurrent transition race** | Two admins confirm the same order simultaneously → one succeeds, one gets 409, exactly one event row |

## Standard coverage (service-level, per feature)

- **Order placement:** COD decrements immediately; totals computed server-side match line math; price-echo mismatch → `PRICE_MISMATCH`; cart cleared only on success; monthly order-number sequence has no gaps under concurrency.
- **Cancellation/returns:** restock happens once (double-cancel guarded); refund records attribute correctly; return QC SELLABLE restocks / DAMAGED doesn't.
- **Cart:** merge on login (union, guest-wins, clamp); revalidation flags (removed/out-of-stock/price-changed) against real catalog mutations.
- **Authz (the A01 suite — [OWASP_CHECKLIST.md](../SECURITY/OWASP_CHECKLIST.md)):** customer calls each admin action → FORBIDDEN; guest token accesses wrong order → NOT_FOUND; anonymous account routes → UNAUTHORIZED. Generated from the [ROLE_PERMISSION_MATRIX.md](../BACKEND/ROLE_PERMISSION_MATRIX.md) so new actions can't dodge it.
- **Catalog integrity:** publish gate rejections (missing images/attributes/contents); category guardrails (no delete with products, no sizeMode change with variants); slug 301 row on rename.
- **Search/filters:** synonym expansion, facet AND/OR semantics, in-stock size filtering against seeded fixtures.
- **Cron jobs:** reservation release idempotence (dormant but tested), DELIVERED→COMPLETED window logic with fixed clock, ledger audit detects a deliberately-corrupted balance.

## Mechanics
`tests/integration/` · vitest, single worker per DB schema (parallelism via schema-per-worker) · migrations applied once per run (`migrate deploy` — same command as prod) · factories seed minimal graphs · external adapters (Resend/Cloudinary) stubbed at the adapter interface with call-recording fakes — we assert *dispatch intent* (NotificationLog rows), not provider behavior · fixed clock injected through a `now()` provider.
