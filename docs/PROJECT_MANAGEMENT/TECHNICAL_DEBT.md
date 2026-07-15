# Technical Debt — Poshak

Debt is a tool: some is taken deliberately with a repayment trigger; the rest is rot and gets paid down continuously. This register keeps both honest.

## Deliberate debt taken at launch (with repayment triggers)

| # | Debt | Why accepted | Repayment trigger |
|---|---|---|---|
| 1 | No online payments (COD only) | Owner decision — speed to launch | Merchant account approved + 100 COD orders ([MVP_SCOPE.md](../PRODUCT/MVP_SCOPE.md)) |
| 2 | Manual returns (no self-serve UI) | Volume too low to justify | ~5 return requests/week |
| 3 | Neon free tier cold starts | PKR 0 infra mandate | p95 TTFB budget breach in weekly review |
| 4 | ~24h RPO (free PITR + weekly dumps) | Cost | First week of >10 orders/day → Neon paid ([BACKUP_STRATEGY.md](../DEVOPS/BACKUP_STRATEGY.md)) |
| 5 | No admin 2FA | Fast launch; 8h sessions + lockouts interim | **Hard gate: before card payments go live** ([AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md)) |
| 6 | Landed cost tracked off-app (owner's sheet) | Margin reporting isn't launch-critical | Owner asks for margin dashboards |
| 7 | Manual courier tracking entry | No courier API contract yet | ≥ 30 orders/day of data entry pain |
| 8 | Log retention ≈ 1 day (Vercel Hobby) beyond Sentry | Free tier | First incident where logs were missing ([LOGGING.md](../DEVOPS/LOGGING.md)) |
| 9 | Facet queries unindexed beyond category narrowing | Catalog < 200 SKUs | 5k SKUs or slow-query log evidence ([INDEXING_STRATEGY.md](../DATABASE/INDEXING_STRATEGY.md)) |
| 10 | No staging beyond preview branches | Two-person team | A second full-time developer |

## Rot rules (the debt we don't accumulate)
- **Boy-scout at the seam:** code touched gets brought to current rules ([CODING_RULES.md](../AI_ASSISTANT/CODING_RULES.md)) — but only the touched seam, not drive-by rewrites.
- TODOs require issue links (lint) — orphan TODOs are deleted or promoted weekly.
- Dependency updates ride the weekly Renovate batch; skipping two cycles in a row needs a reason in the ops journal.
- Doc drift is debt class zero: fixed in the PR that finds it, or filed same-day ([CHANGE_MANAGEMENT.md §Sync](CHANGE_MANAGEMENT.md)).
- Flaky tests quarantined-with-issue within a day ([CI_CD_PIPELINE.md §rule 4](../DEVOPS/CI_CD_PIPELINE.md)); a quarantine older than 2 weeks becomes a debt row here.

## Register discipline
New debt = new row (what, why, trigger) in the PR that takes it — untracked debt is the only forbidden kind · monthly review alongside the security review: fire any tripped triggers into scheduled work · post-incident action items land here with owners · rows are deleted when paid, with the paying PR linked in history.

## Debt we refuse on principle
Skipped tests on money/stock paths · "temporary" direct-Prisma shortcuts · unvalidated inputs "because internal" · hardcoded business numbers · copy-pasted components with drift ([COMPONENT_ARCHITECTURE.md §Reuse](../FRONTEND/COMPONENT_ARCHITECTURE.md)) — these aren't debt, they're defects with a delay timer.
