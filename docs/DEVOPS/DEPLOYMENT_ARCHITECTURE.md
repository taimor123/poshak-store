# Deployment Architecture — Poshak

Serverless-first on free tiers, one region strategy, zero servers to patch.

## Topology

```
Customer (PK, mobile 4G)
   │ https
Vercel Edge Network ── static assets, ISR/tag-cached HTML, middleware
   │
Vercel Functions (Node 20, region: sin1 Singapore) ── SSR, server actions, route handlers, cron
   │                                    │                    │
Neon Postgres (sin1, pooled)   Cloudinary (images)    Resend (email)
   │
Upstash Redis (rate limits) · Sentry (errors)
```

Everything co-located in/near Singapore — the customer's RTT to the edge is fixed geography; the server's data round-trips are ours to minimize ([CDN_STRATEGY.md §Pakistan](../MEDIA/CDN_STRATEGY.md)).

## Environments

| Env | App | DB | Data |
|---|---|---|---|
| Local | `pnpm dev` | Docker PG | Seeded demo |
| Preview | Vercel preview per PR | Neon branch (fork of seeded base) | Throwaway |
| Production | Vercel prod | Neon main | Real; `DEMO-` purged at launch |

Domain: `poshak.pk` → Vercel (apex + www 301), DNS at registrar, TLS automatic. Until purchased: `*.vercel.app` ([IMPLEMENTATION_PLAN.md §decisions](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)).

## Free-tier envelope & upgrade triggers ([MONITORING.md](MONITORING.md) watches these)

| Service | Free limit | Upgrade trigger |
|---|---|---|
| Vercel Hobby | 100GB bandwidth, cron ≥ daily granularity*, no team seats | Bandwidth 80% · need sub-daily cron reliability · second teammate → Pro (~$20) |
| Neon Free | 0.5GB storage, autosuspend | p95 breach from cold starts · storage 80% → Launch tier |
| Cloudinary | 25GB/25GB | 80% either |
| Resend | 100/day | 70% (≈ 18 orders/day) |
| Upstash | 10k cmd/day | 80% |

*Vercel Hobby cron limitation: the 5-min reservation sweep is moot at launch (COD-only, no reservations); the daily job fits. When online payments ship, either Vercel Pro or an external pinger (documented decision then).

## Operational properties
Deploys immutable + instantly rollbackable (previous deployment re-promote) · no SSH, no servers, no OS patching — platform-managed · stateless functions (all state in PG/Redis — [NODEJS_GUIDELINES.md §Forbidden](../BACKEND/NODEJS_GUIDELINES.md)) · maintenance mode = env-flagged static page, rehearsed once before launch · disaster recovery: [BACKUP_STRATEGY.md](BACKUP_STRATEGY.md) (RTO/RPO there).
