# Backend Security — Poshak

Server-side security rules. Companion docs: [SECURITY_POLICY.md](../SECURITY/SECURITY_POLICY.md) (program), [THREAT_MODEL.md](../SECURITY/THREAT_MODEL.md) (what we defend against), [AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md), [FRONTEND_SECURITY.md](../FRONTEND/FRONTEND_SECURITY.md).

## The prime directive
**Never trust the client.** Every price, total, stock count, role, and ownership claim is recomputed/re-checked server-side. Client-supplied totals are echoes for mismatch detection only ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)).

## Controls by category

| Category | Controls |
|---|---|
| Injection | Prisma parameterization everywhere; the few raw queries (ledger audit, search tsvector) use `$queryRaw` tagged templates — string-built SQL is lint-banned |
| AuthZ | `require*` on every action ([AUTHORIZATION.md](AUTHORIZATION.md)); ownership predicates in queries; deny-by-default |
| Secrets | Env-only via validated `lib/env.ts`; never logged; rotation ≤ 1 day on suspicion; distinct per environment ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)) |
| Rate limiting | Upstash sliding window: auth 10/15min/IP, order 5/hr/phone + 20/hr/IP, webhook 60/min, back-in-stock 5/hr/email; 429 with Retry-After |
| Webhooks | Signature verify before parse; idempotent by providerRef; raw-body route ([PAYMENT_FLOW.md §Webhook rules](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |
| Tokens | Guest order tokens HMAC-SHA256, constant-time compare, scoped to one order; reset/verify tokens single-use, hashed at rest, TTL'd |
| Enumeration | Uniform 404s (order tokens), uniform auth errors, uniform reset responses; order numbers are sequential *by design* (business readability) — which is exactly why order access never keys on knowing the number |
| Uploads | Signed-URL direct-to-Cloudinary, admin-only signing, folder/format/size constrained in the signature ([FILE_UPLOAD_SECURITY.md](../MEDIA/FILE_UPLOAD_SECURITY.md)) |
| Headers/transport | HTTPS only (HSTS via Vercel); security headers per [FRONTEND_SECURITY.md §CSP](../FRONTEND/FRONTEND_SECURITY.md) |
| PII | Minimization + hashing in logs; retention & deletion per [DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md) |
| Money | Integer paisa, server math only, refunds attributed + referenced, at-most-one PAID payment per order (partial unique index) |
| Dependency/supply chain | pnpm audit CI gate; no postinstall scripts; lockfile committed; Renovate weekly ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)) |
| DoS hygiene | Length caps on all inputs; cursor pagination; query cost ceilings (max 100 items/page); cron sweeps bounded per run |

## Admin-surface hardening
Admin session 8h absolute · every admin mutation writes attribution (actorId) into OrderEvent/InventoryLedger/audit rows ([AUDIT_LOGGING.md](../SECURITY/AUDIT_LOGGING.md)) · no bulk-destructive endpoints exist (no "delete all", no unscoped updates) · seed admin credentials rotated at first prod login.

## Incident readiness
Sentry alerts on: webhook signature failures (> 3/hr), auth failure spikes, 500-rate anomaly, ledger-audit mismatch. Response playbook + severity levels: [SECURITY_POLICY.md §Incidents](../SECURITY/SECURITY_POLICY.md). The OWASP pass before launch: [OWASP_CHECKLIST.md](../SECURITY/OWASP_CHECKLIST.md).
