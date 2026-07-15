# Database Security — Poshak

Protecting the data layer. App-layer controls: [BACKEND_SECURITY.md](../BACKEND/BACKEND_SECURITY.md); privacy policy: [DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md).

## Access control

| Principal | Access | Notes |
|---|---|---|
| App runtime | Single DB role via pooled URL: DML on app schema only — **no DDL** | The only credential the app holds |
| Migrations (CI) | Separate role/URL with DDL, used exclusively by `migrate deploy` in CI | Never on laptops post-setup |
| Humans | Neon console (owner account, 2FA) read-mostly; every manual prod query is logged in the ops journal — no exceptions | "Quick prod UPDATE" is how ledgers stop balancing |
| Backups | Neon PITR + weekly logical dumps to private storage ([BACKUP_STRATEGY.md](../DEVOPS/BACKUP_STRATEGY.md)) | Dumps encrypted at rest |

No public network path assumptions: Neon requires TLS (`sslmode=require`); connection strings are secrets ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)) — never in code, logs, or error messages.

## Data protection in the schema

| Data | Treatment |
|---|---|
| Passwords | argon2id hashes only ([AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md)) |
| Reset/verify tokens | SHA-256 hashed at rest, TTL'd, single-use |
| Customer PII (name/phone/address/email) | Plaintext by necessity (fulfillment) — protected by access control + retention rules; **never** in `InventoryLedger`/`OrderEvent` free-text notes (review rule) |
| Card data | **Does not exist here.** Gateway-hosted, always ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |
| Bank details for COD refunds | JSON field, purged 90 days after refund settles (cron) |
| Account deletion | Anonymization script: PII fields → tombstone values, orders/ledger retained ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)) |

## Injection & integrity
- Prisma parameterization + tagged-template raw queries only ([PRISMA_GUIDELINES.md](PRISMA_GUIDELINES.md)); string-built SQL is lint-banned.
- Append-only tables (ledger, events) have no UPDATE/DELETE path in code; the app role could technically do it, so the nightly audit + weekly dump diff is the tamper tripwire (full RLS is overkill for a single-app single-role setup — revisit if roles multiply).
- `CHECK` constraints as last-line invariants (non-negative stock, positive amounts).

## Monitoring & incident
Neon metrics (connections, storage) + Sentry DB-error alerting ([MONITORING.md](../DEVOPS/MONITORING.md)). Suspected compromise: rotate both DB roles immediately → audit ledger/events for tampering via dump diff → PITR restore decision per [SECURITY_POLICY.md §Incidents](../SECURITY/SECURITY_POLICY.md).
