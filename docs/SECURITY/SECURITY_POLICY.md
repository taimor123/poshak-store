# Security Policy — Poshak

The program-level view: principles, responsibilities, and incident response. Layer specifics: [THREAT_MODEL.md](THREAT_MODEL.md) · [OWASP_CHECKLIST.md](OWASP_CHECKLIST.md) · [AUTH_SECURITY.md](AUTH_SECURITY.md) · [../BACKEND/BACKEND_SECURITY.md](../BACKEND/BACKEND_SECURITY.md) · [../FRONTEND/FRONTEND_SECURITY.md](../FRONTEND/FRONTEND_SECURITY.md) · [../DATABASE/DATABASE_SECURITY.md](../DATABASE/DATABASE_SECURITY.md) · [DATA_PRIVACY.md](DATA_PRIVACY.md).

## Principles
1. **Defense in depth** — every control assumed bypassable; authz checked at middleware AND layout AND action.
2. **Least data** — what we don't store can't leak (no card data, minimal PII, hashed logs).
3. **Fail closed** on auth/validation/money; fail soft on display enrichment.
4. **Boring and auditable beats clever** — append-only logs, attributed mutations, no manual prod pokes.
5. Security work is release work: the OWASP pass gates launch; security-relevant PRs carry the checklist ([CODE_REVIEW_RULES.md](../AI_ASSISTANT/CODE_REVIEW_RULES.md)).

## Responsibilities (two-person reality)
Owner: secrets custody, access grants, incident commander, monthly review. Developer/AI-assisted work: checklist compliance per PR. Both: dependency alerts (Renovate/audit) triaged within a week, critical CVEs within 24h.

## Access inventory (who can touch what)
Vercel + Neon + Cloudinary + Resend + registrar accounts: owner-held, 2FA mandatory, password-manager-stored, no shared credentials · GitHub repo: owner + collaborators, branch protection on main · prod DB roles per [DATABASE_SECURITY.md](../DATABASE/DATABASE_SECURITY.md) · admin app accounts: named individuals, 8h sessions, granted/revoked via logged admin action.

## Incident response

| Sev | Definition | Response |
|---|---|---|
| S1 | Active breach / data exposure / payment tampering | Immediately: rotate affected secrets, disable affected surface (maintenance mode if needed), preserve logs; assess within 24h; notify affected customers within 72h with facts + remediation |
| S2 | Vulnerability discovered, no evidence of exploitation | Fix ≤ 72h; review logs for prior exploitation |
| S3 | Suspicious activity (auth spikes, webhook forgeries) | Investigate ≤ 1 week; tune alerts |

Playbook basics: every incident gets a timeline doc (what, when, blast radius, fix, prevention); post-incident action items land in [TECHNICAL_DEBT.md](../PROJECT_MANAGEMENT/TECHNICAL_DEBT.md) with owners; alert wiring per [MONITORING.md](../DEVOPS/MONITORING.md).

## Vulnerability reports (external)
`security@poshak.pk` (aliased to owner) published on the site footer + `/.well-known/security.txt`. Good-faith reporters: acknowledged ≤ 48h, never threatened, thanked publicly if desired. No bug bounty at this scale — but honesty about that in the security.txt.

## Review cadence
Monthly: access inventory + alert noise + dependency posture. Quarterly: this doc + threat model refresh + secrets rotation ([ENVIRONMENT_VARIABLES.md §Rotation](../DEVOPS/ENVIRONMENT_VARIABLES.md)). Pre-launch and pre-payment-gateway: full [OWASP_CHECKLIST.md](OWASP_CHECKLIST.md) pass.
