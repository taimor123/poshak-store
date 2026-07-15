# Fabric System — Poshak

Fabric is the primary purchase driver in Pakistani eastern wear — customers filter by it, judge price by it, and return when it disappoints. This doc is the controlled vocabulary + care/season mapping behind the `fabric` attribute ([PRODUCT_ATTRIBUTE_SYSTEM.md](PRODUCT_ATTRIBUTE_SYSTEM.md)).

## Fabric registry (v1 — admin-extensible)

| Fabric | Season | Band | Care default | Notes for listings |
|---|---|---|---|---|
| Lawn | Summer | Everyday | Machine cold, shade dry | The Feb–Jun engine; always state if Swiss lawn |
| Cambric | All | Everyday | Machine cold | Heavier than lawn — say so, buyers confuse them |
| Cotton | All | Everyday | Machine cold | Generic only when nothing more specific applies |
| Khaddar | Winter | Everyday | Machine cold, inside-out | Oct–Jan staple |
| Linen | Winter | Everyday+ | Gentle machine | Winter pret |
| Chiffon | All | Formal | **Dry clean** | Always lined? state it; sheer disclosure required |
| Crinkle chiffon | All | Formal | Dry clean | Distinct from chiffon — never merge them (Farah's exact complaint) |
| Georgette | All | Formal | Dry clean | |
| Organza | All | Formal | Dry clean, cool iron via cloth | Stiff/sheer — styling note required |
| Silk | All | Luxury | Dry clean | Specify type (raw/pure/art silk) — price credibility |
| Raw silk | Winter-lean | Luxury | Dry clean | |
| Jacquard | All | Formal | Dry clean | Self-woven pattern ≠ embroidery — describe honestly |
| Velvet | Winter | Luxury | Dry clean | Wedding season (Nov–Feb) |
| Net | All | Formal | Dry clean | Overlay fabric; state the base/lining fabric too |

## Rules
1. **One primary fabric per piece.** Multi-fabric suits (chiffon dupatta + cambric trouser) record fabric per piece in FabricContent rows (unstitched) or list primary = shirt fabric with the rest in attributes/description (stitched).
2. **Blends disclosed:** "cotton-net" etc. as registry values, never silently listed as the premium component. Mislabeling fabric is the fastest trust-killer and a dispute magnet ([DISPUTE_MANAGEMENT.md](../BUSINESS/DISPUTE_MANAGEMENT.md)).
3. **Care auto-fills** from this table into the `care` attribute on fabric selection; admin can tighten, never loosen (can't mark chiffon machine-washable).
4. **Season powers merchandising**, not visibility: winter fabrics stay buyable in June, they just don't get homepage placement ([OCCASION_SYSTEM.md](OCCASION_SYSTEM.md) handles the calendar).
5. Sheer fabrics (chiffon/net/organza): PDP must state lining status — "fully lined" / "dupatta sheer" — a required soft-check at publish for these values.
6. New fabric values: add via taxonomy editor with all four columns filled; this doc updated in the same change.

## Customer-facing fabric education (P1 content)
Short "fabric guide" snippets (2 lines each) linked from PDP attribute rows and a `/guides/fabrics` page — SEO asset ([CONTENT_STRATEGY.md](../SEO/CONTENT_STRATEGY.md)) and support deflection ("is lawn see-through?").
