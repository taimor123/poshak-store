# Database Schema — Poshak

PostgreSQL via Prisma. This is the reference; `prisma/schema.prisma` implements it and must not drift. Money = integer **paisa**; timestamps = UTC (`createdAt`/`updatedAt` on every table, omitted below for brevity).

## Entity map

```
User ─┬─ Address*                    Category ──< Product ──< ProductVariant ──< CartItem
      ├─ Cart ──< CartItem*                          │              │
      ├─ Order*                                      ├─< ProductImage│
      └─ WishlistItem*                               ├─< ProductAttributeValue
                                                     ├─< FabricContent
Order ──< OrderItem  (snapshot → variant)            └─< ProductSizeOverride
      ├─< OrderEvent
      ├─< Payment ──< Refund                     SizeChart ──< SizeChartCell
      └─< ReturnRequest ──< ReturnItem           AttributeSet ──< AttributeDefinition ──< AttributeValueOption
ProductVariant ──< Reservation                   ShippingZone · StoreConfig · InventoryLedger
```

## Tables

### Identity
```prisma
User        { id, email @unique, phone?, passwordHash?, name, role Role @default(CUSTOMER),
              emailVerifiedAt?, googleId? }
enum Role   { CUSTOMER ADMIN }
Address     { id, userId FK, name, phone, line1, city, province?, postalCode?, notes?,
              isDefault Boolean }
```

### Taxonomy & sizing
```prisma
Category    { id, parentId? FK(self), name, slug @unique, sortOrder,
              sizeMode SizeMode, sizeChartId? FK, attributeSetId? FK, isActive }
enum SizeMode { STITCHED UNSTITCHED NONE }

SizeDefinition { id, label @unique /* XS S M L XL FREE */, sortOrder }   // Level 1
SizeChart      { id, name, dimensions String[] /* ordered column keys */ }
SizeChartCell  { chartId FK, sizeId FK, dimension, valueInches Decimal(4,1)
                 @@unique([chartId, sizeId, dimension]) }                // Level 2

AttributeSet        { id, name }
AttributeDefinition { id, setId FK, key, label, type AttrType, filterable, required, sortOrder }
AttributeValueOption{ id, definitionId FK, value, label, sortOrder, active }
enum AttrType { SELECT MULTI_SELECT TEXT BOOLEAN NUMBER }
```

### Catalog
```prisma
Product     { id, categoryId FK, name, slug @unique, code /* PSK number */, description,
              pricePaisa Int, compareAtPaisa Int?, status ProductStatus @default(DRAFT),
              fitNote?, isFinalSale @default(false), publishedAt? }
enum ProductStatus { DRAFT PUBLISHED ARCHIVED }

ProductVariant { id, productId FK, sizeId? FK /* null for unstitched/none */,
                 color?, sku @unique, stock Int @default(0), pricePaisa Int? /* override */,
                 @@unique([productId, sizeId, color]) }

ProductImage   { id, productId FK, url, altText, sortOrder, isCover }
ProductAttributeValue { productId FK, definitionId FK, value Json
                        @@id([productId, definitionId]) }
FabricContent  { id, productId FK, piece Piece, fabric, lengthMeters Decimal(3,1), detail? }
enum Piece     { SHIRT DUPATTA TROUSER }

ProductSizeOverride { productId FK, sizeId FK, dimension, valueInches Decimal(4,1)
                      @@id([productId, sizeId, dimension]) }             // Level 3, sparse
// offered sizes are implicit: a size is offered iff a variant exists for it
```

### Cart
```prisma
Cart      { id, userId? @unique FK, anonId? @unique /* cookie */, updatedAt }
CartItem  { id, cartId FK, variantId FK, qty Int, addedAt, @@unique([cartId, variantId]) }
```

