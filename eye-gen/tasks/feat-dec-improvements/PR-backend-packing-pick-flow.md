# 2026-12-16 - packing-pick-flow (backend)

## Summary

The packing list was created already packed, had no draft step, and could not be deleted. Couriers and cartons had no codes, weights or limits, and a packing list kept no tracking number, handling marks or instructions. Stock was reserved lot by lot when a sales order was confirmed, so an order could hold a lot that later expired or went on hold. A sales quotation also refused a rate with 3 decimals (0.578), which USD and EUR orders need. This PR fixes all of this on the backend.

A packing list now saves as DRAFT, then goes to PACKED and VERIFIED, and a draft can be edited or deleted. A sales order now reserves only a quantity. The lots are chosen on the pick list, first expiry first, and only lots that are in date, not on QC hold and not rejected are offered. The picker can type a minimum shelf life in months and a lot below it needs a reason. The quotation rate takes 3 decimals. `app.set("trust proxy", 1)` is also added.

Both migrations (110 and 111) were run inside a transaction that was rolled back, on the dev database, and then run twice in a row to check they can be repeated. They are **not applied** to any database. `npm run build` passes. Nothing was clicked through against a running API after the packing and reservation changes, and there are no automated tests for these files.

**The PDF print of the packing list is not changed on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/110_packing_carton_courier_details.sql` (new) | Adds `courier_code`, `carton_code` (unique per tenant, ignoring case), carton `empty_weight_kg` and `max_weight_kg`. Adds tracking number, handling marks, packing instructions, verification remarks and courier snapshot columns to `packing_list`, and carton name and weights to `packing_list_box`. Fills the new columns for existing couriers, cartons and packing lists. |
| `src/database/migrations/111_quantity_reservation_shelf_life.sql` (new) | Adds `min_remaining_shelf_life_months` to `pick_list` and `shelf_life_override_reason` to `pick_list_line`. Collapses the lot level reservation rows into one quantity row per order line and swaps the unique index to match. |
| `src/modules/sales/packing-list/packing-list.schema.ts`, `.types.ts` | New fields: tracking number, handling marks, packing instructions, packaging weight per box, and a verify body with optional remarks. The response returns volumetric and chargeable weight and per box weights. |
| `src/modules/sales/packing-list/packing-list.repository.ts` | Reads the courier snapshot and per box weights. New `setCourierSnapshot`, `listCartonLimits` and `deleteDraftPackingList`. Boxes keep the carton name and empty weight they had when saved. |
| `src/modules/sales/packing-list/packing-list.service.ts` | Create saves a DRAFT. Packing a draft checks each carton's max weight, checks the lots are still eligible, and freezes the courier details. Verify saves optional remarks. Re-open unfreezes them. New delete, for drafts only. The tracking link takes `{tracking_number}` and the old `{awb}`. |
| `src/modules/sales/packing-list/packing-list.routes.ts` | `verify` takes an optional `{ remarks }` body. New `DELETE /:id` (right: `SALES.PACKING.CREATE`). |
| `src/modules/sales/packing-master/packing-master.ts` | Couriers and cartons take a `code`, and cartons take empty and max weight. A repeated code gives a clear message. |
| `src/modules/sales/dispatch/dispatch.ts` | The dispatch tracking link also replaces `{tracking_number}`, as well as `{awb}`. |
| `src/shared/constants/handling-marks.ts` (new) | The three handling marks: Fragile, Keep Dry, This Side Up. |
| `src/modules/sales/sales-order/sales-order.picking.ts` | The main change. New eligible stock list, availability (eligible stock minus other orders' open reservations), reservation preview and `reserveOrderQuantities`, which takes a lock so two orders cannot take the same stock. New `assertLotsStillEligible`. The pick list allocation takes the minimum shelf life, needs a reason for a lot below it, and stops a pick above what is free. |
| `src/modules/sales/sales-order/sales-order.service.ts`, `.repository.ts`, `.types.ts` | Confirming an order reserves a quantity, not lots. The stock availability answer uses the new availability. New reservation preview. Old lot level helpers are removed. |
| `src/modules/sales/sales-order/sales-order.controller.ts`, `.routes.ts` | New `GET /:id/reservation-preview` (right: `SALES.SO.CONFIRM`). |
| `src/modules/sales/pick-list/pick-list.schema.ts`, `.types.ts`, `.repository.ts`, `.service.ts` | The pick list saves and returns the minimum shelf life and each line's override reason, and passes them to the allocation. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Posting an invoice checks again that the lots are still eligible. |
| `src/modules/sales/quotation/quotation.schema.ts` | The unit price now allows 3 decimals (`multipleOf(0.001)`), message "Rate can have at most 3 decimal places". |
| `src/app.ts` | Adds `app.set("trust proxy", 1)`. |

## Why

Packing needed a draft step so a mistake can be fixed or removed before it counts. Couriers and cartons needed codes and weights so the volumetric and chargeable weight, and the carton limits, are worked out the same way every time. A lot reserved at confirm time can go bad before it is picked, so the order now holds only a quantity and the actual lot is decided at pick time, when its state is known. The 3 decimal rate was a limit in the check only. The columns were already plain numbers (migration 077), so no column change was needed.

The `trust proxy` line is for the rate limiter. Render puts a `Forwarded` header on every request, and without this setting express-rate-limit raised `ERR_ERL_FORWARDED_HEADER`.

## How

**Packing status**: DRAFT, PACKED, VERIFIED, CANCELLED. Create saves a DRAFT with no stock effect. Packing is a separate step that runs the weight and eligibility checks. The Director may verify their own packing and a re-open stays, as before.

**Courier snapshot**: When a list is packed, the courier name, tracking link and volumetric divisor are copied onto it, so later changes to the courier do not change an old packing list. The default divisor is 5000.

**Weights**: Volumetric weight is length x width x height divided by the divisor. For each carton the chargeable weight is the larger of the actual and the volumetric weight, and the list total is their sum. These are worked out when read, not stored.

**Quantity reservation**: Confirming a sales order writes one reservation row per order line. Available stock for an item is the eligible stock (active FG location, not expired, no QC hold, released production lot) minus the other orders' open reservations.

**Pick list**: Lots come first expiry first. A pick may go above the order's own reservation, up to the ordered quantity, when stock is free after other orders' reservations. A lot with less shelf life than the typed minimum is allowed only with a reason. The warning is shown to the picker, it does not block.

## Decisions made

**Drafts are hard deleted.** A draft has no stock effect and nothing refers to it, so the row and its cartons are removed. If a row is somehow still referenced the delete returns a conflict. The pick list can then be packed again.

**The shelf life minimum is typed on the pick list, not stored on the customer.** No customer setting was wanted. Months are counted as whole calendar months from today in IST.

**Existing lot level reservations are converted to a quantity.** One row per order line, with the total of its old rows.

**No check was added at dispatch.** The eligibility check is at pack and at invoice posting. Dispatch relies on the invoice check.

**The tracking link keeps `{awb}` working.** Old links saved on couriers still work. New ones use `{tracking_number}`.

## Notes

- Run migrations 110 and 111 together with the backend deploy. Migration 110 makes `courier_code` and `carton_code` required, so the old backend cannot add a courier or carton once it has run.
- Dry run on the dev database (rolled back): reservations went from 7 active rows (2 of them lot level) to 7 active rows with none lot level, no duplicates, and the same reserved total (74). For the same item, eligible stock was 127, reserved by other orders 50, available 77.
- The dry run also covered the packing list read, the box read, `listCartonLimits` and `setCourierSnapshot`.
- A USD quotation was saved from the form on the dev database after the rate change and no longer gave the 400.
- Unit price on purchase orders, supplier quotations and challans still allows only 2 decimals. Only sales quotations were asked for.

## Next steps

- Apply migrations 110 and 111 to the shared dev database, then to the others with the deploy.
- Add the new packing fields (tracking number, handling marks, instructions, carton weights) to the packing list PDF.
- Think about a check at dispatch time as well.
- Widen the unit price on the purchase side if it is needed.

## Test plan

**Automated tests (no automated tests exist for these files):**
- [x] `npm run build`: passes.

**Manual checks (local):**
- [x] Migrations 110 and 111 applied in a transaction that was rolled back on the dev database, then applied twice in a row: no errors, reservation counts as in Notes.
- [x] Reservation SQL on the dev database: availability and the preview for the latest order (needs 12, available 77, reserves 12). The open pick lines query returned none for a flow 2 order that had not been picked.
- [x] Shelf life rule: 8 months left against 12 needed is below, 18 months is fine, no expiry date is fine.
- [x] Packing list read, box read, carton limits and courier snapshot SQL ran in a rolled back transaction.
- [ ] Create, pack, verify, re-open, cancel and delete of a packing list through the API: not run, because the migrations are not applied.
- [ ] Confirm an order, then create a pick list, a shelf life override and a pick above the order's reservation through the API: not run, same reason.
- [ ] `trust proxy` against the Render proxy: not checked, it needs the deployed backend.
