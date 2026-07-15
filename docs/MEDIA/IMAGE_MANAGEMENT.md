# Image Management — Poshak

Lifecycle of every image: upload → storage → association → delivery → retirement. Photography standards: [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md); delivery detail: [IMAGE_OPTIMIZATION.md](IMAGE_OPTIMIZATION.md), [CDN_STRATEGY.md](CDN_STRATEGY.md); security: [FILE_UPLOAD_SECURITY.md](FILE_UPLOAD_SECURITY.md).

## Storage: Cloudinary, one account, structured folders
```
poshak/
├── products/{productId}/     original uploads (source of truth)
├── banners/                  home/collection art (16:9 + 4:5 pairs)
├── static/                   how-to-measure SVGs, email header, OG frame
└── dev/                      seed/demo images (excluded from prod)
```
Originals are kept untouched; every rendered size is an on-the-fly Cloudinary transformation (cached at their CDN). We never store derivatives ourselves.

## Upload pipeline (admin-only)
1. `ImageUploader` validates client-side: type (jpeg/png/webp), ≤ 10MB, min 1200×1600, 3:4 aspect (±2% → in-browser crop offer).
2. Server issues a **signed upload** (`/api/uploads/sign` → admin-authz, folder + `image` resource + format/size constraints baked into the signature).
3. Browser uploads direct to Cloudinary (bytes never transit our server).
4. On success, `saveImages` action persists `ProductImage { url, altText, sortOrder, isCover }` — URL must match our cloud base (`zUrlCloudinary` — [VALIDATION_RULES.md](../BACKEND/VALIDATION_RULES.md)).

## Association rules
- Images belong to exactly one product (color-variant siblings each own their set — [COLOR_VARIANTS.md](../FASHION_DOMAIN/COLOR_VARIANTS.md)).
- Cover is explicit (`isCover`), ordering explicit (`sortOrder`) — never upload-order-dependent.
- Alt text auto-generated (`{name} — {color} {fabric} {category}, {shotType}`), admin-editable.
- Publish gate: ≥ 3 images + cover chosen ([PRODUCT_LIFECYCLE.md §Gate](../ECOMMERCE_CORE/PRODUCT_LIFECYCLE.md)).

## Retirement (the invariant that bites stores later)
**An image referenced by any `OrderItem.imageUrl` snapshot is never destroyed** — order history must render forever. Product/image deletion soft-deletes the DB row (hides from catalog); the Cloudinary asset is destroyed only by a quarterly orphan-sweep script that cross-checks: not in ProductImage, not in any OrderItem snapshot, older than 90 days. Banner/static assets are versioned by filename, old versions swept the same way.

## Ops
- Cloudinary free tier: 25 GB storage/25 GB bandwidth — at ~8 images × 3MB × 200 SKUs ≈ 5 GB, comfortable; bandwidth watched in [MONITORING.md](../DEVOPS/MONITORING.md), upgrade trigger at 80%.
- Backup: Cloudinary is the system of record for originals; the weekly backup manifest (asset list + DB rows) enables re-association after any disaster ([BACKUP_STRATEGY.md](../DEVOPS/BACKUP_STRATEGY.md)).
- No hotlinking others' images ever; all catalog imagery is store-owned ([BRAND_GUIDELINES.md §Don'ts](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)).
