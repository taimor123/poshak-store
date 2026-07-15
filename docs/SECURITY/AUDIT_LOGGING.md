# Audit Logging — Poshak

Who did what, when — reconstructable for any money, stock, or access question. Operational logging (debugging) is [LOGGING.md](../DEVOPS/LOGGING.md); this doc covers the *evidentiary* layer that lives in the database.

## The audit tables (append-only, no UPDATE/DELETE code paths)

| Table | Records | Written by |
|---|---|---|
| `OrderEvent` | Every status transition: from, to, actorType (CUSTOMER/ADMIN/SYSTEM), actorId, note, timestamp | `order.service.transition()` — same transaction as the change ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)) |
| `InventoryLedger` | Every stock delta: variant, delta, reason, source, refId, actorId, balanceAfter | `inventory.service.adjust()` — the only stock writer ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)) |
| `Refund` | Amount, method, reference, reason, actorId | Refund execution |
| `NotificationLog` | Event, channel, recipient, status, providerRef | Dispatcher ([NOTIFICATION_SYSTEM.md](../COMMUNICATION/NOTIFICATION_SYSTEM.md)) |
| `AdminAuditLog` | Everything else admins change: config saves, role grants, category/chart edits, product publish/archive, customer-data views (support access) — `{ actorId, action, entity, entityId, diff?, timestamp }` | A service-layer `audit()` helper called by admin mutations |

## Coverage rule
**Every admin mutation writes to exactly one of these tables.** New admin action = audit call in the same service function, reviewed via the checklist. Reads are not audited except customer-PII views (the support case — deliberate privacy tripwire, [ROLE_PERMISSION_MATRIX.md](../BACKEND/ROLE_PERMISSION_MATRIX.md)).

## Integrity properties
- Append-only enforced by convention + the tamper tripwire: nightly invariant job (`stock == Σ ledger`, every status has an event) and weekly dump-diff catch rewrites ([DATABASE_SECURITY.md §integrity](../DATABASE/DATABASE_SECURITY.md)).
- `balanceAfter` on ledger rows → discrepancies bisect in O(log n).
- Attribution is non-optional: service signatures require an actor context; SYSTEM actions name their job (`cron:release-reservations`).
- Notes fields never contain customer PII ([DATA_PRIVACY.md §rules](DATA_PRIVACY.md)) — reference ids, not names.

## Surfacing (audit data is only useful if read)
Admin order detail: full OrderEvent timeline · inventory item: ledger history view · admin settings: recent AdminAuditLog feed · dispute process leans on all of it ([DISPUTE_MANAGEMENT.md §Evidence](../BUSINESS/DISPUTE_MANAGEMENT.md)) · retention: audit rows live as long as their parent entity (orders: 7 years).

## What we deliberately don't build
Blockchain/immutability theater, cryptographic log chaining, SIEM integration — disproportionate at this scale. The honest guarantee: tampering requires DB credentials + defeating the tripwires, and the two people with credentials are the owners of the risk. Revisit when staff ≥ 5 or an external compliance requirement arrives.
