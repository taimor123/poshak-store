# Entity Relationship Diagram — Poshak

Visual companion to [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) (which owns field-level truth). Mermaid renders on GitHub/most viewers.

```mermaid
erDiagram
    User ||--o{ Address : "has (≤5)"
    User ||--o| Cart : "one active"
    User ||--o{ Order : places
    User ||--o{ WishlistItem : saves

    Category ||--o{ Category : "parent of (≤3 levels)"
    Category ||--o{ Product : contains
    Category }o--|| SizeChart : "binds (stitched)"
    Category }o--|| AttributeSet : binds

    SizeChart ||--o{ SizeChartCell : "cells (size × dimension)"
    SizeDefinition ||--o{ SizeChartCell : labels
    AttributeSet ||--o{ AttributeDefinition : defines
    AttributeDefinition ||--o{ AttributeValueOption : options

    Product ||--o{ ProductVariant : "variants (size × color | single)"
    Product ||--o{ ProductImage : "images (3–8)"
    Product ||--o{ ProductAttributeValue : values
    Product ||--o{ FabricContent : "pieces (unstitched)"
    Product ||--o{ ProductSizeOverride : "sparse chart overrides"
    SizeDefinition ||--o{ ProductVariant : sizes

    Cart ||--o{ CartItem : lines
    ProductVariant ||--o{ CartItem : referenced-by

    Order ||--o{ OrderItem : "snapshot lines"
    Order ||--o{ OrderEvent : "append-only history"
    Order ||--o{ Payment : "attempts (≤1 PAID)"
    Order ||--o| ReturnRequest : "≤1 open"
    Payment ||--o{ Refund : refunds
    ReturnRequest ||--o{ ReturnItem : items
    OrderItem ||--o{ ReturnItem : "returned as"
    ProductVariant ||--o{ OrderItem : "referenced (nullable post-archive)"

    ProductVariant ||--o{ Reservation : "holds (online pay, dormant v1)"
    Order ||--o{ Reservation : reserves
    ProductVariant ||--o{ InventoryLedger : "append-only movements"
    ProductVariant ||--o{ BackInStockSub : subscriptions

    ShippingZone
    StoreConfig
    Collection
```

## Reading notes (the relationships that carry the invariants)

| Relationship | Invariant it carries |
|---|---|
| `OrderItem.variantId` nullable | Orders outlive catalog deletions — snapshot fields render history forever |
| `Order ||--o{ OrderEvent` | Every status change has exactly one event row, same transaction ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)) |
| `ProductVariant ||--o{ InventoryLedger` | `stock == Σ delta` per variant (nightly-verified) |
| `Payment` partial unique index | At most one PAID/COLLECTED per order |
| `ProductSizeOverride → (SizeChart via Category)` | Override cells must exist in the bound chart — enforced at service layer (cross-table), cleanup-prompted on chart edits ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)) |
| `Category.sizeMode ↔ ProductVariant.sizeId` | `sizeId` null ⇔ non-stitched category — service-enforced, tested |
| Standalone tables (`ShippingZone`, `StoreConfig`, `Collection`) | Config data referenced by value/key, not FK — deliberately decoupled from transactional rows |

## Cardinality quick-reference
Category ≤ 3 deep · addresses ≤ 5/user · images 3–8/product · one active cart/user · one open ReturnRequest/order · variants: N sizes × M colors (stitched) or exactly 1 (unstitched/none).

Update protocol: schema change PRs update DATABASE_SCHEMA.md + this diagram together — a stale ERD is worse than none.
