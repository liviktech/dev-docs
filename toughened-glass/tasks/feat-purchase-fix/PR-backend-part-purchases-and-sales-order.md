# 2026-12-17 - part-purchases-and-sales-order (backend)

## Summary

This PR covers the backend work for five things. A charge now belongs to a work centre (or General) instead of being just "Fabrication or not", and every work centre added from the master can hold its own Process Required and Remark. One Purchase Order can now be made from several approved indents. One Purchase Order can now be billed by several purchases (one per supplier bill), with a Close Balance action for sheets that will not arrive. "Order Booking" is now worded "Sales Order" in messages, rights, exports and API docs. A product can also be saved without the old check that it must match an active item.

The cases that had to keep working are old single-indent orders, purchases made before part purchases, and existing role access. Migrations 291 and 292 move old data across, and the rename changes wording only. These flows were tested in the browser.

**Extra sheets beyond the ordered quantity are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

**Run the migrations together with this code** - 289 to 293. 291, 292 and 293 are applied on the shared Neon DB. I did not confirm 289 and 290 on Neon, so check what is pending before running `npm run migrate`.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/289_charge_work_center.sql` (new) | Adds `master.charge.work_center_code` (empty means General) with a foreign key to work centres. Charges ticked "Fabrication charge" move to the Fabrication work centre. `is_fabrication` is kept but no longer read. |
| `src/database/migrations/290_order_booking_item_process_detail.sql` (new) | New table for Process Required and remark of work centres that have no detail table of their own. |
| `src/database/migrations/291_purchase_order_multiple_indents.sql` (new) | New link table between Purchase Orders and indents, one order per indent. Copies the old `indent_id` links into it. |
| `src/database/migrations/292_purchase_order_part_purchases.sql` (new) | Drops the one-purchase-per-order index. Adds the order line id on purchase lines and the balance-closed fields on orders. Links old purchases to their order lines and marks old, partly billed orders as closed. |
| `src/database/migrations/293_rename_order_booking_to_sales_order.sql` (new) | Rewords saved rights names and descriptions to "Sales Order". Codes and role grants are unchanged. |
| `src/modules/master/charge/charge.repository.ts` | Saves and returns the charge's work centre and its name. The charge list search also matches the category. |
| `src/modules/master/charge/charge.schema.ts`, `charge.service.ts`, `charge.types.ts` | `workCenterCode` replaces `isFabrication`. A clear error is given when the work centre does not exist. |
| `src/modules/master/product/product.repository.ts`, `product.service.ts` | Removed the "item must be active" and "rates must match items" checks on create and update. |
| `src/modules/order-booking/order-booking.repository.ts` | Charges of an unticked work centre are not billed (entered hole, cutout, logo and grinding quantities are always billed). Saves, lists, clones and deletes the new process detail rows. |
| `src/modules/order-booking/order-booking.schema.ts`, `order-booking.service.ts`, `order-booking.types.ts` | Charges preview takes the ticked work centres. Item save and edit bundle carry the other work centres' details. Manual charges of an unticked work centre are refused. A few messages reworded for the rename. |
| `src/modules/production-scan/production-scan.repository.ts`, `production-scan.service.ts`, `production-scan.types.ts` | Shop-floor scan shows the remark for the new work centres (new `PROCESS` kind). `STR` and `DIS` still show as Store. |
| `src/modules/archive/archive.snapshot.ts` | The new process detail table can be restored. |
| `src/modules/archive/archive.specs.ts` | Includes the process detail rows. Saves "Sales Order Date" instead of "Booking Date". |
| `src/modules/archive/archive.service.ts` | Restoring a purchase links its lines and checks the order is not exceeded. Older saved labels such as "Booking Date" are shown with the new wording. Archive search label is "Sales Order". |
| `src/modules/change-request/change-request.repository.ts` | An indent counts as ordered through the new link table. |
| `src/modules/procurement/procurement.repository.ts` | Reads and writes several indents per order. Works out billed and pending sheets per line, the list of purchases, and the new "Partially Billed" stage. Older unlinked purchase lines are still counted by matching glass and size. |
| `src/modules/procurement/procurement.service.ts` | Create takes a list of indents. Edit can add or remove whole indents. New close-balance action. A closed order cannot be billed again. |
| `src/modules/procurement/procurement.schema.ts`, `procurement.types.ts` | `indentIds` for create and edit, a close-balance reason, and the new fields on the order. |
| `src/modules/procurement/procurement.controller.ts`, `procurement.routes.ts` | New `POST /procurement/purchase-requests/:id/close-balance`, behind the PO Order Status right. |
| `src/modules/procurement/purchase-order-billing.ts` (new) | The main check: a purchase may bill fewer sheets or leave a product out, but cannot add a product, change glass or size, or go over the ordered quantity. |
| `src/modules/procurement/purchase-request-modification.ts` | Removed the old edit comparison, replaced by the check above. |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | Saves the order line each purchase line bills. |
| `src/modules/inventory-purchase/inventory-purchase.service.ts` | Create and edit use the new check instead of "must match the order exactly". The order is locked while editing. |
| `src/modules/inventory-purchase/purchase-edit-request.service.ts` | An approved quantity correction cannot go over the order. |
| `src/shared/constants/error-messages.ts` | New messages for work-centre charges, multi-indent and part purchases. "Sales Order" wording, including right names shown in permission errors. |
| `src/shared/constants/success-messages.ts` | Message for closing the balance. "Sales Order" wording. |
| `src/shared/rbac/permissions.ts` | Right names and descriptions say "Sales Order". Codes are unchanged. |
| `src/scripts/reset-transaction-data.ts` | Also clears the indent link table, process detail table and product drafts. |
| `src/config/swagger.ts`, `src/docs/swagger/ai-extraction.swagger.ts`, `src/docs/swagger/order-booking.swagger.ts` | API doc wording only. |
| `src/modules/dashboard/order-booking/dashboard-order-booking.repository.ts`, `src/modules/master/sequence/sequence.service.ts`, `src/modules/proforma-invoice/proforma-invoice.repository.ts`, `src/modules/proforma-invoice/proforma-invoice.schema.ts`, `src/modules/report/department-daily/department-daily-report.service.ts`, `src/modules/work-order/work-order-sync.service.ts`, `src/modules/work-order/work-order.repository.ts`, `src/modules/change-request/change-request.service.ts` | Visible wording changed to "Sales Order". No logic change from the rename. |

## Why

Charges could only be tied to Fabrication, so other work centres could not control their own charges, and new work centres had no detail form to save into. Suppliers can deliver and bill part of an order, and one order often covers more than one indent, neither of which the one-to-one links allowed. "Sales Order" is the name the team wants on screen. The main work was part purchases: keeping pending quantities correct across create, edit, edit requests, archive restore and old data.

## How

**Charge category**: a charge has one work centre or none. On an order product, a charge with a work centre applies only while that work centre is ticked in the routing.

**Several indents**: the link moved from a column on the order to its own table with a unique index, so an indent can be on only one order. Indents are locked in a fixed order to avoid deadlocks. An indent is added or removed only as a whole, and an order holds at most 100 products.

**Part purchases**: nothing about pending quantity is stored. It is ordered minus billed, worked out from the purchase lines. Each purchase line remembers the order line it bills.

**Order stage**: "Partially Billed" shows while sheets are pending. After that the order takes the stage of the purchase that is furthest behind.

**Rename**: only visible wording changed. Table names, API paths, permission codes, module codes and order numbers are unchanged.

## Decisions made

**No extra sheets beyond the order.** A purchase cannot take more than is pending. Allowing it with a reason was not built.

**Close Balance uses the Order Status right.** No new right was added for it.

**Old orders are treated as complete.** Orders that already had a purchase before 292 are marked closed, so they do not suddenly wait for more bills.

**Code names keep "order booking".** Renaming files, tables or codes was not done, only what users see.

**Item checks on products were removed.** A product no longer needs an active matching item for its rates. This lets a product be saved, but a rate row with no matching item is no longer reported.

## Notes

- Deploy code and migrations together. Old code on a migrated DB would write only the old `indent_id`, so its new orders would look like Direct orders.
- The `PI Team Access` role description still says "Order Booking" in the database. No screen shows it.
- Exported report headings now say "Sales Order", and searching "booking" no longer matches those labels.
- Migrations 289 to 292 were tried on a local scratch Postgres. Migration 293 renamed 26 rights there and left none with the old wording.

## Next steps

- Decide whether extra sheets beyond the ordered quantity should be allowed with a reason.
- File a ticket for the fresh database seed failure.

## Test plan

**Automated tests (125 passing):**
- [x] `npm test`: all 125 tests passed
- [x] `npx tsc --noEmit`: no errors

**Manual checks (local):**
- [x] Charge category, generic work centre detail and product save, tested in the browser
- [x] One Purchase Order from several indents, tested in the browser
- [x] Part purchases, pending quantity and Close Balance, tested in the browser
- [x] "Sales Order" wording on screens and rights, tested in the browser
- [x] Migration 292 and the billing check, tried at service level on a scratch local Postgres
