# Release Plan — Poshak

How software reaches customers, from v1 launch onward. Pipeline mechanics: [CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md).

## Release types

| Type | Scope | Ceremony |
|---|---|---|
| **Continuous** | Fixes, copy, small improvements | PR gate + merge = deployed. No ritual — the pipeline IS the ritual |
| **Feature release** | Customer-visible feature bundle (e.g. bank transfer, returns UI) | Release issue: QA checklist pass, docs synced, release notes, owner sign-off |
| **Launch-class** | v1 launch, payment gateway go-live | Feature ceremony + OWASP pass + rollback rehearsal + support readiness (WhatsApp quick-replies updated) |
| **Hotfix** | Prod is bleeding | Pipeline unskipped (checks still run); QA ceremony waived; post-fix review within 48h |

## The v1 launch sequence (launch-class)
1. Freeze: only launch-checklist items merge in the final 3 days.
2. [QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md) + [OWASP_CHECKLIST.md](../SECURITY/OWASP_CHECKLIST.md) passes recorded in the launch issue.
3. Demo purge → owner's real catalog verified live on the domain.
4. Soft launch (day 0): no announcement; owner + 5 friendly customers place real orders; watch Sentry/logs for 48h.
5. Public launch (day 2+): Instagram announcement only after soft-launch orders delivered clean.
6. Launch week: daily ops review instead of weekly ([MONITORING.md §pulse](../DEVOPS/MONITORING.md)).

## Post-launch cadence
- **Weekly release train** for features (merge-ready things ship Tuesdays PKT morning — never Friday, never during Eid rush without cause).
- Seasonal freeze windows: the 10 days before Eid and lawn-launch weeks are *stability windows* — continuous fixes only, no feature releases while order volume peaks ([OCCASION_SYSTEM.md §calendar](../FASHION_DOMAIN/OCCASION_SYSTEM.md)).
- Release notes: GitHub Releases, date-titled, customer-impact-first bullets ("Bank transfer now available at checkout"), internal changes collapsed below.

## Feature flags & progressive exposure
StoreConfig booleans gate risky customer-visible features (`bankTransferEnabled`, `cardGatewayEnabled`) — deploy dark, enable in admin, disable without a deploy if trouble ([BACKEND_ARCHITECTURE.md §Configuration](../BACKEND/BACKEND_ARCHITECTURE.md)). No percentage rollouts at this traffic — flags are on/off.

## Rollback doctrine
App: re-promote previous Vercel deployment (seconds) · flags: turn off in admin (faster) · DB: forward-fix only ([MIGRATION_STRATEGY.md](../DATABASE/MIGRATION_STRATEGY.md)) · every feature release names its rollback lever in the release issue before merge.

## Sign-off
Owner signs launch-class and feature releases (they own the risk); continuous releases are signed by the green pipeline. A release with an unchecked QA item ships only with a dated owner risk-acceptance note ([QA_CHECKLIST.md §Sign-off](../TESTING/QA_CHECKLIST.md)).
