# Change Management — Poshak

How scope, specs, and decisions change without chaos. The docs are the spec ([CLAUDE.md](../../CLAUDE.md)); this is the process for changing the spec.

## Decision registry (the changes that need the owner)

| Class | Examples | Who decides | Recorded where |
|---|---|---|---|
| **Locked scope** | Rentals, marketplace, market/currency, sell-only model | Owner only — and these are *re-affirmed* locked; the default answer is no | [00_PROJECT_VISION.md §Non-negotiables](../00_PROJECT_VISION.md) + memory |
| **Business policy** | Return window, shipping fees, final-sale rules, pricing | Owner | BUSINESS docs + StoreConfig |
| **Launch scope** | Pulling an OUT-table feature forward, slipping a phase | Owner, on a trigger/evidence basis | [MVP_SCOPE.md](../PRODUCT/MVP_SCOPE.md) / [DEVELOPMENT_PHASES.md](DEVELOPMENT_PHASES.md) |
| **Architecture** | New external service, stack swap (e.g. Drizzle), new abstraction class | Owner + written trade-off note | The owning engineering doc + [ARCHITECTURE_RULES.md](../AI_ASSISTANT/ARCHITECTURE_RULES.md) |
| **Design system** | Token values (rebrand), new component classes, voice changes | Owner (UI is the stated main focus) | [DESIGN_TOKENS.md §Change protocol](../DESIGN_SYSTEM/DESIGN_TOKENS.md) etc. |
| **Everything else** | Implementation detail within the specs | Whoever's building, via PR | Code + doc sync |

## The change flow (lightweight on purpose)
1. **Propose:** an issue (or PR description for small spec edits) stating: what changes, why now (trigger/evidence), what it costs (time/complexity/risk), which docs it touches.
2. **Decide:** owner for the classes above; decisions get one line in the decision log below (date, decision, why) — the log prevents re-litigating.
3. **Sync:** the change lands in docs and code in the same PR wherever possible; docs-only changes are fine (spec ahead of code), code-without-docs is not.
4. **Propagate:** cross-referenced docs checked (the doc map in [00_PROJECT_VISION.md](../00_PROJECT_VISION.md) helps); CLAUDE.md updated if a hard rule moved.

## Decision log
| Date | Decision |
|---|---|
| 2026-07-10 | No rentals ever; Pakistani market; eastern-wear focus (owner correction of initial template) |
| 2026-07-10 | Launch: COD-only, lean MVP, guest+accounts, Unstitched/Pret/Formals, <50 SKUs, free tiers, domain soon, ASAP timeline (owner Q&A) |
| 2026-07-11 | UI is the main focus; single-file theming (tokens.css) + reusable-component architecture mandated (owner) |
| 2026-07-11 | Doc tree expanded to full structure; rental/marketplace/seller/commission docs intentionally omitted; Prisma retained over template's Drizzle |

## Anti-patterns this process exists to stop
Scope creep via "while I'm here" commits · verbal decisions that evaporate · specs drifting behind code until the docs are fiction · re-arguing settled decisions without new evidence · AI sessions "helpfully" reintroducing excluded features ([TASK_EXECUTION_RULES.md §boundaries](../AI_ASSISTANT/TASK_EXECUTION_RULES.md)).
