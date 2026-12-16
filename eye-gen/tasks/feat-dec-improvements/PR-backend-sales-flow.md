# 2026-12-15 - sales-flow-cleanup (backend)

## Summary

The backend still had the old quotation steps (send, accept, reject), confirmed a new-flow sales order without any lot or delivery date choice, let a pick list and a packing list start as drafts, and made advance receipts wait for a second person to verify them. This PR changes the API to match the cleaned up sales flow: quotations confirm in one step, a sales order is confirmed with chosen lots and a required delivery date, a proforma invoice (PI) can be edited and listed as Pending or Confirmed, advance receipts count at once, and pick lists and packing lists are created already picked and packed.

The backend type check (`npx tsc --noEmit`) passes and migrations 107, 108 and 109 were applied to the local database. Two rolled back runs against the real app checked the new confirm, the quotation and PI flow (32 checks) and the pick list creation. The packing list creation was not run, see the test plan.

**Cancelling an advance receipt that was auto verified is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/107_quotation_confirm.sql` (new) | Old Sent quotations become Approved (ACCEPTED), old Rejected ones become Cancelled. |
| `src/database/migrations/108_sales_order_reservation.sql` (new) | New table `sales.sales_order_reservation` (soft hold of finished goods per order line, with tenant isolation). Confirmed new-flow orders get a backfilled hold of their full quantity so no stock figure moves. |
| `src/database/migrations/109_reservation_lot.sql` (new) | A reservation can name the lot it holds. A line can hold several lots. The one-active-row-per-line index becomes one per line and lot. |
| `src/database/migrations/106_advance_adjustment.sql` (new) | Earlier work on this branch (advance adjusted against an invoice). Not part of the cleanup above. |
| `src/modules/sales/quotation/quotation.service.ts`, `quotation.controller.ts`, `quotation.routes.ts`, `quotation.schema.ts`, `quotation.types.ts`, `quotation.repository.ts`, `notification/quotation-sent.trigger.ts` | Send, accept and reject are gone. `POST /:id/confirm` (the accept right) moves Draft to ACCEPTED. Only a Draft can be edited or cancelled. A Draft, or a confirmed quotation with no sales order, reads Expired once its valid until date has passed. |
| `src/modules/sales/sales-order/sales-order.service.ts`, `sales-order.repository.ts`, `sales-order.schema.ts`, `sales-order.types.ts`, `sales-order.picking.ts` | New flow confirm takes the chosen lots (`reserveChosenLots`): each lot must belong to the item and have the quantity free, a line cannot hold more than it needs, and the reservation is saved per lot. Confirm also takes an optional `expectedDeliveryDate` that replaces the draft's, and a date is required to confirm. Cancel releases the reservations. A sales order from an expired quotation is refused. Order detail returns `reservedQuantity` per line and the live `proformaId`. |
| `src/modules/sales/proforma/proforma.ts` | List status filter is Pending or Confirmed with counts for All, Pending and Confirmed. New `PATCH /:id` edits the advance and payment terms until a receipt exists. New `GET /eligible-orders` lists confirmed new-flow orders with no live PI (with expected delivery and item count). Payment terms can be up to 20000 characters because they are rich text. The PI PDF is passed the advance. |
| `src/modules/sales/sales-receipt/sales-receipt.service.ts`, `sales-receipt.repository.ts`, `sales-receipt.schema.ts`, `sales-receipt.types.ts` | An advance receipt tied to a PI is verified at once and skips the approval step. The cap against the PI advance stays. |
| `src/modules/sales/pick-list/pick-list.service.ts` | Creating a pick list takes everything planned and saves it as PICKED. |
| `src/modules/sales/packing-list/packing-list.service.ts` | Saving a new packing list needs every picked quantity in a box and saves it as PACKED. The pack check is now one helper used by both create and the old Mark as Packed. |
| `src/shared/pdf/priced-document.ts`, `src/shared/pdf/business-document.pdf.ts` | A PI PDF prints "Advance (x%)" and "Outstanding Amount" under the Grand Total. Other documents keep their existing rows. |
| `src/docs/swagger/sales.swagger.ts` | Documents `/confirm` in place of send, accept and reject. |
| `src/modules/sales/sales-invoice/*`, `src/modules/reports/receivables/shared/open-invoices.sql.ts`, `src/shared/approval/approval.repository.ts` | Earlier work on this branch (advance adjusted against invoices, the approval insert type fix). Not part of the cleanup above. |

## Why

The brief was the sales quotation, sales order, PI and receipt cleanup. The simple parts were removing steps. The real work was keeping stock honest while the user picks lots at confirm, and making pick lists and packing lists start in their final state so the list tabs can lose Picking and Packing.

## How

**Reservation**: Confirming a new-flow order saves one reservation row per chosen lot. A hold only lowers what other orders are offered, nothing is moved. The open hold of an order is its reserved quantity minus what shipped and what is allocated, summed per line first, so several lot rows on one line are not counted twice. An advisory lock stops two orders taking the same free quantity at once.

**Quotation expiry**: Expiry is worked out when reading (a SQL expression), not saved, so there is no job to run.

**Advance receipts**: A receipt that resolves to a PI is marked verified inside the same transaction, so the PI turns Confirmed as soon as the advance is covered.

**Kept the same on purpose**: Old flow orders still allocate lots at confirm with the same rules. The permission codes are the existing ones, no new code was added.

## Decisions made

**Confirm reserves only the chosen lots.** Earlier in this branch confirm reserved the free quantity by itself. The lot choice replaced that. An order confirmed with no lots reserves nothing and the shortage is made fresh.

**Auto verified advance receipts cannot be cancelled.** Cancel only works on a receipt that is still waiting for verification. Receipts saved before this change keep Verify and Cancel. A cancel for the new ones needs its own flow.

**Reservation is not enforced at pick list allocation.** The hold lowers availability figures and the confirm check, but a pick list for another order can still take those lots. Old backfilled holds have no lot, so enforcing it was left out.

**Existing draft pick lists and packing lists are left as they are.** Only new ones are created already picked or packed.

## Notes

- Migrations 107, 108 and 109 changed the local database: one Sent quotation became Approved and the two confirmed new-flow orders got backfilled holds.
- The dashboard and the quotation conversion report still count Sent and Rejected quotations, which are now always zero.
- `SALES.QUOTATION.ACCEPT` now guards Confirm, and `SALES.PROFORMA.CREATE` guards PI edit.

## Next steps

- Enforce the reservation when a pick list takes lots, and default the pick list to the reserved lots.
- Build a way to correct a wrong advance receipt.
- Update the dashboard and report queries for the removed quotation statuses.

## Test plan

**Automated tests (no automated test suite exists for these modules, two rolled back runs against the real app instead):**
- [x] `npx tsc --noEmit`: no errors.
- [x] Rolled back run, quotation and PI flow (32 checks passed): old send and accept routes return 404, confirm moves Draft to ACCEPTED, a second confirm is refused, a confirmed quotation cannot be cancelled, expiry for Draft and for ACCEPTED without an order, a sales order from an expired quotation is refused, PI create and edit, edit refused above the order total, partial advance receipt verified at once and PI stays Pending, edit refused after a receipt, over-due receipt refused, full advance moves PI to Confirmed with the picking gate open.
- [x] Rolled back run, confirm with lots (4 checks passed): no delivery date is refused, a quantity above the ordered quantity is refused, confirm with a chosen lot and a new date succeeds, the line shows its reserved quantity and one lot reservation row is saved.
- [x] Rolled back run, pick list creation: the new pick list came back PICKED with the planned quantity picked.
- [x] Rolled back run, PI PDF: returns 200 with a file. The printed rows were not read.
- [ ] Packing list creation as PACKED: not run. It reuses the same check as Mark as Packed, and the type check passes.

**Manual checks (local):**
- [x] Migrations 107, 108 and 109 applied with `npm run migrate`.
- [ ] Reservation per lot seen in the app after a real confirm: not done, the confirm was only run inside a rolled back test so the local data stays as it was.