### Orders (snapshot pattern — see ORDER_LIFECYCLE.md §Amounts)
```prisma
Order     { id, orderNo @unique /* PSK-YYYYMM-NNNN */, userId? FK,
            guestEmail?, guestPhone?, guestToken?,
            status OrderStatus, subtotalPaisa, shippingPaisa, discountPaisa, totalPaisa,
            shipName, shipPhone, shipLine1, shipCity, shipProvince?, shipNotes?,
            courier?, trackingNo?, cancelReason?, placedAt, deliveredAt? }
enum OrderStatus { PENDING_PAYMENT PENDING CONFIRMED PACKED SHIPPED DELIVERED
                   COMPLETED CANCELLED RETURN_REQUESTED RETURNED REFUNDED }

OrderItem { id, orderId FK, variantId? FK /* nullable: product may be deleted later */,
            productName, sizeLabel?, color?, sku, unitPricePaisa, qty, imageUrl }
OrderEvent{ id, orderId FK, fromStatus?, toStatus, actorType ActorType, actorId?, note? }
enum ActorType { CUSTOMER ADMIN SYSTEM }
```

### Payments
```prisma
Payment  { id, orderId FK, method PayMethod, status PayStatus, amountPaisa,
           provider?, providerRef? @unique, proofUrl?, collectedAt? }
enum PayMethod { COD CARD BANK_TRANSFER }
enum PayStatus { PENDING PAID COLLECTED FAILED EXPIRED PARTIALLY_REFUNDED REFUNDED }
Refund   { id, paymentId FK, amountPaisa, method, reference?, reason, actorId }
```

### Returns
```prisma
ReturnRequest { id, orderId FK, status ReturnStatus, reason, customerNote?, adminNote?,
                photoUrls String[], refundBankDetails? Json }
enum ReturnStatus { REQUESTED APPROVED REJECTED RECEIVED REFUNDED }
ReturnItem    { id, returnRequestId FK, orderItemId FK, qty, qcOutcome? QcOutcome }
enum QcOutcome { SELLABLE DAMAGED }
```

### Inventory & ops
```prisma
Reservation     { id, variantId FK, orderId FK, qty, status ResStatus, expiresAt }
enum ResStatus  { ACTIVE CONVERTED RELEASED }
InventoryLedger { id, variantId FK, delta Int, reason, source LedgerSource,
                  refId?, actorId?, balanceAfter Int }
enum LedgerSource { ORDER CANCEL RETURN ADMIN SYSTEM }

ShippingZone { id, city @unique, zone, feePaisa, estimateText, active }
StoreConfig  { key @id, value Json }
Collection   { id, name, slug @unique, type ColType /* MANUAL AUTO_* */, bannerUrls Json?,
               productIds String[] /* manual */ , active }
BackInStockSub { id, variantId FK, email, notifiedAt? , @@unique([variantId, email]) }
```

## Key constraints & indexes

- **Oversell guard:** `stock Int` with DB `CHECK (stock >= 0)` + conditional-update pattern ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).
- `Order.orderNo` generated via a per-month sequence table inside the placement transaction (no gaps race).
- Indexes: `Product(categoryId, status)`, `Product(publishedAt)`, GIN full-text on `Product(name, description)` + attribute values materialized into a `searchText` tsvector column (trigger-maintained); `Order(status, placedAt)`, `Order(userId)`, `Reservation(status, expiresAt)`, `InventoryLedger(variantId, createdAt)`, `CartItem(variantId)`.
- `OrderItem` keeps denormalized product fields — order history must survive product deletion/renames.
- Soft deletes: only `Product` (via ARCHIVED status) and images ([IMAGE_GUIDELINES.md §Storage](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)); everything else hard-deletes or never deletes (orders, ledger).

## Integrity invariants (tested)
1. `variant.stock == Σ InventoryLedger.delta` per variant (nightly job).
2. Every `Order.status` change has a matching `OrderEvent` row (written in the same transaction).
3. At most one `Payment` in {PAID, COLLECTED} per order (partial unique index `WHERE status IN ('PAID','COLLECTED')`).
4. `ProductVariant.sizeId` null ⇔ product's category `sizeMode != STITCHED`.
5. `ProductSizeOverride` rows must reference a (size, dimension) present in the category's bound chart.
