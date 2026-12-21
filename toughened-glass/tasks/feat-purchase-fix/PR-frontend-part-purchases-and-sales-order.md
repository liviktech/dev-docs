# 2026-12-17 - part-purchases-and-sales-order (frontend)

## Summary

This PR covers the screens for charge categories, Purchase Orders made from several indents, part purchases with Close Balance, and the rename of "Order Booking" to "Sales Order". It also cleans up several screens: the Admin Approval modal was redesigned, PI payments now expand one by one and show the time, the approved Purchase Order and purchase detail views are wider, and Purchase now sits above Sales in the sidebar.

Approval rules, what gets saved on approval, and the Customer Approval modal had to stay the same, and they did not change. The flows were tested in the browser.

**Code, file and route names with "order booking" are not renamed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/charges/category-options.ts` (new) | Category list: General plus the active work centres. |
| `src/features/charges/charge-dialog.tsx` | Required Category dropdown replaces the "Fabrication charge" checkbox, with "+ Add Work Centre". |
| `src/features/charges/types.ts` | `workCenterCode` and `workCenterName`. |
| `src/routes/admin.charges.tsx` | Category column and view field. |
| `src/features/pwa/master/adapters.ts`, `master-form.tsx`, `master-types.ts` | Category field on the mobile charge form and card. A select field can now load its options. |
| `src/features/order-booking/add-product-modal.tsx` | Charges follow the ticked work centres, hand-added charges of an unticked one are removed with a message, and other work centres' details are saved. Wording changed to "Sales Order". |
| `src/features/order-booking/api.ts` | Sends the ticked work centres and the other details. |
| `src/features/order-booking/work-center-panel.tsx`, `work-center-detail-modal.tsx`, `process-details.ts` | Every work centre now has View and Edit, with a Process Required and Remark popup for those without their own form. |
| `src/features/order-booking/charges-table.tsx` | Actions column has a proper width so its header no longer runs into Amount. Wording changed. |
| `src/features/production-scan/components/stage-work-panel.tsx`, `stage-utils.ts`, `types.ts`, `src/features/pwa/work-orders/stage-format.ts` | Show the new `PROCESS` stage and its remark. |
| `src/features/procurement/new-po/new-po-page.tsx` | Tick one or more approved indents, with total sheets and SQM. |
| `src/features/procurement/purchase-request-dialog.tsx` | Rebuilt for several indents: Source Indents table, products grouped by indent with subtotals, add or remove a whole indent. Quantities are read only on create and editable on edit. |
| `src/features/procurement/purchase-order-sheet.tsx`, `purchase-order-preview-modal.tsx` | The printed order merges the same glass and size from several indents and shows the indent numbers. |
| `src/features/procurement/close-balance-dialog.tsx` (new) | Close the pending sheets with a required reason. |
| `src/features/procurement/procurement-tabs.tsx` | Several indent and purchase numbers with a "+N" list, "Partially Billed", pending count, Close Balance menu, and the Status and Order Status columns swapped. |
| `src/features/procurement/procurement-views.tsx` | Indent Number, Billed, Pending, Rate and Discount columns, a Purchases table and close details. Approved orders open wider with a tighter table. A commented out "Indents On This PO" field is left in. |
| `src/features/procurement/api.ts`, `queries.ts`, `types.ts` | Close balance call, several indents and the new order fields. |
| `src/features/inventory/components/purchase-dialog.tsx` | On a new purchase from an order, quantity can be lowered (not raised past pending) and rows removed. The order discount follows the quantity unless you type one. |
| `src/features/inventory/new-purchase/new-purchase-page.tsx` | Pending (Sheets) column. Only pending lines and quantities are filled in. |
| `src/features/inventory/capabilities.ts` | Create Purchase shows while sheets are pending. New Close Balance flag. |
| `src/features/inventory/components/purchase-view-dialog.tsx` | Wider modal and tighter product table. |
| `src/components/ui/multi-code-cell.tsx` | Fixed the hover colour of items in the "+N" list. |
| `src/components/layout/nav-items.ts` | Purchase group moved above Sales, and "Sales Order" wording. |
| `src/features/payment-details/payment-details-fields.tsx` | Can show the time beside the Transaction Date. |
| `src/features/pi-status/components/pi-payment-rows.tsx` (new) | Recorded payments, one row each (mode, date, time, amount) that expands to the details. |
| `src/features/pi-status/components/pi-status-drawer.tsx` | Uses the payment rows. Single older payments show the time with the date. |
| `src/features/pi-status/components/approve-party-modal.tsx` | Admin Approval redesigned: summary on top, then payment, then delivery. Narrower modal, segmented delivery type, smaller date field. |
| `src/lib/messages/errors.ts`, `success.ts` | Close balance messages and "Sales Order" wording. |
| `src/features/roles/module-select.tsx`, `rights-picker.tsx`, `right-dialog.tsx` | The Roles screens show "Sales Order" while the saved module code stays the same. |
| `src/features/order-booking/booking-header-form.tsx`, `booking-page.tsx`, `booking-preview-modal.tsx`, `capabilities.ts`, `header-detail-tab.tsx`, `import-from-history-modal.tsx`, `leave-booking-modal.tsx`, `order-booking-pdf.ts`, `order-details-modal.tsx`, `products-tab.tsx`, `review-page.tsx`, `review-tab.tsx`, `work-order-tab.tsx` | "Sales Order" wording only. |
| `src/features/pi-status/components/enquiry-view-modal.tsx`, `order-booking-view-modal.tsx`, `pi-status-table.tsx`, `record-pi-payment-modal.tsx`, `work-order-view-modal.tsx`, `src/features/pi-status/new-pi/new-pi-page.tsx` | "Sales Order" wording only. |
| `src/features/dashboard/components/order-booking-filters.tsx`, `dashboard/registry.ts`, `dashboard/sections/order-booking-section.tsx`, `src/features/reports/order-status/order-status-report.tsx`, `reports/report-menu.ts`, `reports/sales-rep/sales-rep-report.tsx`, `reports/visit-register/visit-register-report.tsx` | "Sales Order" wording on dashboard and reports. |
| `src/features/pwa/enquiry/mobile-enquiry-detail.tsx`, `mobile-modules.ts`, `order-booking/mobile-order-detail.tsx`, `order-booking/mobile-order-list.tsx`, `pi-status/pi-approval-sheet.tsx`, `reports/order-status-report.tsx`, `reports/sales-rep-reports.tsx`, `work-orders/mobile-work-order-list.tsx` (all under `src/features/pwa`), `src/routes/m.orders.tsx`, `src/routes/m.orders_.$bookingId.tsx` | "Sales Order" wording on mobile. |
| `src/features/ai-extraction/photo-review-panel.tsx`, `archive/archive-page.tsx`, `change-requests/api.ts`, `dispatch/components/delivery-order-modal.tsx`, `enquiries/enquiries-page.tsx`, `fir/fir-ro-section.tsx`, `fir/fir-view-dialog.tsx`, `invoices/create-proforma-invoice.tsx`, `items/add-to-product-dialog.tsx`, `production-plan/production-plan-modal.tsx`, `sequences/sequence-dialog.tsx`, `stock-masters/config.ts`, `superadmin/companies-page.tsx` (all under `src/features`), `src/lib/pdf/checklist-pdf.ts`, `src/routes/orders.tsx`, `src/routes/work-orders.tsx` | "Sales Order" wording only. |

## Why

The backend PR adds charge categories, several indents per order and part purchases, which all need screens. "Sales Order" is the name the team wants on screen. The other screen changes came from using them: the approval modal repeated figures and labelled the required advance as "Advance Received", payment history was long to read, and the order and purchase views scrolled sideways.

## How

**Charge category**: the charge preview is sent the ticked work centres, and it recalculates when a work centre is ticked or unticked.

**Part purchases**: the new purchase form starts with what is still pending and checks against it. The server checks again on save.

**Admin Approval**: the same fields and the same single confirm payload as before, only laid out differently. Each figure appears once, and a missing delivery date scrolls into view.

**Payment rows**: the PI view and Admin Approval share one component. The time shown is when the payment was recorded, because only a date is entered for the transaction.

**Wider views**: the modals are wider and the product tables wrap with tighter cells, so the sideways scroll goes on normal screens.

## Decisions made

**Only visible text was renamed.** Code, route, file and permission names keep "order booking", so nothing that depends on them can break.

**Close Balance is offered only after the first purchase.** It ends what is left of an order that was partly billed.

**Delivery is not repeated in the approval summary.** It is chosen in the Delivery Details section below.

## Notes

- Deploy with the backend PR and its migrations 289 to 293.
- `approve-party-modal.tsx` still has lint errors from older code.
- A very small screen or high zoom may still scroll the purchase details table sideways, since it has about 20 columns.

## Next steps

- Fix the two type errors in the final invoice preview modal.

## Test plan

**Automated tests (not run for the frontend):**
- [ ] `npm test`: not run
- [ ] `npx tsc --noEmit -p tsconfig.app.json`: only the 2 older errors listed above

**Manual checks (local):**
- [x] Charge category on desktop and Add Product charges, tested in the browser
- [x] Generic work centre View and Edit popup, tested in the browser
- [x] New PO from several indents, edit, view and print preview, tested in the browser
- [x] Part purchases, pending quantity, Close Balance and order columns, tested in the browser
- [x] "Sales Order" wording across screens, tested in the browser
- [x] Admin Approval modal, payment rows with time, wider order and purchase views, and sidebar order, tested in the browser
