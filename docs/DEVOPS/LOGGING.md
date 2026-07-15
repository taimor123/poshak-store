# Logging — Poshak

Structured, correlated, PII-safe. Logs answer "what happened to order PSK-202607-0042?" in one grep. The evidentiary audit layer is separate ([AUDIT_LOGGING.md](../SECURITY/AUDIT_LOGGING.md)).

## Stack
`pino` via `lib/logger.ts` (the only logging import) → stdout → Vercel log drain (built-in retention ~1 day on Hobby; **errors and money-path events also land in Sentry as breadcrumbs/events**, which is the durable store at launch). If retention proves insufficient in practice: Axiom/Betterstack free tier via drain — trigger documented in [MONITORING.md §Deliberately not deployed](MONITORING.md).

## Log shape (every line)
```json
{ "level":"info", "time":…, "requestId":"…", "action":"placeOrder",
  "orderNo":"PSK-202607-0042", "userHash":"u_ab12…", "ms":214, "ok":true, "msg":"order placed" }
```
- `requestId`: generated per request (middleware), threaded through services via context — the correlation key.
- Actor fields: `userHash` (SHA-256 of id, salted) or `actor:"admin:<id>"` for admin ops (admin ids aren't sensitive), `guest:true` otherwise.
- Timing fields from the service wrapper ([API_PERFORMANCE.md §Measurement](../PERFORMANCE/API_PERFORMANCE.md)).

## What gets logged at which level

| Level | Events |
|---|---|
| `error` | Unexpected exceptions (with stack), external-adapter failures after retries, cron job failures, invariant-check failures |
| `warn` | Expected-but-notable: stock conflicts, rate-limit hits, payment mismatches, webhook replays, validation floods from one IP |
| `info` | Business events: order placed/transitioned, payment state changes, refunds, stock adjustments, email dispatched, admin logins |
| `debug` | Dev-only (compiled out of prod by level config) |

## PII rules (hard — [DATA_PRIVACY.md §Engineering](../SECURITY/DATA_PRIVACY.md))
Never logged: names, addresses, emails, full phones, passwords/tokens/secrets, request bodies on auth/checkout routes. Allowed: orderNo, hashed user ids, phone last-4 (`…4567`) when courier debugging demands it, city (zone debugging). Sentry: `beforeSend` scrubber strips the same + cookies/headers.

## Rules
1. `console.*` is lint-banned server-side outside `lib/logger.ts`; client console clean in prod ([FRONTEND/ERROR_HANDLING.md](../FRONTEND/ERROR_HANDLING.md)).
2. Log the *event*, not the loop — no per-item spam inside batch jobs; summarize (`{ released: 4, failed: 0 }`).
3. Every `error`-level line is worth waking up for or it's a `warn` — level discipline is alert discipline ([MONITORING.md](MONITORING.md)).
4. Messages are static strings + fields (greppable/aggregatable), never interpolated prose.
