# Development Setup — Poshak

From clone to running store in under 15 minutes. If a step surprises you, fix the doc in the same PR.

## Prerequisites
Node 20 LTS (`.nvmrc`) · pnpm 9 · Docker Desktop · Git. Windows note: repo lives on a real path without exotic chars; Git Bash or PowerShell both fine (scripts are cross-platform npm scripts).

## First run
```bash
git clone <repo> && cd poshak-store
pnpm install
cp .env.example .env.local          # then fill per ENVIRONMENT_VARIABLES.md — dev works with defaults + Cloudinary dev creds
docker compose up -d db             # postgres:16 on :5433 (non-default port, no clashes)
pnpm db:migrate                     # prisma migrate dev
pnpm db:seed                        # admin user + categories + charts + 30 demo products
pnpm dev                            # http://localhost:3000
```
Seed admin: `admin@poshak.local` / password printed by the seed script (forced rotation flag off in dev). Demo data is `DEMO-` coded ([PRISMA_GUIDELINES.md §Seeding](../DATABASE/PRISMA_GUIDELINES.md)).

## Daily commands
| Command | Does |
|---|---|
| `pnpm dev` | Next dev server (Turbopack) |
| `pnpm db:studio` | Prisma Studio |
| `pnpm test` / `test:int` / `test:e2e` | vitest unit / integration (Docker PG) / Playwright |
| `pnpm lint` · `pnpm typecheck` | The CI gates, locally |
| `pnpm db:reset` | Drop + migrate + seed (safe: refuses when DATABASE_URL isn't localhost) |
| `pnpm emails` | react-email preview server |

## Dev-only surfaces
`/dev/components` (the living component catalog — [COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md)) and `/dev/emails` — both excluded from production builds ([OWASP_CHECKLIST.md A05](../SECURITY/OWASP_CHECKLIST.md)).

## External services in dev
Cloudinary: shared dev folder (`poshak/dev/`), creds in the team vault · Resend: test key — emails render in the preview, sends only to owner inbox · Upstash: optional in dev (rate limiting no-ops without the env var, loudly logged) · payment gateway: absent (COD-only launch).

## Editor & hygiene
VS Code settings + extensions committed (`.vscode/`): ESLint, Prettier (format-on-save), Tailwind IntelliSense, Prisma · pre-commit hook (husky + lint-staged): prettier + eslint on staged files — fast on purpose; the heavy gates live in CI ([CI_CD_PIPELINE.md](CI_CD_PIPELINE.md)) · branch naming `feat/…`, `fix/…`; commits conventional-ish, imperative.

## Troubleshooting quick hits
Port 5433 busy → `docker compose down` strays · Prisma client stale after schema pull → `pnpm db:generate` · Windows EPERM on `.next` → stop dev server before switching branches · fonts flash in dev → normal (next/font dev behavior), verify in `pnpm build && pnpm start`.
