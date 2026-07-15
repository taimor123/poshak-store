# Database Performance — Poshak

Keeping the service-layer p95s ([PERFORMANCE_BUDGET.md §Server-side](PERFORMANCE_BUDGET.md)) honest on Neon free tier.

## Query design rules
1. **One view = bounded queries:** PDP ≤ 2, category page ≤ 3 (products + facet counts + config), dashboard ≤ 5. Composition happens in SQL (includes/joins/grouped aggregates), not in app loops — N+1 is the #1 ORM failure mode and it's a review item ([PRISMA_GUIDELINES.md §rule 2](../DATABASE/PRISMA_GUIDELINES.md)).
2. Narrow selects always; no `SELECT *`-shaped includes on list surfaces.
3. Cursor pagination only (offset degrades linearly and skews under writes).
4. Aggregates that would run hot are **denormalized on a schedule**: `popularityScore` nightly ([SORTING_LOGIC.md](../SEARCH_DISCOVERY/SORTING_LOGIC.md)); facet counts computed per-request but on the category-narrowed shortlist (hundreds of rows — cheap).
5. Transactions are milliseconds: no external I/O inside, conditional-UPDATE locks instead of SELECT FOR UPDATE waits ([BACKEND_ARCHITECTURE.md §Transactions](../BACKEND/BACKEND_ARCHITECTURE.md)).

## Neon-specific posture
- **Cold starts (free tier suspends after inactivity):** first query after idle can take 500ms–2s. Accepted at launch; mitigated by catalog traffic mostly hitting the edge cache, and the 5-min cron keeping the DB warm during the day as a side effect. Upgrade trigger: p95 TTFB on dynamic pages breaching budget in weekly review → Neon paid (always-on compute).
- Pooled connections (PgBouncer transaction mode): no session state (no `SET`, no advisory locks held across statements), `connection_limit` low per instance ([DATABASE_ARCHITECTURE.md](../DATABASE/DATABASE_ARCHITECTURE.md)).
- Region co-location with compute (Singapore) — the single biggest latency decision already made.

## Measurement loop
- pino timing wrapper on every service function → p50/p95 per operation in logs; Sentry spans on the slow ones.
- Slow-query threshold 200ms logged with the Prisma query summary (not params — PII).
- Monthly: `pg_stat_statements` top-10 by total time review; `pg_stat_user_indexes` for dead indexes ([INDEXING_STRATEGY.md](../DATABASE/INDEXING_STRATEGY.md)).
- Before adding any index/denormalization: `EXPLAIN ANALYZE` evidence attached to the PR.

## Data-volume outlook (why this stays simple)
Launch scale: < 200 products, < 2k variants, < 100 orders/day → every hot table fits in memory; the strategy is *stay out of the database's way* (indexes right, queries bounded, cache in front). The re-architecture triggers (read replicas, search engine, table partitioning) are all ≥ 50× current volume — documented in [FUTURE_ROADMAP.md](../PRODUCT/FUTURE_ROADMAP.md) horizons, not built speculatively.
