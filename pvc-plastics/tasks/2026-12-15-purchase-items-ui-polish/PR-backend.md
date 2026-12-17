# 2026-12-15 - purchase-items-ui-polish (backend)

## Summary

Updated RFQ comparison to retain rejected quotations after a supplier is accepted, and updated the Items module to add `colour`, remove `productRefCode` and `categoryId`, default new items to `APPROVED`, and support `DELETE /items/:id`.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/014_item_colour_and_cleanup.sql` (new) | Added `colour VARCHAR(100)` and dropped `product_ref_code` and `category_id` from `master.item` |
| `src/modules/purchase/rfq/rfq.service.ts` | Included `REJECTED` quotations in `getRfqComparison` so rejected suppliers remain visible after accepting a quote |
| `src/modules/items/item/item.schema.ts` | Added `colour` and removed `productRefCode` and `categoryId` from item schemas |
| `src/modules/items/item/item.service.ts` | Added `colour` support, removed `productRefCode`/`categoryId` references, defaulted new items to `APPROVED`, and added `deleteItem` |
| `src/modules/items/item/item.routes.ts` | Added `DELETE /:id` route for permanent item deletion |

## Why

To keep rejected quotations visible in RFQ comparison after a supplier is selected, and to align the Items API and schema with the simplified Items UI.

## How

**RFQ Comparison**: `getRfqComparison` filters out only `CANCELLED` quotations and computes `isLowestTotal` across `RECEIVED`, `UNDER_REVIEW`, `ACCEPTED`, and `REJECTED` quotations.

**Item Delete**: `deleteItem` deletes from `master.item` by `id` and `tenant_id`, returning a `ConflictError` (`ITEM_IN_USE`) if referenced by foreign keys.

## Test plan

**Automated tests:**
- [x] `npm --prefix pvc-plastic-backend run build` (`tsc`): passed with exit code `0`.

**Manual checks (local):**
- [ ] Verify RFQ comparison after accepting a supplier and Item create/update/delete endpoints against the local database.
