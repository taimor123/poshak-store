# Node.js Guidelines — Poshak

Server-side runtime rules for the Next.js server (Node 20 LTS). Architecture: [BACKEND_ARCHITECTURE.md](BACKEND_ARCHITECTURE.md).

## Runtime & language
- Node 20 LTS pinned via `engines` + `.nvmrc`; **Node runtime for all data routes** (Prisma needs it) — Edge runtime only for middleware.
- TypeScript strict everywhere; `any` banned (lint error) — use `unknown` + narrowing. ESM modules.
- Async/await only; no callback APIs, no floating promises (`@typescript-eslint/no-floating-promises` is CI-blocking) — a dropped promise in order placement is a silent money bug.

## Money & time (the two classic footguns)
- Money: integer paisa + `lib/money.ts` helpers only. No `parseFloat` near money, no `Number` arithmetic on user-input amounts without paisa conversion at the boundary ([FORM_HANDLING.md §Money](../FRONTEND/FORM_HANDLING.md)).
- Time: store UTC, render PKT (`Asia/Karachi`) via `lib/dates.ts` (date-fns-tz). Never `new Date()` string parsing of user input; cron windows computed in UTC.

## Patterns
- **Services are classes-free modules** exporting pure-ish functions taking `(deps, input)` — no DI framework; `lib/db.ts` singleton Prisma client (global-cached in dev against hot-reload connection leaks).
- Side-effect ordering: DB transaction commits **before** emails/webhook-responses fire; email failures never roll back orders ([BACKEND_ARCHITECTURE.md §Email](BACKEND_ARCHITECTURE.md)).
- Every external call (Resend, Cloudinary, gateway) wrapped in the adapter with: timeout (10s default), one retry with jitter for idempotent calls, typed error mapping ([ERROR_HANDLING.md](ERROR_HANDLING.md)).
- No `process.env` reads outside `lib/env.ts` — zod-validated at boot, fail-fast with a named missing-var error ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)).
- Crypto: `crypto.timingSafeEqual` for token compares (guest order tokens, cron secrets); `crypto.randomUUID()` for ids where not DB-generated.

## Logging & errors
- `pino` structured logs via `lib/logger.ts` — no bare `console.*` in server code (lint rule). Correlation fields: `orderNo`, `userId` (hashed), `requestId` ([LOGGING.md](../DEVOPS/LOGGING.md)).
- Throw typed domain errors from services; edges map them ([ERROR_HANDLING.md](ERROR_HANDLING.md)). Never `throw new Error('failed')` — every error names what failed.

## Dependencies
- Adding a dependency requires: maintained (< 6 months since release), no install scripts, license check, size check for anything client-shipped. `pnpm` with committed lockfile; renovate weekly batch PRs ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)).
- Prefer platform: `fetch` over axios, `crypto` over uuid libs, `URL` over query-string libs.

## Forbidden
`eval`/`new Function` · synchronous fs in request paths · long-running in-process timers for business logic (cron routes own scheduling) · module-level state that assumes single instance (serverless!) — anything needing cross-request state uses the DB or Redis.
