# Backup Strategy — Poshak

What survives a disaster, and how fast we're back. The database is the only irreplaceable state — everything else is rebuildable from the repo + providers.

## Inventory: what needs backing up

| Asset | System of record | Backup |
|---|---|---|
| Database (orders, customers, catalog, ledgers) | Neon | Neon PITR (free tier: ~24h window; paid: 7–30d) **+ weekly logical `pg_dump`** to a private, versioned object-storage bucket (encrypted, owner-held creds) |
| Product images (originals) | Cloudinary | Weekly asset manifest (IDs + URLs) exported with the dump; Cloudinary is durable — the manifest enables re-association, not re-hosting |
| Code, config-as-code, docs | GitHub | Inherent; repo mirrored monthly to a second remote (owner's choice) |
| Env secrets | Vercel + owner's password manager | The password manager IS the backup ([ENVIRONMENT_VARIABLES.md §Storage](ENVIRONMENT_VARIABLES.md)) |
| StoreConfig / taxonomy | Database | Covered by DB backups (it's rows, not env) |
| Sent-email history, logs | Resend/Sentry/Vercel | Not backed up — operational exhaust, NotificationLog rows in DB carry the record that matters |

## Targets
**RPO** (max data loss): 24h via PITR window at launch — honest statement: a worst-case day of orders. Mitigation without spend: the weekly dump + PITR covers catastrophic cases; upgrade to Neon paid (7-day PITR, point-in-time to the minute) is triggered by *the first week of >10 orders/day* — at that volume a lost day is real money.
**RTO** (time to restored service): ≤ 4h — restore dump/PITR to a fresh Neon branch → repoint `DATABASE_URL` → redeploy → smoke test.

## The rules that make backups real
1. **A backup that hasn't been restored is a hope, not a backup:** quarterly restore drill — dump → scratch Neon project → run the app against it → verify an order renders. Logged in the ops journal; QA checklist nags it ([QA_CHECKLIST.md §Data & ops](../TESTING/QA_CHECKLIST.md)).
2. Weekly dump automation: GitHub Actions scheduled job (`pg_dump` via `DIRECT_DATABASE_URL` → encrypt (age) → upload); failure alerts ([MONITORING.md](MONITORING.md)).
3. Dumps encrypted at rest; bucket versioned + lifecycle 90 days; access = owner only.
4. Pre-migration snapshot before any contract-phase migration ([MIGRATION_STRATEGY.md](../DATABASE/MIGRATION_STRATEGY.md)).
5. Deletion discipline applies to backups: anonymization requests note that PII persists in dumps ≤ 90 days (stated in the privacy page — [DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)).

## Disaster scenarios rehearsed on paper
Neon project loss → restore per RTO path · Vercel account loss → redeploy from GitHub to fresh project, re-enter env from password manager, repoint DNS (~2h) · Cloudinary loss → catalog images re-uploadable from owner's originals archive (photography source files kept locally — an owner responsibility, stated here) · GitHub loss → local clones + mirror.
