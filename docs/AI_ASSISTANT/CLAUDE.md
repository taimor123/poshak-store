# CLAUDE.md (pointer) — Poshak

**The operational CLAUDE.md lives at the repository root: [/CLAUDE.md](../../CLAUDE.md)** — the tool loads it from there automatically; this copy exists only to satisfy the docs-tree layout and to index the extended AI rules.

## The AI_ASSISTANT rule set
| Doc | Governs |
|---|---|
| [CODING_RULES.md](CODING_RULES.md) | How code is written: tokens-only styling, component reuse, money/time handling, lint-level laws |
| [ARCHITECTURE_RULES.md](ARCHITECTURE_RULES.md) | Layer boundaries, where logic may live, what may import what |
| [CODE_REVIEW_RULES.md](CODE_REVIEW_RULES.md) | The checklist every PR (human- or AI-authored) passes |
| [TASK_EXECUTION_RULES.md](TASK_EXECUTION_RULES.md) | How AI-assisted tasks are scoped, executed, verified, and reported |

## Standing instructions (duplicated from root for emphasis)
1. **No rentals, no marketplace, no multi-vendor — ever.** These are owner decisions, not suggestions.
2. Docs are the spec. When code and docs disagree, flag it; don't silently pick.
3. All colors/fonts from `src/styles/tokens.css` only ([DESIGN_TOKENS.md](../DESIGN_SYSTEM/DESIGN_TOKENS.md)); all UI from library components ([COMPONENT_ARCHITECTURE.md](../FRONTEND/COMPONENT_ARCHITECTURE.md)).
4. Money = integer paisa; stock = conditional UPDATE; status = transition service; every mutation attributed.
5. Scope changes go through [CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md), not through "while I'm here" commits.
