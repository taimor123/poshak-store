# Monitoring — Poshak

Know it's broken before a customer WhatsApps about it. Free-tier tooling: Sentry + Vercel analytics + provider dashboards + one external uptime pinger.

## What's watched

| Signal | Tool | Alert threshold → channel |
|---|---|---|
| Uptime (home, /api/health) | UptimeRobot (free, 5-min) | 2 consecutive fails → owner email + phone push |
| Unhandled errors | Sentry | Any new issue on money paths (checkout/order/payment) → immediate email; others daily digest |
| Error rate anomaly | Sentry alert rule | > 20 events/hr → email |
| placeOrder failures | Log-based Sentry metric | > 5% of attempts/hr → immediate |
| Webhook signature failures (post-gateway) | Sentry | > 3/hr → immediate ([THREAT_MODEL.md #8](../SECURITY/THREAT_MODEL.md)) |
| Ledger audit mismatch | Nightly cron result | Any → immediate ([INVENTORY_FLOW.md §Audit](../ECOMMERCE_CORE/INVENTORY_FLOW.md)) |
| Cron job failures | Cron self-report + Sentry | Any daily-job failure → email |
| CWV field data | Vercel Speed Insights / GSC | Budget breach trend → weekly review item ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)) |
| Quotas: Resend 70% · Cloudinary/Vercel/Neon/Upstash 80% | Provider alerts where available, else weekly manual check | → upgrade decision ([DEPLOYMENT_ARCHITECTURE.md §envelope](DEPLOYMENT_ARCHITECTURE.md)) |
| Email bounces/complaints | Resend webhook → NotificationLog | Complaint rate > 0.5% → investigate |
| Auth failure spikes | Log-based metric | 10× baseline/hr → email ([AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md)) |

## Business pulse (dashboard, not alerts)
Admin dashboard is the daily business monitor (orders, revenue, low stock — [SCREEN_SPECIFICATIONS.md §Dashboard](../UX_UI/SCREEN_SPECIFICATIONS.md)). Weekly ops review adds: conversion snapshot, COD refusal count, p95 table vs budgets, zero-result searches, quota levels — a 20-minute standing checklist, outcomes noted in the ops journal.

## Alert hygiene
Every alert is **actionable** — if it fires and the response is "ignore", the threshold changes or the alert dies (alert fatigue is how real incidents get missed) · alerts route to the owner's email + phone; no Slack theater for a two-person team · each alert names its runbook line (what to check first) · test-fire every alert once at launch ([QA_CHECKLIST.md §Data & ops](../TESTING/QA_CHECKLIST.md)).

## Deliberately not deployed
Grafana/Prometheus stacks, log aggregation SaaS, APM beyond Sentry traces, status page — disproportionate until traffic or team size demands them. The upgrade trigger for "real" observability: first time an incident's root cause couldn't be found from Sentry + Vercel logs + pino output ([LOGGING.md](LOGGING.md)).
