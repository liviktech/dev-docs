# 2026-12-16 - product-drafts-and-po-supplier (backend)

## Summary

Three things were missing. A half-filled Add Product window could not be kept for later. Fabrication charges were still billed when Fabrication was unticked. A purchase order got its supplier only in Update Order Status, after approval. This PR adds database drafts for new products, a "Fabrication charge" flag on the charge master that the charge calculation respects, and makes the supplier part of creating and editing a purchase order. Older purchase orders with no supplier can still be given one in Update Order Status. All changes were tested in the browser by the author.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/286_charge_is_fabrication.sql` (new) | Adds `master.charge.is_fabrication` and ticks it for the hole and cutout charges. |
| `src/database/migrations/287_order_booking_product_draft.sql` (new) | Adds the table `sales.order_booking_product_draft`. |
| `src/modules/order-booking/product-draft.ts` (new) | List, create, update and delete of product drafts. |
| `src/modules/order-booking/order-booking.routes.ts` | Four routes under `/:id/product-drafts`. |
| `src/modules/order-booking/order-booking.schema.ts` | The charges preview accepts `fabricationActive`. The product bundle save accepts `draftId`. |
| `src/modules/order-booking/order-booking.service.ts` | Saving a product removes the draft it came from. Save and Submit refuse hand-added fabrication charges when Fabrication is unticked. `requireEditableBookingRow` is now exported (no change inside). |
| `src/modules/order-booking/order-booking.repository.ts` | Leaves fabrication charges out of the derived charges when Fabrication is unticked, and lists the blocked hand-added ones. |
| `src/modules/master/charge/charge.schema.ts`, `charge.types.ts`, `charge.service.ts`, `charge.repository.ts` | Read and save `isFabrication`. |
| `src/modules/procurement/procurement.schema.ts` | `supplierCode` is required to create and to edit a purchase order made from an indent. |
| `src/modules/procurement/procurement.service.ts` | Checks the supplier is active. Refuses to change an existing supplier in the order status step (`PURCHASE_REQUEST_SUPPLIER_LOCKED`). |
| `src/modules/procurement/procurement.repository.ts` | Writes `supplier_code` and the supplier snapshot on create and edit. |
| `src/shared/constants/error-messages.ts`, `success-messages.ts` | Messages for drafts, blocked fabrication charges and the locked supplier. |

## Why

Users lost their typing when they left Add Product. Charges for fabrication work should not be billed on glass with no fabrication. The team wants the supplier chosen when the purchase order is made, not later.

## How

**Drafts stay outside the order**: a draft is one row holding the window's own data as JSON. It is not in totals, previews or stock. It becomes a real product only when saved, and the draft is deleted in the same transaction.

**Fabrication flag**: the calculation reads the product's routing to see if Fabrication is on. The preview can pass `fabricationActive`, because the routing in the window is not saved yet.

**Supplier**: no schema change was needed. The existing `supplier_code` and `supplier_snapshot` columns are now filled earlier.

## Decisions made

**Drafts are for new products only.** A draft of an already saved product would leave two versions of it.

**Hole and cutout counts are not blocked by the flag.** Those follow the typed quantities (the screen clears them), so older orders that have them keep their charges.

**Old purchase orders keep a way to get a supplier.** Orders with no supplier can still be given one in the order status step, so none of them get stuck.

## Notes

- Run `npm run migrate` to apply 286 and 287 on any database that does not have them yet. The database in the local `.env` already has both (checked with a read-only query).
- `supplierCode` is now required, so this must be deployed together with the frontend PR.

## Test plan

**Automated tests (none added):**
- [x] Type check `npx tsc --noEmit`: passed.

**Manual checks (local):**
- [x] Product drafts, fabrication charges and the supplier on purchase orders, tested in the browser by the author.
