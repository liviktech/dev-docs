# 2026-12-22 - purchase-bill-first-grn-flow (frontend)

**Companion PR**: `pvc-plastic-backend` - `<pvc-plastic-backend PR link>` (bill quantity cap now uses ordered quantity, `totalQuantity` on the GRN and bill lists, delivery date default). Merge the backend first. The bill form needs the new quantity rule or it will still reject bills saved before a GRN.

## Summary

The purchase screens followed PO, then GRN, then Bill. The business flow is now PO, then Bill, then GRN (check the goods), then Payment, so the buttons, tabs and form defaults had to move with it. This PR hides the GRN actions on the PO, keeps "Create GRN" on the bill from the moment the bill exists, loads bill items at the ordered quantity, and adds Qty columns to the GRN and bill lists. It also fills delivery dates from supply days, asks for confirmation before rejecting stock, and tidies a few screens.

`npx tsc -p tsconfig.app.json --noEmit` passes. None of the screens were opened in a browser yet.

**Blocking payment until the goods are accepted in QC is not included on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/features/purchase/components/PurchaseOrderModal.tsx` | Send button, the "Send purchase order" modal and the `sendToVendor` function are commented out. The "Create GRN" button and `canReceive` are commented out. Imports only they used are commented too. |
| `src/features/purchase/pages/PurchaseOrdersPage.tsx` | The "Receive GRN" primary action is removed. "Create Bill" is now the primary action on approved, sent, part received and received POs that still have an unbilled amount. The "Part Received" and "Closed" filter tabs are removed. |
| `src/features/purchase/pages/PurchaseBillFormPage.tsx` | PO list is now fetched 100 at a time (the old `pageSize: 500` was rejected by the API with "Too big: expected number to be <=100"). Picking POs now imports the lines at the ordered quantity and fetches the POs in parallel. |
| `src/features/purchase/pages/PurchaseBillsPage.tsx` | New Qty column. "Partially Paid" and "Overdue" tabs removed. The "Create GRN" row action shows for any non cancelled bill, paid or not. |
| `src/features/purchase/pages/GoodsReceiptsPage.tsx` | New Qty column before Total. |
| `src/features/purchase/pages/GoodsReceiptNewPage.tsx` | The plain "+" text on the split lot button is now a bordered button with the plus icon. |
| `src/features/purchase/components/MoveStockPanel.tsx` | "Reject" now opens a confirm dialog before the quantity is moved to rejected stock. |
| `src/features/purchase/pages/PurchaseQuotationPage.tsx` | The "Charges (freight inward)" input is removed from the Summary card. The unused `NumberInput` import is removed. |
| `src/features/purchase/pages/PurchaseOrderPage.tsx` | Delivery date is filled from the selected supplier supply days (new PO from a quotation, ticking a quotation, and opening a saved PO that has no date). Shared helper `quotationSupplyDays` added. |
| `src/features/purchase/pages/PurchaseQuotationComparePage.tsx` | With one supplier, a "Confirm" button under the Supplier Summary saves the rates and switches to the "Select & convert PO" tab. `saveActiveSupplierRates` now returns true or false. |
| `src/components/finance/SettlementForm.tsx` | More top padding on the supplier card in Record Payment (`pt-5!`), and the Total Outstanding amount is lined up with the dropdown. This form is shared with the customer receipt screen. |
| `src/features/purchase/types.ts` | Added optional `totalQuantity` on `GoodsReceiptSummary` and `PurchaseBillSummary`. |
| `src/features/purchase/api.ts` | no real change |

## Why

The business flow changed to Bill, then GRN, then Payment, so goods are checked after the bill exists and the user pays after the check. The old screens pushed the user to receive goods from the PO first. The rest are small asks from review: see quantities in the lists, confirm before rejecting stock, charges only come from the supplier in the comparison, and delivery date should follow the supply days the supplier gave.

## How

**Bill first**: The PO no longer offers a GRN. "Create Bill" is the main action. On the bill list the "Create GRN" action opens the GRN form for the bill's PO, and it is disabled when nothing is left to receive.

**Bill items load**: Ticking a PO used to import only lines with a received quantity, so nothing loaded in the new flow. It now imports every line at its ordered quantity. The backend still rejects a save if the total billed goes over the ordered quantity.

**Delivery date**: One helper picks the selected supplier on each quotation (falling back to the quotation's own supplier, then the only supplier listed) and takes the longest supply days. The date is today (or the PO date when opening a saved PO) plus those days. A saved date is never overwritten when opening a PO.

**Reject confirm**: The quantity is validated first so a bad quantity shows the error toast and no dialog. The move runs only after the user confirms.

## Decisions made

**GRN on the bill is not tied to payment.** An earlier version showed "Create GRN" only on paid bills. That was reversed, because the goods are checked before the bill is paid.

**Tabs removed, cards kept.** The "Part Received", "Closed", "Partially Paid" and "Overdue" tabs were removed as asked. The matching summary cards at the top of those pages are still there.

**Bill items use the ordered quantity.** The PO lines do not carry a billed so far number, so a second bill against the same PO is pre filled with the full ordered quantity and the user has to lower it. The backend check still protects against over billing.

**Send is hidden, not deleted.** The PO send code is commented out instead of removed, and the API method `markSent` is untouched.

## Bugs found while testing (already there before, not fixed here)

**1. Other pages may send a page size above 100.** The bill form sent `pageSize: 500` and failed. Other list calls were not checked, so a similar failure may exist elsewhere.

**2. "Create Bill" shows on any non draft PO.** The button on the PO modal does not check what is left to bill. The backend stops a bad bill, but the button still appears.

## Notes

- Several of these files also hold other uncommitted work from earlier tasks (for example the quotation approval flow and the login screen). The table above lists only what this task changed.
- The delivery date on PO2612220004 was empty because it was created before the backend change. Opening it for edit now fills the date, but it is only saved when Save PO is pressed.
- If the delivery date is still blank, check that the supply days were saved for that supplier on the quotation comparison page.

## Next steps

- Block payment until the goods are accepted in QC (backend cap on the payable amount, plus the payable limit shown on Record Payment and "Pay Bill" disabled in the list).
- Pre fill the bill quantity with what is left to bill (ordered minus already billed) instead of the full ordered quantity.
- Check the other list calls for page sizes above 100.

## Test plan

**Automated tests (no test files added or run):**
- [x] `npx tsc -p tsconfig.app.json --noEmit` in `pvc-plastic-frontend`: passes with no errors.
- [ ] No component or e2e test covers these screens. Not added in this PR.

**Manual checks (local):**
- [ ] Open the PO list and PO modal and confirm there is no GRN or Send button - not run in a browser yet.
- [ ] Tick a PO on New Purchase Bill and confirm the items load at the ordered quantity - not run.
- [ ] Open the bill list and confirm "Create GRN" shows on an unpaid bill and the Qty column is filled - not run, needs the backend change.
- [ ] Click Reject on the GRN accept or reject panel and confirm the dialog appears and Cancel changes nothing - not run.
- [ ] Open a saved draft PO that came from a quotation and confirm the delivery date fills from the supply days - not run.
- [ ] Single supplier quotation: press Confirm and confirm it lands on the "Select & convert PO" tab - not run.
