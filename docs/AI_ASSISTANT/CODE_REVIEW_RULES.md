# Code Review Rules — Poshak

Every PR — human- or AI-authored — passes this checklist. Solo-dev reality: CI is the tireless reviewer; this list is the human/AI pass on top. Review comments cite the rule doc, not taste.

## The checklist

### Correctness & domain
- [ ] Invariants respected: money via paisa helpers · stock via `inventory.adjust` · status via `transition` · snapshots untouched · no read-then-write on stock
- [ ] New/changed business logic has tests per the definition of done ([TESTING_STRATEGY.md §DoD](../TESTING/TESTING_STRATEGY.md)); bugfixes have the regression test *first*
- [ ] Error paths: expected failures return envelopes, unexpected throw; no empty catches; user-facing errors follow the copy anatomy

### Security & privacy (any PR touching input, auth, uploads, or new routes)
- [ ] zod at the boundary; parsed output consumed
- [ ] `require*` authz call present (or explicit `// public:` marker); matrix row exists ([ROLE_PERMISSION_MATRIX.md](../BACKEND/ROLE_PERMISSION_MATRIX.md))
- [ ] No PII in logs/notes/errors; no secrets near the client ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md))
- [ ] New external resource/storage/dangerouslySetInnerHTML → security-checklist note in PR description ([FRONTEND_SECURITY.md §Review hooks](../FRONTEND/FRONTEND_SECURITY.md))

### UI (any PR with visual surface)
- [ ] Tokens only — zero literals; library components only; new components have their doc row + full state matrix + skeleton
- [ ] 360px screenshot/recording attached; touch targets ≥ 44px; focus visible; `prefers-reduced-motion` respected
- [ ] Loading/empty/error states implemented, not promised
- [ ] Bundle diff acceptable ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)); new `'use client'` justified

### Architecture
- [ ] Layer boundaries hold ([ARCHITECTURE_RULES.md](ARCHITECTURE_RULES.md)); logic in services; no new abstractions without trigger
- [ ] Schema/route/cache/config changes carry their doc updates in the same PR
- [ ] Cache tags revalidated on mutation; no invented cache keys outside services

### Docs & scope
- [ ] Docs-as-spec: behavior changes update the owning doc; conflicts flagged, not buried
- [ ] PR does one thing; drive-by refactors split out; scope creep routed to [CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md)
- [ ] Migration PRs state lock impact + rollback plan ([MIGRATION_STRATEGY.md](../DATABASE/MIGRATION_STRATEGY.md))

## Review conduct
Blocking vs. nit labeled explicitly · nits don't block merges, they get fixed or become issues · "why" questions answered in code/docs, not just in the PR thread (threads evaporate, docs don't) · AI-authored PRs get extra scrutiny on: hallucinated APIs, silently added dependencies, over-general abstractions, and tests that assert the mock.
