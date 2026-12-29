# 2026-12-28 - sidebar-po-bills-payments-mail-fixes (frontend)

**Backend PR**: `pvc-plastic-backend` - `<backend PR link>` (mail settings, Approved filter for Sent POs, payment total amount). Merge the backend first. If the frontend goes first, the new Total Amount column on payments shows "—" and Sent POs are missing from the Approved tab until the backend is live.

## Summary
The sidebar opened the wrong menu on the Production QC page, and the purchase screens were missing a few things users asked for: Approve in the draft PO menu, a Partially Paid bills tab, a total amount on payments, and the new PO opening after a quotation is converted. This PR fixes those and removes the Sent tab from Purchase Orders. Only the TypeScript compiler was run, nothing was clicked through in a running app.

**The "payment not started" request for the Purchase Bill payments tab is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/components/layout/Sidebar.tsx` | Works out the single most specific menu path that matches the URL across all groups, and uses it for the open group, the highlighted group and the active child. Before, `/production` (Work Order) also matched `/production/qc`, so the Production group opened and Work Order lit up on the QC page. |
| `src/features/purchase/pages/PurchaseQuotationComparePage.tsx` | After "Select & convert PO", goes to `/purchase/purchase-orders/<new PO id>` so the new PO opens, instead of the PO list. |
| `src/features/purchase/pages/PurchaseOrdersPage.tsx` | New "Approve PO" item in the row menu of Draft POs (confirm dialog, approve permission). The Sent tab is removed and the Approved tab count now includes Sent POs. |
| `src/features/purchase/pages/PurchaseBillsPage.tsx` | New "Partially Paid" tab between Open and Paid. |
| `src/features/purchase/pages/PurchasePaymentsPage.tsx` | Purchase Bill tab now comes first and is the default, Advance tab second. New "Total Amount" column before Amount. |
| `src/features/purchase/types.ts` | Added optional `totalAmount` to the payment record type. |

## Why
Users reported that opening Production QC highlighted Work Order, that the draft PO menu had no Approve, that partially paid bills could not be filtered, that the Sent PO tab was not needed, and that totals were missing on the payments screen.

## How
**Sidebar**: one `bestPath` value (the longest child path that matches the URL) is calculated once and reused, instead of each group doing its own prefix match.

**Sent POs**: Sent is still a real status. The Approved tab just covers both, so no PO is hidden.

**Approve PO**: uses the existing `purchaseOrderApi.approve` call that the PO popup already uses.

## Decisions made
**Sent tab removed, status kept.** Removing the status itself would touch the send flow, which is more than was asked.

**"Payment not started" on the Purchase Bill payments tab was left out.** That tab lists recorded payments, so there is nothing "not started" to show. It could mean bills with no payment yet, or payments pending verification (already a status tab). Waiting for the user to say which.

## Bugs found while testing (already there before, not fixed here)
None found in the frontend.

## Notes
- The working tree also holds other unrelated changes on this branch. This document covers only the files listed above.

## Next steps
- Confirm what "payment not started" should show on the Purchase Bill payments tab.

## Test plan
**Automated tests (none written):**
- [ ] No test files were added or run for these changes.
- [x] `tsc --noEmit`: no errors in any file listed above.

**Manual checks (local):**
- [ ] Open Production QC from the sidebar, QC highlighted and Work Order not - not run, only the type check was done.
- [ ] Select & convert PO on a quotation, new PO popup opens - not run.
- [ ] Approve a draft PO from the row menu - not run.
- [ ] Partially Paid tab on Purchase Bills, and Total Amount on both payment tabs - not run.
