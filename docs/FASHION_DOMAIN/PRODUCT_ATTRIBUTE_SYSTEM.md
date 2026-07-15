# Product Attribute System — Poshak

Structured, admin-manageable attributes that power PDP detail blocks, filters, and search. Categories bind attribute *sets*; products supply *values*. See [CATEGORY_TAXONOMY.md](CATEGORY_TAXONOMY.md) for the binding rules.

## Design principles

1. **Structured over free-text.** Fabric is an enum value, not a sentence — that's what makes the `fabric=lawn` filter possible ([FEATURE_SPECIFICATION.md §1.2](../PRODUCT/FEATURE_SPECIFICATION.md)).
2. **Admin-extensible without code.** New fabric arrives? Bilal adds a value in the taxonomy editor. New *kind* of attribute (new key) is also admin-creatable, but ships with a curated starter set below.
3. **Category-scoped.** A kurti doesn't ask for `blouseIncluded`; a saree doesn't ask for `trouserStyle`. Attribute sets keep forms short (Bilal's 5-minute listing target).

## Attribute definition model

```
AttributeDefinition {
  key            e.g. "fabric"
  label          "Fabric"
  type           SELECT | MULTI_SELECT | TEXT | BOOLEAN | NUMBER
  values[]       for selects (each: value, label, sortOrder, active)
  filterable     shows as storefront facet?
  required       must be set before publish?
}
AttributeSet { name, definitions[] }        // bound to categories
ProductAttributeValue { productId, key, value }
```

Deactivating a value hides it from new products but keeps it on existing ones.

## Core attribute definitions (v1 seed)

| Key | Type | Values | Filterable |
|---|---|---|---|
| `fabric` | MULTI_SELECT | Lawn, Cambric, Cotton, Khaddar, Linen, Chiffon, Crinkle Chiffon, Organza, Silk, Raw Silk, Jacquard, Velvet, Net, Georgette | ✅ |
| `work` | MULTI_SELECT | Printed, Digital Print, Embroidered, Schiffli, Chikankari, Sequins, Mirror Work, Gota, Zari, Block Print, Plain | ✅ |
| `occasion` | SELECT | Casual, Daily Wear, Office, Semi-Formal, Formal, Wedding, Eid | ✅ |
| `pieces` | SELECT | 1-Piece, 2-Piece, 3-Piece | ✅ |
| `color` | SELECT | (color registry below) | ✅ |
| `season` | SELECT | Summer, Winter, All Season | ✅ |
| `care` | TEXT | e.g. "Dry clean only", "Machine wash cold" | — |
| `neckline` | SELECT | Round, V, Boat, Collar, Band | — |
| `sleeveType` | SELECT | Full, Three-Quarter, Half, Sleeveless | — |
| `kameezLength` | SELECT | Short, Medium, Long | — |
| `trouserStyle` | SELECT | Straight, Cigarette, Culottes, Shalwar, Tulip | — |
| `dupattaIncluded` | BOOLEAN | — | — |
| `isFinalSale` | BOOLEAN | — (drives return eligibility, [ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)) | — |

### Unstitched-specific structure
Unstitched products additionally carry a **fabric contents table** (structured rows, not an attribute):
```
FabricContent { piece: SHIRT|DUPATTA|TROUSER, fabric, lengthMeters, detail? }
e.g. { SHIRT, Lawn, 3.0, "Embroidered front panel" }
```
This renders as the PDP contents table ([USER_FLOWS.md F3](../PRODUCT/USER_FLOWS.md)) and is required for publish when `sizeMode = unstitched`.

## Attribute sets → category binding (v1 seed)

| Attribute set | Bound categories | Definitions |
|---|---|---|
| `unstitched-base` | Unstitched/* | fabric, work, occasion, pieces, color, season, care + FabricContent rows |
| `pret-base` | Ready to Wear/* (except Bottoms & Dupattas) | fabric, work, occasion, pieces, color, season, care, neckline, sleeveType, kameezLength, trouserStyle, dupattaIncluded |
| `bottoms-dupatta` | Bottoms & Dupattas/* | fabric, color, season, care, trouserStyle (bottoms only) |
| `formal-base` | Formals/*, Bridal/* | fabric, work, occasion, color, care, dupattaIncluded, (sarees: blouseIncluded, petticoatIncluded) |

## Color registry

Colors are a controlled list with hex swatches for filter chips: Black, White, Off-White, Beige, Brown, Maroon, Red, Rust, Pink, Tea Pink, Peach, Orange, Mustard, Yellow, Mehndi Green, Green, Emerald, Teal, Sky Blue, Blue, Navy, Purple, Lilac, Grey, Silver, Gold, Multi.

- A product's `color` = its dominant color (used for filtering); true shade is conveyed by photos ([IMAGE_GUIDELINES.md](IMAGE_GUIDELINES.md)).
- `Multi` for heavily printed items; avoid overusing it — filters lose value.
- If color variants of the same design are stocked, they are **variants of one product** (color dimension in [SIZE_SYSTEM.md §Variants](SIZE_SYSTEM.md)), not duplicate products.

## Where attributes surface

| Surface | Behavior |
|---|---|
| PDP detail block | Label/value list in set order; booleans render as "Includes dupatta ✓" |
| Category filters | `filterable` definitions only; values with zero in-stock matches hidden |
| Search | Attribute values indexed in full-text ([FEATURE_SPECIFICATION.md §1.3](../PRODUCT/FEATURE_SPECIFICATION.md)) |
| Product cards | pieces badge (unstitched), Sale/New badges — nothing else, keep cards clean |
| SEO | fabric/color/occasion feed JSON-LD additionalProperty |

## Validation at publish
- All `required` attributes set; unstitched: ≥ 1 FabricContent row per declared piece count (3-Piece ⇒ shirt+dupatta+trouser rows).
- `pieces` must be consistent with category (a 3-Piece Suits category product must have pieces = 3-Piece — auto-filled, locked).
