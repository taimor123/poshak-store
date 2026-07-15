# File Upload Security — Poshak

Upload surfaces are classic attack vectors; ours are deliberately few and constrained.

## Upload surfaces inventory

| Surface | Who | What | Status |
|---|---|---|---|
| Product images | Admin only | jpeg/png/webp ≤ 10MB | v1 |
| Return-claim photos | Customer (token/owner) | jpeg/png ≤ 5MB, ≤ 4 files | With returns UI (post-launch) |
| Bank-transfer proof | Customer | image/pdf ≤ 5MB | With bank transfer (post-launch) |

Nothing else accepts files. New surfaces require a row here + review.

## The pattern (all surfaces): signed direct upload
1. Client requests a signature from our server — **authz-gated per surface** (admin for products; order-ownership for claims/proofs).
2. Server signs Cloudinary params constraining: target folder, `resource_type=image` (pdf allowed only for proofs), max bytes, allowed formats, and an `upload_preset` with transformations-on-ingest (EXIF strip, sRGB conversion).
3. Browser uploads directly to Cloudinary — **file bytes never touch our servers**, removing the entire file-parsing attack class (zip bombs, path traversal, malformed parsers) from our surface.
4. Client submits the resulting URL; server validates it matches our cloud + expected folder (`zUrlCloudinary`) before persisting.

## Controls

| Threat | Control |
|---|---|
| Content-type spoofing | Cloudinary validates actual image decoding server-side (their parser, their sandbox); non-decodable uploads fail there |
| Malware-as-image to other users | Assets served from Cloudinary's domain with image content-types — never from our origin, never content-sniffable as HTML |
| Signature reuse/abuse | Signatures single-use-scoped (timestamped, 10-min validity); rate-limited (20 signs/hour/admin, 5/hour per customer surface) |
| Oversized/DoS | Byte cap in signature + free-tier quota alarms ([MONITORING.md](../DEVOPS/MONITORING.md)) |
| PII/EXIF leakage | EXIF (GPS!) stripped on ingest via preset — customer claim photos especially |
| Folder escape | Folder fixed in signature; server re-checks URL prefix on persist |
| Orphan accumulation | Quarterly orphan sweep ([IMAGE_MANAGEMENT.md §Retirement](IMAGE_MANAGEMENT.md)); proofs purged 90 days post-settlement ([DATABASE_SECURITY.md](../DATABASE/DATABASE_SECURITY.md)) |

## Non-negotiables
No unauthenticated upload signing, ever · no serving user uploads from our own domain · no SVG uploads (script-in-image vector) — product art SVGs are repo assets, not uploads · Cloudinary API secret is server-only and rotates on any suspicion ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)).
