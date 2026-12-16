# 2026-12-16 - product-drafts-and-po-supplier (frontend)

## Summary

This PR adds "Save as Draft" to Add Product, keeps fabrication and logo charges in step with the choices on screen, makes the Add Product charges section easier to use, and moves the supplier choice onto the purchase order itself. It also makes small fixes on the customer dialog and the New PI screen. All changes were tested in the browser by the author.

## What changed

| File | Change |
|---|---|
| `src/features/order-booking/add-product-modal.tsx` | Save as Draft and the question on closing with unsaved input. Fabrication and logo charges follow the screen. Deleting a charge no longer recalculates the others. Charges recalculate when the user leaves the Rate field. A missing charge rate is reported on Save. New charges start with the size rows' total Qty. No previous pricing popup when both rates are equal, or again on a reopened draft. The Cancel button is now Back. |
| `src/features/order-booking/charges-table.tsx` | Red asterisk on Rate. The Qty title sits over the number box only. Switching a charge back to NOS uses the size rows' total Qty. |
| `src/features/order-booking/products-tab.tsx` | Shows stored drafts with a Draft badge and their figures. Delete is in the three dots menu. Asks before Submit when drafts are still pending. |
| `src/features/order-booking/product-drafts.ts` (new) | Draft types and API calls. |
| `src/features/order-booking/leave-booking-modal.tsx` | Title, message and button names can be passed in. The old wording is the default. |
| `src/features/order-booking/api.ts` | Sends `draftId` on save and `fabricationActive` on the charges preview. |
| `src/features/charges/charge-dialog.tsx`, `types.ts` | "Fabrication charge" checkbox. |
| `src/features/procurement/purchase-request-dialog.tsx` | Required Supplier field with "+ Add Supplier". |
| `src/features/procurement/assign-supplier-dialog.tsx` | Shows the supplier as a read-only field. Only an older order with no supplier still gets the dropdown. |
| `src/features/procurement/procurement-tabs.tsx` | Preview is enabled as soon as an approved purchase order has a supplier. |
| `src/features/procurement/types.ts` | `supplierCode` on the purchase order input. |
| `src/features/parties/party-dialog.tsx` | Every address and bank row has a delete icon. On the default row it shows a warning that says what to do. |
| `src/features/pi-status/new-pi/new-pi-page.tsx`, `src/features/invoices/create-proforma-invoice.tsx` | Cancel button that gives a fresh New PI screen, in place of most Previous buttons. |

## Why

These came from the team using the screens: lost input, charges that did not match the choices on screen, loaders that ran when nothing had changed, and a supplier asked too late in the purchase flow.

## How

**Drafts**: the window's state is sent as it is and put back when the draft is opened, including the charges, so they are not calculated again.

**Logo charges**: choosing None removes the logo charge, and deleting the logo charge sets the logo to None. Changing from one logo to another does not recalculate.

**Quantity on a new charge**: it is the total Qty of all size rows, because charges belong to the whole product. SQM charges still use the chargeable area.

**Start over on New PI**: the form gets a new key, which drops the picked orders and typed values.

## Decisions made

**Supplier is read-only in Order Status.** It is chosen on the purchase order. The dropdown stays only for old orders that have none.

**Quantity is filled once.** It is set when the charge is added. Changing a size Qty afterwards does not change it.

**Old Previous buttons are commented out, not deleted.** The Previous button on step 2 of the Direct flow is kept.

## Notes

- Needs the backend PR of the same date, including migrations 286 and 287.
- The order date on the purchase order preview shows a dash until the order placed date is saved.

## Test plan

**Automated tests (none added):**
- [x] Type check `npx tsc --noEmit -p tsconfig.app.json`: passed.

**Manual checks (local):**
- [x] Add Product drafts, charges, logo and fabrication behaviour, tested in the browser by the author.
- [x] Purchase order supplier, preview and Order Status, tested in the browser by the author.
- [x] Customer dialog delete warning and New PI Cancel button, tested in the browser by the author.
