# 2026-12-03 - tracker-sheet-bugs-2 (frontend)

## Summary

This is the second round of tracker sheet fixes on this branch. The Quality Check form could only take one reject reason per line, the QC table did not show who created or approved a check, the New PI form listed every party address in both address dropdowns, the PI preview sheet had uneven amount alignment, the Status column sat at the far end of many tables, the Sales Rep form had no State field, the Rejected Stock tab was hard to read, the Add Address form could save the same address twice, and the PI Status pager was cut off at the bottom of the screen.

Checked with `npx tsc --noEmit -p tsconfig.app.json` (clean) after each change. Most screens were not walked through in the running app, only some of them (see the Test plan for which).

**Status tabs on Rejected Stock (Pending / Partly Settled / Settled) are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/inventory/qc/qc-form-dialog.tsx` | A line can now reject sheets for several reasons. One reason shows an inline dropdown, more than one shows a strip with one entry per reason. Entries are clamped to what is possible, with no toast. Remove-reason uses the shared close button. Modal widened to 1200px so there is no horizontal scrollbar. |
| `src/features/inventory/qc/api.ts` | New `RejectPart` type, `rejectSummary()` helper, `rejectReasons`, `createdByName` and `createdAt` fields. |
| `src/features/inventory/qc/qc-view-dialog.tsx` | Shows the reason split per line and the audit details. |
| `src/features/inventory/qc/quality-check-tab.tsx` | Uses the shared `auditColumns()` (created by, created at, approved by, approved at). |
| `src/features/inventory/rejected/rejected-stock-tab.tsx` | Purchase No and QC No open the read-only views. New Status, Checked On, Line, Glass and Reject Reason columns. New supplier dropdown and Reset button. |
| `src/features/inventory/rejected/api.ts` | Reads `qcId` and `rejectReasons`. Sends `supplierCode`. |
| `src/features/invoices/create-proforma-invoice.tsx` | Bill-To lists only Billing and Office addresses. Delivery Site Address lists only Delivery and Shipping addresses. |
| `src/features/parties/party-dialog.tsx` | "Same as Billing" style copy checkboxes in Add Address. The checkbox is hidden when the selected type already holds that address. An identical address of the same type is refused, with the message under Pincode. |
| `src/features/pi-status/components/proforma-invoice-sheet.tsx` | Totals, order summary and machining charges use one shared alignment. Processing and Machining Charges moved above the Particulars table as an amount-only section with the rupee symbol. |
| `src/features/pi-status/components/pi-status-table.tsx` | Wrapper changed from `h-full` to `flex-1 min-h-0` so the pager is not pushed off screen. The pager is shown from 1 record. |
| `src/components/ui/data-table.tsx` | New optional `minRowsForPagination` prop (default 5, so other tables are unchanged). |
| `src/features/sales-reps/sales-rep-dialog.tsx`, `types.ts`, `api.ts` | New State dropdown (default Tamil Nadu), Assigned Region dropdown filled from that state's cities, Enquiries per Month on its own row. |
| `src/routes/admin.sales-reps.tsx` | State column and detail row. |
| Order booking header-detail tab, final invoices table, final invoice payments tab, dispatch table, purchase tab, purchase payments tab, procurement tabs, stock tab, stock master page, party route, work orders route, FIR page, expenses page, sales visits page | Status column moved towards the front (after the code or number column). Only the column order changed. |
| `src/features/inventory/components/purchase-dialog.tsx` and `src/features/pi-status/new-pi/new-pi-page.tsx` | In the same commit, but not part of this work: a Total Discount line in the purchase totals, and the PI type radios locked once a booking form is open. Review them separately. |

## Why

These came from the tracker sheet and from the user's review of the screens. Most were small. The real work was the QC reject split (form, API shape and view all change together), and the address filter, where the type rules had to match the defaults and the Add Address flow.

## How

**Reject reasons by part**: each QC line holds a list of `{ reason, pieces }`. The pieces must add up to the rejected total and a reason can be used once per line. Changing the rejected or received count trims the parts to fit instead of showing an error.

**Address types**: `BILLING_ADDRESS_TYPES` (Office, Billing) and `DELIVERY_ADDRESS_TYPES` (Delivery, Shipping) drive the dropdown lists, the default pick, and what gets selected after "+ Add Address". If the party has no address of a kind, the field stays empty.

**Duplicate address**: two addresses are the same when the type, both street lines, city and pincode match, ignoring case and extra spaces. When editing, the address being edited is not compared with itself.

**Pager height**: the legend row sits above the table, so a wrapper at 100% height overflowed by the legend height. Letting it fill only the remaining space keeps the pager inside the screen.

**Same on purpose**: the shared `DataTable` default of 5 records for showing a pager is unchanged for every other table.

## Decisions made

**No status tabs on Rejected Stock.** Pending, Partly Settled and Settled tabs were built and then removed at the user's request. Only Open and All remain, and the status shows as a column instead.

**Hidden "Same as" checkbox instead of a disabled one.** Once the selected type already holds the copied address, the option is removed so the form is not cluttered with a checkbox that does nothing.

**Empty address instead of a fallback.** A party with no Billing address leaves Bill-To empty rather than falling back to its first address of any type. This follows "billing only billing address, delivery only delivery address".

## Notes

- A saved PI whose stored address is of the other kind will not show it in the matching dropdown when edited.
- The backend commit for this work adds migrations 220 and 221, which must be run with `npm run migrate` before the QC split and the Sales Rep State field work.
- The Add Address duplicate check is on the form only. The backend does not refuse a duplicate address.

## Next steps

- Add the same duplicate address check on the backend so other clients cannot save one.

## Test plan

**Automated tests (no test files were added or run):**
- [x] `npx tsc --noEmit -p tsconfig.app.json`: clean after the last change.

**Manual checks (local):**
- [ ] QC form with 2 rejected sheets, two reasons: not walked through in the running app after the final width change.
- [ ] New PI for a party with one Billing and one Delivery address: not walked through in the app. The party data was read from the database, which showed one of each, so each dropdown should show one entry.
- [ ] Add Address with a copied Billing address then a second Delivery: not walked through in the app.
- [ ] PI Status pager: not checked in the app. The cause (wrapper height) was found from the screenshot and the layout code.
