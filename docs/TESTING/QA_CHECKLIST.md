# QA Checklist — Poshak

The manual pass before any release to production. Automated suites run first ([TESTING_STRATEGY.md](TESTING_STRATEGY.md)); this list covers what machines miss. Copy into the release issue, check every box or write why not ([RELEASE_PLAN.md](../PROJECT_MANAGEMENT/RELEASE_PLAN.md)).

## Real-device pass (an actual mid-range Android phone, real 4G)
- [ ] Golden path F1: browse → filter → PDP → size chart opens → add → checkout → COD order placed — **under 3 minutes, one hand**
- [ ] All lifecycle emails arrive (place a real order to yourself) and render correctly in the Gmail Android app
- [ ] PDP: pinch-zoom works; gallery swipe momentum feels right; sticky add-to-cart bar doesn't cover content; keyboard doesn't hide checkout inputs
- [ ] Unstitched PDP shows contents table, no size UI
- [ ] Rotate device mid-checkout — form state intact
- [ ] Slow-network sanity: skeletons appear, nothing shifts, no white flashes (throttle in dev tools if no bad signal handy)

## Visual & brand (against [DESIGN_SYSTEM/mockups/](../DESIGN_SYSTEM/mockups/))
- [ ] Home matches the approved mockups' hierarchy and warmth at 360px and 1440px
- [ ] `/dev/components`: spot-check 5 components' full state rows ([UI_STATES.md](../DESIGN_SYSTEM/UI_STATES.md))
- [ ] No raw hex/font leaks: change `--maroon-700` in tokens.css locally → every brand surface shifts ([DESIGN_TOKENS.md](../DESIGN_SYSTEM/DESIGN_TOKENS.md) smoke test)
- [ ] PKR formatting everywhere: thousands separators, no decimals, no floats
- [ ] Copy voice spot-check: errors, empty states, emails read like [BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)

## Admin pass (laptop)
- [ ] List one real stitched product (with an override) + one unstitched — each < 5 min, publish gates helpful not hostile
- [ ] Fulfil the test order end-to-end; packing slip prints legibly; tracking required to ship
- [ ] Stock adjust requires reason; ledger row appears; dashboard cards count correctly
- [ ] Wrong-role probe: logged-out and customer sessions hitting /admin URLs get redirected

## Accessibility & resilience
- [ ] Keyboard-only purchase (F1) on desktop — focus always visible, no traps
- [ ] TalkBack pass: PDP fit zone + checkout announce sensibly
- [ ] 200% zoom: checkout usable, nothing clipped
- [ ] `prefers-reduced-motion`: drawers fade, shimmer stops
- [ ] Kill the network mid-add-to-cart → retry toast; mid-place-order → no duplicate order after retry

## Data & ops
- [ ] Seed/demo data absent from prod (`DEMO-` sweep ran)
- [ ] Legal pages live and matching the BUSINESS docs
- [ ] Sentry receives a forced test error; alerts fire
- [ ] Backup restore drill done this quarter ([BACKUP_STRATEGY.md](../DEVOPS/BACKUP_STRATEGY.md)) — if not, schedule before next release
- [ ] Rollback rehearsed: previous deployment re-promotable in Vercel

Sign-off: name + date in the release issue. Anything unchecked ships only with an owner-approved risk note.
