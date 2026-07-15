# Product Lifecycle — Poshak

How a product moves from idea to archive. Catalog data model: [DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md); admin form: [SCREEN_SPECIFICATIONS.md §Product form](../UX_UI/SCREEN_SPECIFICATIONS.md).

## States (`Product.status`)

```
DRAFT ──publish (validation gate)──► PUBLISHED ──archive──► ARCHIVED
  ▲                                      │                     │
  └────────── unpublish ─────────────────┘        restore ─────┘ (→ DRAFT, re-validated before re-publish)
```

| State | Storefront | Admin | Stock |
|---|---|---|---|
| DRAFT | Invisible (direct URL → 404) | Editable freely | Holdable but not sellable |
| PUBLISHED | Live, indexable | Editable (edits go live immediately — see rules) | Sellable |
| ARCHIVED | Invisible; URL → 410 + related products | Read-only + restore; excluded from default lists | Frozen; warning if stock > 0 |

## Publish validation gate (hard checks, listed with jump-links in the form)
1. Category assigned (leaf only) · name 3–120 chars · description ≥ 40 chars · price > 0.
2. Images ≥ 3 valid per [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md) with cover chosen.
3. Required attributes of the category's set filled ([PRODUCT_ATTRIBUTE_SYSTEM.md](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md)).
4. Stitched: ≥ 1 offered size with a variant; chart resolves without orphan overrides ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)). Unstitched: fabric-contents rows matching declared pieces.
5. SKU(s) generated and unique; compare-at (if set) > price.
Soft warnings (publish allowed): no detail shot on embellished work, no fit note on slim/loose cuts, missing back view.

## Edit rules after publish
- Edits are live immediately — there is no draft-of-published versioning in v1 (deliberate simplicity; the admin team is tiny).
- **Price changes** never touch placed orders (snapshot invariant) and reprice open carts on next view ([CART_FLOW.md](CART_FLOW.md)).
- **Variant removal** is blocked if the variant has order history — it archives instead (invisible, stock frozen at 0 requirement).
- **Category move** re-maps attributes with a review prompt; blocked across size modes (stitched ↔ unstitched) once variants exist ([CATEGORY_TAXONOMY.md §Guardrails](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md)).
- Slug changes create a 301 redirect row automatically ([URL_STRATEGY.md](../SEO/URL_STRATEGY.md)).

## Archival & deletion
- Archive, don't delete: order history references products forever; images soft-delete per [IMAGE_GUIDELINES.md §Storage](../FASHION_DOMAIN/IMAGE_GUIDELINES.md).
- Hard delete exists only for DRAFTs with zero orders/ledger rows.
- Archived with stock > 0 shows a persistent admin warning (money sitting invisible); restock of archived items (returns) lands on the archived variant, visibly tagged.

## Derived storefront signals (no admin toggles — computed)
`New` badge: publishedAt ≤ 14 days · `Sale`: compareAt > price · `Sold out`: all variants 0 available · popularity: 30-day order count ([SORTING_LOGIC.md](../SEARCH_DISCOVERY/SORTING_LOGIC.md)). Admins curate by editing the facts, not the badges — honesty by construction ([BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)).

## Duplicate-product action
Copies everything except: stock (0), status (DRAFT), SKUs (regenerated), slug (suffixed). The fastest path for seasonal re-releases and color-family siblings.
