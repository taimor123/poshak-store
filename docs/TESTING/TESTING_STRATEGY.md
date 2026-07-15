# Testing Strategy — Poshak

Test what breaks the business first. A two-person team can't test everything equally, so coverage follows risk, not ritual.

## The risk pyramid (where effort goes)

| Tier | What | Suite |
|---|---|---|
| 1. Money & stock invariants | Oversell, duplicate orders, transitions, ledger balance, refund math, snapshot integrity | Integration tests against real Postgres — **the non-negotiables** ([PRD §8](../PRODUCT/PRD.md)) |
| 2. Domain logic | Size-chart resolution (override ?? category), cart merge/revalidation, money formatting, validation schemas, facet/sort building | Unit tests (vitest) — fast, exhaustive |
| 3. Golden paths | F1 guest COD purchase, F3 unstitched purchase, F7 product listing, F8 fulfilment | Playwright E2E on seeded DB |
| 4. Component behavior | SizeSelector states, QuantityStepper bounds, form errors, states matrix | testing-library, targeted |
| 5. Cross-cutting gates | a11y (axe in E2E), performance (Lighthouse CI), types (tsc), lint | CI jobs |

Explicitly *not* chased: 100% line coverage, snapshot-test farms, unit tests for glue code. A test that never fails differently from the type-checker is deleted.

## Tooling
**vitest** (unit + component) · **Playwright** (E2E + axe) · **testcontainers-style Docker Postgres** for integration (real DB, real transactions — the concurrency bugs we care about don't reproduce on SQLite/mocks) · MSW unnecessary (no client fetching); external adapters get contract-test doubles.

## Data discipline
Factories in `tests/factories/` (product/variant/order builders with sane defaults) · integration/E2E run on a per-run seeded schema, truncated between files, no test order dependence · fixed clock helper for window logic (return windows, badge windows, reservation TTL).

## Definition of done (per PR)
New domain logic → unit tests same PR · new invariant → integration test proving the guard *fails without it* (test the lock by racing it) · bugfix → regression test first · UI feature → states exist on `/dev/components` + E2E only if it's on a golden path. Review enforces via [CODE_REVIEW_RULES.md](../AI_ASSISTANT/CODE_REVIEW_RULES.md).

## CI gates ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md))
tsc + lint + unit (every push) → integration (every PR, Dockerized PG) → E2E + Lighthouse + axe (PR to main) → the [QA_CHECKLIST.md](QA_CHECKLIST.md) manual pass (releases). Suite specifics: [UNIT_TESTING.md](UNIT_TESTING.md) · [INTEGRATION_TESTING.md](INTEGRATION_TESTING.md) · [E2E_TESTING.md](E2E_TESTING.md).
