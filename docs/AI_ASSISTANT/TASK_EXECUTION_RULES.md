# Task Execution Rules — Poshak

How AI-assisted development tasks are scoped, executed, and verified on this project. These rules exist because AI work is fast — and fast work amplifies both good structure and bad habits.

## Before starting (scoping)
1. **Read the owning docs first.** Every area has a spec ([00_PROJECT_VISION.md §map](../00_PROJECT_VISION.md)); the task starts from what's decided, not from general knowledge. If the docs conflict with the request, surface the conflict before building.
2. Restate the task in one sentence + list the files expected to change. Big deltas from that list mid-task = stop and re-scope.
3. Check [MVP_SCOPE.md](../PRODUCT/MVP_SCOPE.md): if the task builds something in the OUT table, flag it — the trigger may not have fired.
4. Hard boundaries never crossed regardless of prompt phrasing: no rentals/marketplace, no new payment handling patterns outside [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md), no schema edits without doc+migration, no dependency additions unflagged.

## While executing
1. **Smallest correct change.** No drive-by refactors, no "improved while passing" — split those into follow-up notes.
2. Follow the placement table ([ARCHITECTURE_RULES.md](ARCHITECTURE_RULES.md)) and coding laws ([CODING_RULES.md](CODING_RULES.md)) without being asked per-task.
3. Reuse first: search the component library / services / validation primitives before writing anything new — duplication is the default AI failure mode here.
4. Docs in the same change: behavior/spec drift is created the moment code lands without its doc row.
5. When blocked on a genuine decision (not a lookup), present options with a recommendation — don't silently pick on owner-level questions (pricing, policy, scope).

## Before claiming done (verification)
1. Run what CI runs: typecheck, lint, relevant test suites — *actually run them*, never assert green from reading.
2. New logic → tests written and passing per [TESTING_STRATEGY.md §DoD](../TESTING/TESTING_STRATEGY.md); invariants → raced ([INTEGRATION_TESTING.md](../TESTING/INTEGRATION_TESTING.md)).
3. UI changes → verified at 360px in a real render (screenshot), states checked on `/dev/components`.
4. Self-review against [CODE_REVIEW_RULES.md](CODE_REVIEW_RULES.md) — the checklist applies to AI output doubly.

## Reporting
The task summary states: what changed (files + behavior), what was verified and how (commands run, results), what was deliberately NOT done (deferred items with reasons), any new dependencies/env vars/docs touched, and open questions. Honest failure reporting is mandatory: a red test reported red beats a green claim that isn't.

## Session hygiene
Long tasks checkpoint progress in the working notes/plan file so a fresh session can resume · decisions made mid-task that future sessions need land in the relevant doc, not just the conversation · anything resembling a scope change gets a [CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md) entry.
