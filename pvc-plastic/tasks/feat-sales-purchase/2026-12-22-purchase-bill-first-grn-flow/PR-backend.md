# 2026-12-22 - purchase-bill-first-grn-flow (backend)

**Companion PR**: `pvc-plastic-frontend` - `<pvc-plastic-frontend PR link>` (hides the GRN buttons on the PO, moves GRN creation to the bill, new Qty columns and the delivery date autofill). Merge this PR first. If the frontend goes out first, the new Qty columns show 0 and the bill form can still hit the old received quantity rule when saving.

## Summary

The purchase flow used to be PO, then GRN, then Bill, and the bill could not be saved for more than what was already received. The business wants PO, then Bill, then GRN (check the goods), then Payment. So a bill has to be saved before anything is received, and the GRN list and bill list need a quantity to look at. This PR changes the bill quantity rule, adds a total quantity to the GRN and bill lists, and fills the PO expected delivery date from the supplier's supply days when the PO is created from a quotation.

`npx tsc --noEmit` passes. None of the new SQL was run against a database yet.

**Blocking payment until the goods are accepted in QC is not included on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/modules/purchase/purchase-bill/purchase-bill.service.ts` | The per item quantity cap on a PO linked bill now uses the PO line ordered quantity instead of the received quantity. The error message now says "ordered quantity". The error code is still `EXCEEDS_GRN_RECEIVED_QTY`. The bill list query now also returns `totalQuantity` (sum of the bill line quantities). |
| `src/modules/purchase/goods-receipt/goods-receipt.service.ts` | The GRN list query now also returns `totalQuantity` (sum of `received_quantity` over the GRN lines). |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | When a PO is created from a quotation and no expected delivery date is given, the insert now uses order date plus the `supply_days` of the selected supplier on that quotation. If the supplier has no supply days the date stays empty. |

## Why

The business flow is now Bill, then GRN, then Payment, so goods are checked after the bill exists. The old rule (bill quantity cannot go above GRN received quantity) rejected every bill that was saved before a GRN, so the new flow could not start. The Qty columns were asked for so the user can see the quantity without opening each document. The delivery date was always empty on POs made from a quotation even though the supplier already gave supply days in the comparison.

## How

**Bill quantity cap**: In `prepareAndSaveBill` the query that sums the PO lines now sums `ordered_quantity` instead of `received_quantity`. Previously billed quantity on other non cancelled bills is still added up the same way, so a second bill against the same PO is still limited by what is left to bill.

**Total quantity on lists**: Both list queries got one extra column. The GRN one adds `SUM(received_quantity)` to the existing line aggregate. The bill one uses a small subquery on `purchase_bill_line`. No existing column or filter changed.

**Delivery date default**: The `expected_delivery_date` value in the PO insert is now `COALESCE(input date, order date + selected supplier supply_days)`. A date typed by the user still wins.

## Decisions made

**Cap by ordered quantity, not remove the cap.** Removing the check would let a bill be saved for more than was ordered. Capping at the ordered quantity keeps that protection and still works before any GRN.

**Kept the old error code.** The code `EXCEEDS_GRN_RECEIVED_QTY` is unchanged so nothing that matches on it breaks, even though the message now talks about ordered quantity.

**Routes left alone.** `POST /purchase-orders/:id/send` is still live on the backend, because only the UI button was asked to be hidden.

## Bugs found while testing (already there before, not fixed here)

**1. Existing POs have an empty delivery date.** POs made from a quotation before this change keep a null `expected_delivery_date`. The frontend fills it when the PO is opened for edit, but nothing is saved until the user presses Save PO. There is no backfill.

**2. Direct PO path does not use supply days.** `createDirectPurchaseOrder` (PO made by picking several quotations) was not changed, so it does not get the supply days default.

## Notes

- Several of these files also hold other uncommitted work from earlier tasks (for example the quotation approval flow). The table above lists only what this task changed.
- Restart the backend after pulling, no new migration is needed.

## Next steps

- Block payment until the goods are accepted in QC. The idea is to cap the payable amount of a bill at the accepted quantity value (accepted GRN quantity x bill rate, plus GST, less TDS) and reject payments above it. Two things need an answer first: whether extra charges such as freight count in full or in proportion, and whether bills with no PO stay exempt.
- Apply the supply days default to `createDirectPurchaseOrder`.
- Decide whether to also disable `POST /purchase-orders/:id/send` on the backend.

## Test plan

**Automated tests (no test files added or run):**
- [x] `npx tsc --noEmit` in `pvc-plastic-backend`: passes with no errors.
- [ ] No unit or e2e test covers the bill quantity cap, the list `totalQuantity` fields or the delivery date default. Not added in this PR.

**Manual checks (local):**
- [ ] Save a bill for a PO with nothing received - not run in the app yet. The code path was only read and type checked.
- [ ] Save a bill with a quantity above the ordered quantity and expect `EXCEEDS_GRN_RECEIVED_QTY` - not run.
- [ ] Confirm a supplier on a quotation that has supply days and check the PO expected delivery date - not run. The SQL was not executed against a database.
