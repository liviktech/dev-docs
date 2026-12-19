# 2026-12-18 - indent-po-approval-remarks-and-line-edits (frontend)

## Summary

Approvals had no place for a note, Purchase Order lines from indents could not be edited, the discount could only be typed in rupees, and a New Purchase from a Purchase Order gave no view of what was ordered, billed and left. Two other screens had bugs: the Create PI page lost the form after PI Preview, and the Charges unit dropdown in Add Product gave wrong quantities and let you pick Percentage for a charge that cannot save with it.

This PR adds Approval Remarks to the Approve Indent, Approve Purchase Order and Approve Purchase Bill popups and shows them on the details screens. It makes Purchase Order lines editable when made from indents, with a history icon for orders that differ from their indents. It adds an Amount or Percentage discount to Update Order Status and New Purchase. It adds Ordered, Billed and Balance columns and a Select checkbox for each order product in New Purchase. It fixes the PI preview reset and the Charges unit dropdown.

Approval rules, what gets saved on approval, the creator's remarks and the existing part purchase flow had to keep working. All of it was tested in the browser.

**The one-click "Generate e-Invoice and e-Way Bill" on the Dispatch screen is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/components/ui/confirm-action-modal.tsx` | Optional `children` shown under the message, used for the remarks box. |
| `src/features/procurement/procurement-tabs.tsx` | Approve Indent and Approve Purchase Order send the approval remarks. A history icon beside the order number opens the changes from the indent. |
| `src/features/procurement/indent-changes.tsx` (new) | The history icon button and the "changes from the indent" dialog. |
| `src/features/procurement/procurement-views.tsx` | Approval Remarks shown on the Indent view (straight below Updated By) and the Purchase Order view. |
| `src/features/procurement/purchase-request-dialog.tsx` | Order lines are editable (product, glass, colour, thickness, sheet size, quantity, remark). Request Qty is narrower and Remarks wider. The modal is wider. |
| `src/features/procurement/assign-supplier-dialog.tsx` | Update Order Status has a discount type dropdown ("Amount (₹)" or "Percentage (%)") beside the typed value. Rate, Discount and the modal widths were tuned. |
| `src/features/procurement/api.ts`, `queries.ts`, `types.ts` | Approval remarks, line spec fields, discount type and percent, and the changed-from-indent flag. |
| `src/features/inventory/components/purchase-dialog.tsx` | New Purchase shows Ordered, Billed and Balance before Purchase Qty, blocks a quantity above the balance, and has a Select checkbox for order products in place of the remove icon. Unticked products stay pending and are skipped in checks, totals and save. Discount type dropdown, narrower Rate and Discount and Additional Charges columns. |
| `src/features/inventory/components/purchase-view-dialog.tsx` | Shows Approval Remarks on a saved purchase. |
| `src/features/inventory/new-purchase/new-purchase-page.tsx` | Passes the ordered and billed quantity of each order line into the New Purchase modal. |
| `src/features/inventory/purchase-tab.tsx` | The Approve Bill popup has an Approval Remarks box (max 500 with a counter). |
| `src/features/inventory/purchase-api.ts`, `purchase-queries.ts`, `purchase-types.ts` | Approval remarks on the bill approval call, and the new ordered, billed and remarks fields. |
| `src/features/inventory/purchase-cost.ts` | `typedDiscountOf` works out the rupee discount from a rupee or percentage entry the same way the server does. |
| `src/features/order-booking/charges-table.tsx` | Unit dropdown no longer offers Percentage for charges added by hand. Changing the unit sets the quantity (Fixed is always 1 and locked, SQM is the chargeable area, NOS is the total pieces, or the rule's own count when going back to the rule's unit). |
| `src/features/order-booking/add-product-modal.tsx` | Passes the rule's own unit and quantity to the table. Save stops with a message when a charge that is billed by quantity has a quantity of zero (it used to turn into 1 or be refused by the server). Save as draft is not blocked. |
| `src/features/pi-status/new-pi/new-pi-page.tsx` | Create PI from a Sales Order no longer resets the form and the chosen GSTIN after PI Preview. |

## Why

Approvers wanted to leave a note and see it later. Buyers needed to correct a product or size on the order itself, and to enter discounts as a percentage. Part purchases needed the ordered, billed and balance figures in front of the user, plus a way to pick only some products of an order for a bill.

The PI preview bug was reported on Sales Order ORD-20261218-218. The Charges unit dropdown was found while checking what it does.

The remarks boxes and the widths were quick. The real work was the Select checkbox flow in New Purchase and the Create PI page.

## How

**Approval remarks**: the existing confirm popups get a labelled box (up to 500 characters). It is sent only on approve. The details screens show it only when there is one. On the Indent view it sits straight below Updated By.

**Editable order lines**: lines start from the indent line and can be changed. The history icon shows only when an order differs from its indent. The indent is not changed.

**Discount type**: the dropdown and the typed value stay in one cell. Percent is worked out to rupees with the same rounding as the server, so totals match what is saved.

**Ordered, Billed, Balance**: for a new purchase, Balance is pending minus the quantity typed. For a saved purchase it is ordered minus billed. A quantity above the balance is clamped. There is no "fill balance" button, so nothing is filled in for the user.

**Select checkbox**: order products start unticked with an empty quantity. Typing a quantity ticks the row. Unticking clears it. Unticked rows are dimmed and skipped everywhere, and stay pending on the order. Saving with nothing ticked shows "Select at least one product and enter its purchase quantity".

**PI preview reset**: the preview shares a query with the "already linked" check, and its refetch swapped the form for a spinner. Once the check has passed for a Sales Order, later refetches no longer swap the form.

**Charges unit**: Percentage stays only for a charge whose rule is itself a percentage. Switching back to the rule's own unit restores the rule's quantity (for example 2 holes on 2 pieces gives 4).

## Decisions made

**Dispatch one-click e-Invoice and e-Way Bill not kept.** It was built and then rewound by the author. Nothing else depended on it. E-Invoice is still generated on the Final Invoices page and the e-Way Bill on the Dispatch screen.

**Percentage hidden for manual charges instead of supported.** A manual charge saved as a percentage was rejected by the server on Save. Hiding it was chosen over adding percentage support to manual charges.

**Unticked rows dimmed, not disabled.** The checkbox must stay usable, so only the other cells of the row are dimmed and made unclickable.

**No cap lifted on order quantity.** A Purchase Order line may go above its indent quantity. A New Purchase may not go above the order's pending quantity.

## Bugs found while testing (already there before, not fixed here)

**1. Lint errors on files this PR touches.** One `any` in `assign-supplier-dialog.tsx` and two react-refresh export errors in `purchase-view-dialog.tsx`, plus ref-in-render errors in `charges-table.tsx` and `add-product-modal.tsx`. They were there before. Two warnings in `purchase-dialog.tsx` (an unused eslint-disable and a missing `taxProfiles` dependency) are also old.

**2. Dimmed rows can still be reached with Tab.** Unticked rows in New Purchase are not clickable, but the keyboard can still reach their inputs.

**3. Older manual Fixed charges still open as "1 NOS".** Charges saved before the backend change keep their stored type.

## Notes

- The first `tsc --noEmit` at the repo root checks nothing here. Use `npx tsc --noEmit -p tsconfig.app.json`, which is clean.
- A crash when pressing Next in New Purchase from an order ("Could not show this screen") came from `showActions` being used before `rowStockLocked` was declared. It was fixed in this PR before it was committed. `tsc` does not catch this kind of error.
- Older purchases with no link to an order line show a dash in Ordered, Billed and Balance.
- The saved-purchase Balance does not look at Close Balance.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit -p tsconfig.app.json`: clean.
- [ ] `npx eslint` on the changed files: no new errors. The old ones are listed in bug 1.
- [ ] Frontend tests for these screens: none exist, so none were added.

**Manual checks (local), all tested by the author in the browser:**
- [x] Approve an Indent, a Purchase Order and a Purchase Bill with remarks and see them on the details screens.
- [x] Edit lines of a Purchase Order made from indents and open the history icon.
- [x] Update Order Status and New Purchase with Amount and Percentage discounts, and the width changes on Update Order Status, New Purchase and Create PO.
- [x] New Purchase from an order: Ordered, Billed and Balance, the quantity block, and the Select checkboxes (including nothing selected).
- [x] Create PI from Sales Order ORD-20261218-218: choose a GSTIN, press PI Preview, and the form and GSTIN stay.
- [x] Add Product charges: change NOS to SQM and back to NOS on a rule charge, pick Fixed, and try a zero quantity on Save.
