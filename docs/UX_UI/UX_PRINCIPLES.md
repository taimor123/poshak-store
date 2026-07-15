# UX Principles — Poshak

Seven principles that settle design arguments. When two options both "look fine", the one that better serves a principle wins. Ordered — earlier beats later on conflict.

## 1. Reduce sizing anxiety above all
The #1 reason Pakistani women don't buy dresses online is fit doubt. Every screen answers it earlier than expected: measurement charts one tap away, fit notes above the size selector, garment-flat measurements not body guesses, fabric+yardage for unstitched. If a design hides fit information to look cleaner, it's wrong. ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md))

## 2. Respect the COD customer
COD isn't a fallback; it's how most customers pay. It's pre-selected, never guilt-tripped ("prepay and save!" nudges are banned), and the confirmation tells her exactly how much cash to keep ready. Guest checkout is a right, not a growth-hack removal target.

## 3. The thumb is the cursor
Design for one-handed Android use on a 360px screen in a moving rickshaw. Primary actions live in the bottom thumb zone (sticky bars), touch targets ≥ 44px, bottom sheets over modals, nothing critical hides behind hover. ([MOBILE_FIRST_GUIDELINES.md](MOBILE_FIRST_GUIDELINES.md))

## 4. Honesty is the interface
No fake urgency, no invented scarcity, no pre-ticked upsells, no hidden fees at the last step (shipping shown before payment selection). "Only 2 left" appears only when stock is literally 2. Struck-through prices only when the item genuinely sold at compare-at. Trust converts better than pressure — and it's brand law ([BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)).

## 5. Never strand the user
Every dead end offers a forward path: empty search → bestsellers; sold-out size → notify me; failed action → retry with reason. Errors say what happened *and* what to do next, in plain words, never codes. ([EMPTY_LOADING_ERROR_STATES.md](EMPTY_LOADING_ERROR_STATES.md))

## 6. Speed is a feature, perceived speed doubly so
Under 3s to interactive on 4G, skeletons that match final layout (zero shift), optimistic cart updates with server truth reconciliation. A beautiful page that loads slowly is a broken page. ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md))

## 7. The admin is a user too
Bilal gets the same design care as Ayesha: guarded actions (only legal transitions shown), reasons required for destructive ops, dashboards that are to-do lists not vanity charts. Admin efficiency is customer experience — faster confirm = faster delivery. ([USER_PERSONAS.md](../PRODUCT/USER_PERSONAS.md))

## Decision shortcuts
- Cleaner vs. clearer → clearer.
- One more tap vs. one more doubt → spend the tap to remove the doubt.
- Novel vs. familiar pattern → familiar (this audience shops Instagram + Daraz; don't make them learn).
- Copy: would a shop assistant in Liberty Market say it this way? If not, rewrite. ([UX_COPY per BRAND_GUIDELINES §Voice](../DESIGN_SYSTEM/BRAND_GUIDELINES.md))
