# 2026-12-18 - direct-invoice (backend)

## Summary

Every invoice needed a sales order, and new-flow orders could only be billed after picking and a verified packing list. This PR adds a Direct invoice for urgent cases: the lots are chosen on the invoice and stock leaves when it is approved. The normal pick, pack, invoice flow still works, checked through the API on a copy of the local database.

**Bill in Advance is not included on purpose** - see "Next steps" below. It was built, then removed from this change to be done later. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/121_invoice_exception_modes.sql` (new) | Invoice columns for fulfilment mode, reason, quotation and advance waiver. Lots can now exist without a sales order line. New tables for the chosen lots and the packing record. |
| `src/database/seeds/admin/002_permissions.sql` | Two new rights: `SALES.INVOICE.DIRECT` and `SALES.INVOICE.EXCEPTION_APPROVE`. |
| `src/modules/sales/invoice-exception/` (new) | Direct rules (source limits, lots, stock out and back), lot options endpoint, packing record and box labels. |
| `src/modules/sales/sales-invoice/sales-invoice.schema.ts` | Takes mode, reason, quotation and chosen lots. `salesOrderId` is optional only for Direct. Approve takes comments and a waiver reason. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Saving, approving, cancelling and printing a Direct invoice. |
| `src/modules/sales/sales-invoice/sales-invoice.repository.ts` | New columns, draft lots, mode filter on the list. |
| `src/modules/sales/sales-invoice/sales-invoice.routes.ts` | Right per mode on create and edit. Approve accepts either approve right, and the service checks the right one. |
| `src/modules/sales/sales-invoice/sales-invoice.types.ts` | New fields on the invoice and its detail. |
| `src/modules/sales/sales-invoice/sales-invoice.controller.ts` | Passes the approve body to the service. |
| `src/modules/sales/sales-order/sales-order.picking.ts` | Quantity held by a Direct draft is not offered to a new pick list. |
| `src/modules/sales/sales-order/sales-order.service.ts` | A sales order with a live Direct invoice cannot be cancelled. A quotation with one cannot become an order. |
| `src/modules/sales/sales.routes.ts` | Mounts `/sales/invoice-exceptions`. |
| `src/shared/approval/approval.engine.ts` | Small helper to record approval events outside the rule engine. |

## Why

Goods are sometimes needed at once while the normal warehouse steps would delay the bill. The exception needs its own reason, approval and right, so it stays controlled. Most of the work was making sure the same quantity cannot be billed or picked twice.

## How

**Sources**: a Direct invoice can come from a sales order, a confirmed quotation, or nothing. From a source, quantity cannot go beyond what is left on it.

**Lots**: the chosen lots must add up to quantity plus free quantity for each item, and must be released, unexpired and in finished goods. They are checked on save and again on approval, with the stock rows locked.

**Stock**: approval takes the stock out in the same transaction that issues the invoice, so a retry cannot deduct twice. Cancelling puts it back, as long as the goods have not been dispatched.

**Open picks**: a Direct invoice is refused while its sales order has a pick list in progress.

**Advance on the order**: if the order still waits for its advance, approval needs it or a waiver reason.

**Packing record**: optional, kept after approval, and never moves stock. A difference from the issued quantity is shown, not applied.

## Decisions made

**One approver is enough.** Anyone with the exception approval right can approve, including their own invoice. The multi-level approval settings are not used for Direct.

**Reserved stock can be taken.** A Direct invoice may use stock reserved for other sales orders. The invoice detail names those orders so the approver can decide.

**Export with tax payment is allowed.** Export under Bond/LUT is refused. This replaced an earlier "domestic only" choice.

**Migration 121 was rewritten, not followed by a new one.** It was never committed, so it now holds only the Direct objects.

## Notes

- Deploy: run `npm run migrate`, then `npm run root:seed`, then give the two new rights to the roles that need them (Directors already have them).
- A database that ran the earlier version of migration 121 keeps some unused Bill in Advance columns and tables. They do no harm, but any invoice saved with mode `ADVANCE` should be cancelled.
- `npm run check:permissions` lists the two packing GET routes as unguarded. They are guarded through the `view` constant, which the script does not read.
- `.env` pointed at the production database during part of this work. Nothing was run against it.
- Merge this before the frontend PR.

## Next steps

- Build Bill in Advance. It needs a new migration that uses `IF NOT EXISTS`.
- Add the fulfilment mode to the sales reports.

## Test plan

**Automated tests (37 passing, throwaway API script against a scratch copy of the local database, not committed):**
- [x] Direct from a sales order: reason and lot quantity required, draft moves no stock, approval deducts once, a second approve is refused, cancel restores stock and reopens the order
- [x] Direct with no source and from a quotation: approved, quotation quantity cannot be billed twice, billed quotation cannot become an order
- [x] Advance gate: approval waits for the advance, a waiver reason lets it through
- [x] Packing record: saved with no stock move, short packing shows a difference
- [x] Normal flow: pick, pack, invoice, approve, cancel
- [x] Removed mode `ADVANCE` and the old pending dispatch endpoint are refused
- [x] `tsc --noEmit`: passes

**Manual checks (local):**
- [x] Export with tax payment approved with tax, and LUT export refused (API script, run before Bill in Advance was removed)
- [ ] Non-Director roles and the new rights - not tested, every run used the Director
- [ ] Two users approving or picking at the same moment - not tested, rows are locked in the code
