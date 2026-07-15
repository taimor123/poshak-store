# Development Phases — Poshak

The phase structure for v1, elaborating [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) (which holds the locked launch decisions). Task-level breakdown: [TASK_BREAKDOWN.md](TASK_BREAKDOWN.md).

## Phase gates — a phase is *done* when its gate passes, not when its tasks close

| Phase | Scope | Gate (demoable proof) |
|---|---|---|
| **0 — Scaffold** (d1–2) | Repo, Next.js+TS strict, Tailwind, `tokens.css`, shadcn init, Prisma+Docker PG, CI skeleton, Vercel+Neon wired | CI green on a hello-world deploy; tokens smoke test (change `--maroon-700`, see it everywhere) |
| **1 — Foundation** (d2–5) | Full schema+migrations+seed; services skeleton; `sizing.resolveChart` + money + validation primitives **unit-tested**; component library core (`ui/` + PriceBlock, ProductCard, SizeSelector…) on `/dev/components` | Seed renders in Prisma Studio; `/dev/components` shows the core set in all states |
| **2 — Catalog** (w2) | Home (per mockups), category+filters+sort+search, PDP both modes, image pipeline | **Browsable store on a phone** via preview URL; Lighthouse ≥ 85; F1 up to add-to-cart |
| **3 — Cart→COD orders** (w3) | Cart (guest+merge), checkout, `placeOrder` transaction, confirmation/tracking, lifecycle emails, cancellation | **A real COD order end-to-end with emails**; oversell + duplicate-submit tests green (the non-negotiables) |
| **4 — Accounts** (w3–4) | Auth.js (credentials+Google), reset, addresses, history, guest-claim, prefill | E4 journey green ([E2E_TESTING.md](../TESTING/E2E_TESTING.md)) |
| **5 — Admin** (w4) | Dashboard, product CRUD (both modes + chart-override editor + uploader), inventory+ledger, order queue+transitions+packing slip, taxonomy, config | **Bilal test:** owner lists 2 real products unaided < 5 min each; fulfils an order end-to-end |
| **6 — Hardening & launch** (w5) | Real products in, domain+Resend verified, rate limits, Sentry, OWASP pass, QA checklist, demo purge | Launch checklist 100% ([IMPLEMENTATION_PLAN.md §Launch checklist](IMPLEMENTATION_PLAN.md)) |

## Working rules across phases
1. **UI-first discipline:** phase 1's component library is load-bearing — later phases assemble, never invent ([COMPONENT_ARCHITECTURE.md](../FRONTEND/COMPONENT_ARCHITECTURE.md)). If phase 3 needs a component phase 1 missed, it's added to the library properly, not inlined.
2. Phases overlap where dependencies allow (4 alongside 3's tail) but **gates are sequential** — no phase-5 work before phase-3's concurrency tests are green.
3. Each phase ends with a doc-sync pass: what was built vs. what the specs say; drift is fixed in whichever direction the owner rules.
4. Cut line under time pressure: phase 4 (accounts) slips before anything in 3 or 5 does — a store that sells beats a store with profiles ([IMPLEMENTATION_PLAN.md §decisions](IMPLEMENTATION_PLAN.md) flags this tension).

## After launch
Fast-follow order per [MVP_SCOPE.md §OUT triggers](../PRODUCT/MVP_SCOPE.md) and [FUTURE_ROADMAP.md](../PRODUCT/FUTURE_ROADMAP.md); release cadence per [RELEASE_PLAN.md](RELEASE_PLAN.md).
