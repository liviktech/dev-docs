# 2026-12-24 - direct-purchase-eway-gst-vehicle-driver (frontend)

## Summary

The screens could not do five things. New Purchase only worked from a Purchase Order. Create Gate Pass showed even when a required e-Way Bill was missing. New PI took GST and HSN from the Items master, so Add Product had nowhere to set them. The Final Invoice had no place for a delivery surcharge. Vehicle number and driver name in Approve Dispatch were typed by hand. This PR adds Direct Purchase, hides Create Gate Pass until a required bill exists, adds HSN and Tax Profile to Add Product, shows Delivery Surcharges on the Final Invoice screens, and adds Vehicle and Driver master screens with dropdowns in Approve Dispatch. All of it was checked in the browser by the author.

**The Gate Pass modal and the mobile (PWA) purchase form are not changed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/inventory/new-purchase/new-purchase-page.tsx` | New From Purchase Order and Direct radios, styled like the New PO page. Direct opens the purchase form without an order. |
| `src/features/inventory/components/purchase-dialog.tsx` | New `direct` option: title "New Direct Purchase" and it saves with `directPurchase: true`. In Edit Purchase the saved bill shows as View Bill with a cross, and the cross opens the upload button with a "Keep the current bill" link. |
| `src/features/inventory/purchase-tab.tsx`, `purchase-api.ts`, `purchase-types.ts` | New Purchase Type column and a Purchase Type filter next to Supplier, sent to the server as `purchaseType`. |
| `src/features/inventory/components/purchase-view-dialog.tsx`, `purchase-sheet.tsx` | Purchase Type and Purchase Order number on the view dialog and the print and PDF sheet. |
| `src/features/dispatch/types.ts`, `api.ts` | New `ewayBillMissing` flag on a dispatch row. |
| `src/features/dispatch/components/dispatch-table.tsx`, `dispatch-detail-modal.tsx`, `src/features/pwa/dispatch/mobile-dispatch-detail.tsx` | Create Gate Pass is hidden while an invoice above the limit has no live e-Way Bill. View Gate Pass stays. |
| `src/features/e-invoice/components/gst-compliance-panel.tsx` | The "Not Required (Optional)" text no longer mentions an unregistered customer. |
| `src/features/admin-configuration/settings.ts` | The two e-Way Bill limit descriptions say the limit applies to every sale, starting at ₹50,000 and ₹1,00,000. |
| `src/features/products/product-dialog.tsx` | Add Product, Basic Details and Routing: new HSN Code, HSN Description and Tax Profile fields, two per row. Tax Profile has an add option and starts on the 18% profile. |
| `src/features/products/api.ts`, `types.ts` | The product carries HSN Code, HSN Description and Tax Profile. |
| `src/features/invoices/create-proforma-invoice.tsx` | Wording only, GST and HSN now come from the Product. |
| `src/features/final-invoices/types.ts`, `api.ts` | `deliverySurcharge` on the preview, list and detail. |
| `src/features/final-invoices/components/create-final-invoice-panel.tsx` | A Delivery Surcharges row between Round Off and Invoice Total when it is above 0. |
| `src/features/final-invoices/components/final-invoice-detail-modal.tsx`, `final-invoice-as-proforma-data.ts` | Same row in the detail view, and the print and PDF data. |
| `src/features/pi-status/components/proforma-invoice-sheet.tsx`, `src/lib/pdf/proforma-invoice-pdf.ts` | Delivery Surcharges row on the sheet and the PDF. |
| `src/features/e-invoice/types.ts`, `components/einvoice-sheet-data.ts` | Other charges row on the e-Invoice sheet. |
| `src/features/pi-status/components/approve-party-modal.tsx` | Delivery Surcharge label with a note that it is added to the Final Invoice, not the PI. The Delivery Type, Promised Delivery Date and Delivery Surcharge fields have the same width, height and corners. |
| `src/features/stock-masters/config.ts`, `queries.ts`, `types.ts`, `api.ts` | New Vehicle and Driver master definitions, hooks and ownership fields. |
| `src/features/stock-masters/stock-master-dialog.tsx` | Ownership field (Company Own or Customer's Own) and a Customer dropdown for customer-owned records. A vehicle number is forced to capitals and letters and digits only, with a 13 character limit and a valid number check. |
| `src/features/stock-masters/stock-master-page.tsx` | Ownership column with a badge, an ownership filter next to Search, and ownership in the view dialog. Vehicle numbers show in capitals and the column is named Vehicle Number. |
| `src/features/stock-masters/ownership-badge.tsx` (new), `ownership-options.ts` (new) | The Company Own (green) and Customer's Own (amber) badges and the option list. |
| `src/routes/admin.vehicles.tsx` (new), `src/routes/admin.drivers.tsx` (new) | The two screens, guarded by their view rights. |
| `src/components/layout/nav-items.ts`, `src/features/auth/permissions.ts`, `src/features/roles/rights-picker.tsx` | Menu items, the eight new rights, and the Vehicle and Driver groups in the role rights picker. |
| `src/lib/lookup.ts` | Vehicle and driver lookups with ownership and customer. |
| `src/features/dispatch/components/approve-dispatch-modal.tsx` | Vehicle Number and Driver Name are now searchable dropdowns of active records, filtered to the dispatch's customer. Each option shows the customer's name and a Customer's Own badge where it applies, and there is a quick add option at the bottom of each dropdown for users who have the Add right. |
| `src/features/dispatch/api.ts`, `queries.ts`, `dispatch-page.tsx` | Approve sends `vehicleCode` and `driverCode`. |
| `src/features/dispatch/types.ts`, `components/dispatch-table.tsx`, `dispatch-detail-modal.tsx` | Ownership and customer code on a dispatch, and the Customer's Own badge in the table and the detail. |
| `src/features/pwa/dispatch/dispatch-approval-sheet.tsx`, `mobile-dispatch-detail.tsx` | The phone approval sheet uses the same dropdowns and customer filter. Customer-owned options carry a "Customer's Own" tag in the label. |

## Why

These are the screens for the backend changes in `PR-backend-2026-12-24.md`. Direct Purchase and the e-Way Bill gate pass rule came from the owner's rules on buying and dispatch. HSN and Tax Profile moved to the Product so they are set once. The delivery surcharge has to be visible wherever a Final Invoice total is shown, so the numbers match everywhere. Vehicle and Driver masters replace typed values with a clean list.

## How

**Direct purchase**: the New Purchase page keeps From Purchase Order as the default and unchanged. Direct is a second radio that opens the same purchase form without an order and sends `directPurchase: true`.

**Create Gate Pass visibility**: the table row flag covers the first paint, and the detail answers once it has loaded. A gate pass that is already issued stays viewable.

**Delivery surcharge**: the screens only show the numbers the server sends. There is no surcharge maths in the frontend. The row shows only when the amount is above 0, in the same place on the create panel, detail, sheet, PDF and e-Invoice sheet.

**Vehicle and Driver screens**: they reuse the shared master page and dialog, so they look and behave like the other masters. The Ownership filter sits beside Search like the filters on the Dispatch screen.

**Approve Dispatch dropdowns**: only active records are listed. A customer-owned record tied to a customer is listed only on that customer's dispatches. The server checks the same rule when Confirm is pressed.

## Decisions made

**Gate Pass modal is unchanged.** It still takes a typed vehicle and driver, because only the Approve Dispatch step was asked for.

**The badge shows only for Customer's Own on dispatch screens.** Company vehicles are the normal case, so a badge on every row would be clutter. The master screens show both badges.

**Mobile purchase form and mobile Vehicle and Driver screens are not built.** Only the phone approval sheet was updated, because it had to change with the approve request.

## Notes

- `src/routeTree.gen.ts` is generated from the two new route files when the app is built.
- A deactivated vehicle or driver stays on old dispatches. It is only hidden from the dropdowns.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit -p tsconfig.app.json`: clean.
- [x] `npx vite build`: builds, and regenerates the route tree with the two new routes.

**Manual checks (local, in the browser):**
- [x] New Purchase with From Purchase Order and Direct, the Purchase Type column and filter, the view dialog, print and PDF, and Edit Purchase with the saved bill replaced and kept.
- [x] Create Gate Pass is hidden on the table, the detail and the phone detail until a required e-Way Bill exists, and View Gate Pass still works.
- [x] Add Product with HSN Code, HSN Description and Tax Profile, and the settings text for the e-Way Bill limits.
- [x] Admin Approval with an Express surcharge, then the Final Invoice create panel, detail, print, PDF and e-Invoice sheet showing Delivery Surcharges. The three delivery fields in Admin Approval line up.
- [x] Vehicles and Drivers screens: add, edit, view, deactivate, ownership and customer, ownership filter and badges, vehicle number typed in lower case becoming capitals.
- [x] Approve Dispatch with the vehicle and driver dropdowns, customer filtering, badges with the customer's name, and quick add.
