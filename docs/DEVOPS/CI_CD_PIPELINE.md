# CI/CD Pipeline — Poshak

GitHub Actions + Vercel. Main is always deployable; everything reaches prod through the same gate.

## Pipeline stages

```
push (any branch)
 └─ quick gate: typecheck · eslint · prettier-check · unit tests · secret-scan (gitleaks)     ~2 min

pull request → main
 ├─ quick gate (above)
 ├─ integration tests (Docker Postgres service, migrate deploy + suite)                      ~4 min
 ├─ build + size-limit diff comment (bundle budgets — PERFORMANCE_BUDGET.md)
 ├─ pnpm audit (fail on high+) · prisma migrate diff (drift check)
 ├─ Vercel preview deploy (Neon branch DB, seeded)
 └─ against preview: Playwright E2E (mobile+desktop projects) · Lighthouse CI (≥85 + CWV asserts) · axe (inside E2E)

merge to main
 ├─ prisma migrate deploy → production DB   (BEFORE app deploy — expand/contract discipline)
 ├─ Vercel production deploy (immutable, previous deployment retained for instant rollback)
 └─ post-deploy smoke: /api/health 200 · home 200 · one PDP 200 · forced Sentry test event
```

## Rules
1. **Branch protection on main:** PR + green checks required; no direct pushes; no force-push. Solo-dev reality: self-merge allowed, but the checks are the reviewer that never sleeps.
2. Migrations deploy before code ([MIGRATION_STRATEGY.md](../DATABASE/MIGRATION_STRATEGY.md)); a failed migration halts the pipeline — the old app keeps running against the (expand-phase-compatible) schema.
3. **Rollback = re-promote previous Vercel deployment** (one click, seconds). DB rollbacks don't exist — forward fixes only; that's why contract-phase migrations wait a deploy cycle.
4. Flaky check policy: a check that flakes twice in a week gets an issue and a quarantine tag — red must always mean broken ([E2E_TESTING.md §flaky](../TESTING/E2E_TESTING.md)).
5. Secrets in CI: GitHub OIDC → Vercel; `DIRECT_DATABASE_URL` scoped to the migration job only; no secrets in logs (actions configured with masking).
6. Cron configuration (`vercel.json` schedules) is code-reviewed like any route change ([BACKEND_ARCHITECTURE.md §Cron](../BACKEND/BACKEND_ARCHITECTURE.md)).
7. Dependabot/Renovate PRs run the full PR gate; majors are reviewed, never auto-merged ([THREAT_MODEL.md #9](../SECURITY/THREAT_MODEL.md)).

## Release rhythm
Continuous to preview; production deploys are merges to main — small and frequent beats big-bang. Customer-visible feature bundles get a release issue with the [QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md) manual pass; hotfixes skip QA ceremony but never skip the pipeline. Versioning: date-based release notes in GitHub Releases ([RELEASE_PLAN.md](../PROJECT_MANAGEMENT/RELEASE_PLAN.md)).
