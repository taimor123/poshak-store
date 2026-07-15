# Coding Rules — Poshak

The laws code must obey regardless of author (human or AI). Most are lint/CI-enforced; the rest are review-enforced ([CODE_REVIEW_RULES.md](CODE_REVIEW_RULES.md)).

## UI laws (the user's stated priorities)
1. **Tokens only:** no hex/rgb/hsl literals, no font-family names, no raw px spacing outside the token scale — everything from `tokens.css` ([DESIGN_TOKENS.md](../DESIGN_SYSTEM/DESIGN_TOKENS.md)). CI greps `#[0-9a-fA-F]{3,8}` in `src/` (allowlist: tokens.css, color-registry data).
2. **Reuse before build:** existing component → extend → build at lowest layer — the decision tree in [COMPONENT_ARCHITECTURE.md](../FRONTEND/COMPONENT_ARCHITECTURE.md). New components need their [COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md) row + all [UI_STATES.md](../DESIGN_SYSTEM/UI_STATES.md) states + skeleton twin.
3. Copy follows the voice ([BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)); error/empty copy from the patterns in [EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md).

## TypeScript laws
Strict mode, `any` banned (use `unknown` + narrow) · no non-null assertions on data (`!` allowed only after an explicit runtime check on the same line of sight) · exhaustive switches on enums (`satisfies never` default) · exported functions typed explicitly (no leaking inferred Prisma types across layers — DTOs per [API_DESIGN.md](../BACKEND/API_DESIGN.md)).

## Domain laws (violations are bugs even when tests pass)
Money: paisa ints + `lib/money.ts` only · time: UTC storage, `lib/dates.ts` rendering · stock: `inventory.service.adjust` only · order status: `order.service.transition` only · Prisma: services only · env: `lib/env.ts` only · logging: `lib/logger.ts` only · validation: shared zod schemas, parse-don't-passthrough ([VALIDATION_RULES.md](../BACKEND/VALIDATION_RULES.md)).

## Structure laws
Layer imports flow downward ([ARCHITECTURE_RULES.md](ARCHITECTURE_RULES.md)); features export via `index.ts` barrels; deep-imports lint-banned · file naming kebab-case, exports PascalCase · no `utils.ts`/`helpers.ts` grab-bags — name modules by what they do · colocate tests.

## Hygiene laws
No commented-out code, no `TODO` without an issue link, no `console.log` leftovers · no empty catches ([ERROR_HANDLING.md](../BACKEND/ERROR_HANDLING.md)) · no floating promises · prettier is the formatter, zero style debates · dependencies per the vetting bar in [NODEJS_GUIDELINES.md §Dependencies](../BACKEND/NODEJS_GUIDELINES.md) — AI assistants: **do not add packages without flagging it explicitly in the task summary**.

## Comment policy
Comments state constraints code can't show ("courier requires COD amount on slip", "Cloudinary needs raw body here") — never narrate what the next line does, never leave PR-conversation residue ("fixed per review"). Doc links in comments where an invariant is implemented (`// invariant: ORDER_LIFECYCLE.md transition table`).

## The meta-rule
When a rule here blocks the obviously-right change, the fix is a PR to this doc alongside the code — rules evolve by amendment, never by silent exception.
