# 2026-12-24 - direct-purchase-eway-gst-vehicle-driver (backend)

## Summary

Five things were missing or wrong on the server. Goods could only be bought against a Purchase Order. The e-Way Bill rule was different for registered and unregistered customers and was not enforced anywhere before goods left. GST % and HSN were read from the Items master instead of the Product. An Express or Same Day delivery surcharge was pushed into the Proforma Invoice (and taxed) at Admin Approval. Vehicle number and driver name on a dispatch were free text. This PR adds Direct Purchase, one e-Way Bill rule with a gate pass check, GST and HSN from the Product, the delivery surcharge on the first Final Invoice, and Vehicle and Driver masters (with ownership) used by Approve Dispatch. All of it was checked in the browser by the author.

**Mobile (PWA) purchase form changes are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/modules/inventory-purchase/inventory-purchase.schema.ts` | New optional `directPurchase` flag. A purchase needs a Purchase Order or `directPurchase`, never both and never neither. New `purchaseType` list filter (`PURCHASE_ORDER` or `DIRECT`). |
| `src/modules/inventory-purchase/inventory-purchase.service.ts` | A direct purchase drops any order line link on its items and skips the Purchase Order checks (`assertPurchaseRequestsUsable`, `assertWithinOrder`). |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | The purchase type filter, worked out from whether a Purchase Order is linked. |
| `src/modules/inventory-purchase/direct-purchase-schema.test.ts` (new) | Tests for the direct purchase rules. |
| `src/shared/gst/gst-invoice-snapshot.ts` | The e-Way Bill rule no longer looks at whether the customer is registered. It is required only when the invoice total is above the company limit. The same file also checks totals against the invoice amount without the delivery surcharge, and a GST split that follows the surcharge rule (see below). |
| `src/shared/gst/eway-bill-requirement.ts` | `isEwayBillRequired` lost its "unregistered buyer" argument, so every customer follows the limit. |
| `src/shared/gst/gst-codes.util.ts`, `src/shared/gst/gst-invoice-source.repository.ts` | The default limits are now two named values: ₹50,000 inside the state and ₹1,00,000 to another state. |
| `src/database/migrations/321_eway_bill_limit_defaults.sql` (new) | Sets the column defaults for the two limits on `core.company` and sets both limits on every existing company row. |
| `src/modules/dispatch/dispatch-progress.ts` | New `ewayBillBlockers`, one reason per invoice that needs a bill and has none. |
| `src/modules/dispatch/dispatch-shipment.repository.ts` | New `listInvoiceIdsWithLiveEwayBill`. Removed the unregistered buyer lookup. |
| `src/modules/dispatch/dispatch-shipment.service.ts` | New `gatePassEwayBlockersFor` and `markEwayBillMissing`. The list marks approved dispatches that still wait for a bill. |
| `src/modules/dispatch/dispatch.service.ts` | Create Gate Pass refuses with `GATE_PASS_EWAY_BILL_REQUIRED` when a required bill is missing. The table page carries the `eway_bill_missing` flag. |
| `src/modules/dispatch/eway-bill-blockers.test.ts` (new) | Tests for the blocker reasons. |
| `src/database/migrations/322_product_hsn_tax_profile.sql` (new) | Adds HSN code, HSN description and tax profile to `master.product`, and fills them for existing products. |
| `src/modules/master/product/product.schema.ts`, `product.service.ts`, `product.repository.ts`, `product.types.ts` | HSN Code and Tax Profile are required when a product is saved. HSN Description is optional. They are read and written with the product. |
| `src/modules/master/product/product-gst-schema.test.ts` (new) | Tests for the product HSN and tax profile fields. |
| `src/modules/master/lookup/lookup.repository.ts` | The product lookup carries the product's HSN and tax profile. |
| `src/shared/gst/line-tax-resolver.ts`, `line-tax-resolver.test.ts` | GST % and HSN for an invoice line now come from the Product. The Items master is no longer used for this. |
| `src/shared/constants/error-messages.ts` | New messages for the product HSN and tax profile checks. |
| `src/database/migrations/323_final_invoice_delivery_surcharge.sql` (new) | New `delivery_surcharge` column on `invoice.final_invoice`, default 0. Existing invoices stay at 0. |
| `src/modules/proforma-invoice/proforma-invoice.repository.ts` | Admin Approval only saves the delivery type, promised date and surcharge amount. It no longer adds a charge row or changes the PI total. |
| `src/modules/final-invoice/final-invoice.repository.ts` | Works out which invoice carries the surcharge (the first live Final Invoice of the PI) and stores it. Advance share, the PI cap and the previous invoices total all use the total without the surcharge. |
| `src/modules/final-invoice/final-invoice.service.ts`, `final-invoice.types.ts` | The preview and the saved invoice carry `deliverySurcharge`. Invoice total is the base total plus the surcharge, and the surcharge is fully due on that invoice. |
| `src/shared/gst/gst-invoice-source.repository.ts`, `gst-provider.types.ts`, `sandbox-gst.provider.ts`, `src/modules/e-invoice/e-invoice.payload.ts` | The surcharge goes to the e-Invoice as non-GST other charges, so the invoice value still adds up. |
| `src/modules/tally/tally.sources.ts` | The surcharge is its own sales line in Tally and the GST split is checked on the base amount. |
| `src/shared/gst/unregistered-buyer.test.ts` | Updated for the new e-Way Bill rule and the surcharge, and a new surcharge case. |
| `src/database/migrations/324_driver_vehicle_master.sql` (new) | New `master.vehicle` and `master.driver` tables, `vehicle_code` and `driver_code` on `invoice.dispatch`, and eight new rights (view, add, edit, delete for each master). |
| `src/database/migrations/325_vehicle_driver_ownership.sql` (new) | `ownership` (`COMPANY` or `CUSTOMER`) and an optional customer link on both masters, and ownership snapshot columns on `invoice.dispatch`. |
| `src/modules/master/stock-option/stock-option.config.ts` | New `VEHICLE_CONFIG` and `DRIVER_CONFIG`, with the ownership and customer fields. |
| `src/modules/master/stock-option/stock-option.schema.ts` | A vehicle name is stored in capitals without spaces or dashes and must be a valid vehicle number. New `ownership` list filter. |
| `src/modules/master/stock-option/stock-option.service.ts`, `stock-option.repository.ts`, `stock-option.routes.ts` | Ownership rules (a company record has no customer, the customer must exist), the ownership filter, and the `/master/vehicles` and `/master/drivers` routes. |
| `src/modules/master/master.routes.ts`, `master-rights.ts`, `src/shared/rbac/permissions.ts` | The two new screens and their eight rights. |
| `src/modules/master/lookup/lookup.datasets.ts`, `lookup.repository.ts` | New `vehicles` and `drivers` lookups that carry ownership and customer. |
| `src/modules/dispatch/dispatch.schema.ts` | Approve takes `vehicleCode` and `driverCode` instead of typed text. |
| `src/modules/dispatch/dispatch.service.ts`, `dispatch.repository.ts` | Approve loads the picked vehicle and driver from the masters, accepts only active ones and refuses a customer record tied to another customer. It saves the codes, the number and name, and the ownership on the dispatch. Gate pass and e-Way Bill vehicle changes keep the codes in step. |
| `src/modules/dispatch/dispatch-shipment.service.ts`, `dispatch.types.ts` | Pending PI rows now carry the customer code. |
| `src/scripts/reset-master-data.ts` | The two new tables are included in the master reset. |
| `tests/rbac-permission-catalog.test.ts`, `tests/dispatch-shipment-schemas.test.ts`, `src/modules/dispatch/dispatch-validation.test.ts` | Updated for the new migration, the new approve fields and the new rights. |

## Why

Direct Purchase: goods bought and billed with no Purchase Order had nowhere to go. e-Way Bill: the owner wants goods above the limit never to leave without a bill, while small invoices can go freely. GST from Product: the tax details belong to the product being sold, so they are set once in Add Product. Delivery surcharge: the PI amount and its GST were already confirmed on New PI, so the Express or Same Day surcharge must be added only on the Final Invoice, without GST. Vehicle and Driver masters: typed vehicle numbers and driver names gave inconsistent data, and customers who send their own vehicle needed to be told apart.

## How

**Direct purchase**: the request must say `directPurchase: true` on purpose. It is never assumed from a missing Purchase Order. Everything after the save (bill approval, QC, stock, payment) is the same as before. No table change was needed, because the purchase's order link was already optional.

**e-Way Bill rule**: required only when the invoice total is strictly above the limit, for registered and unregistered customers alike. The limit depends on where the goods go (inside the seller's state or to another state). It is checked when the gate pass is created, not at Approve, because a bill can only be made after the dispatch is approved. Old-flow shipments and Replace Orders are skipped.

**GST from Product**: line tax is read from the product's tax profile and HSN. Migration 322 fills these for existing products so old data keeps working.

**Delivery surcharge**: the first live Final Invoice of a PI carries the whole surcharge, once, with no GST. The advance share (for example 50%) is worked only on the total without the surcharge, so the surcharge is fully due on that invoice. If the first invoice is cancelled, the next live one carries it, so it is never lost or counted twice. PIs approved before this change already have the surcharge inside their total, so they are detected and carry 0 on the invoice. Old data is not rewritten.

**Vehicle and Driver masters**: built on the existing generic master framework, so they share its list, filters, status and rights handling. A customer-owned record can be tied to one customer, and is then only accepted on that customer's dispatches. The dispatch keeps the number, name and ownership as they were at approval, so later master edits never change an old dispatch. Everything that already reads `vehicle_number` and `driver_name` keeps working.

## Decisions made

**Surcharge is on the first live Final Invoice and fully due there.** The other option was to split it across partial invoices. Splitting adds rounding risk and the owner picked the simple rule.

**The e-Way Bill is held at the gate pass, not at Approve.** Blocking Approve would deadlock, because the bill cannot be made until the dispatch is approved.

**A vehicle's name is the vehicle number.** There are no extra vehicle fields. The name is normalised and validated on the server as well as on the screen.

**Dispatch stores both codes and text.** The text columns stay as a snapshot, so views, the gate pass and the e-Way Bill needed no change.

**Mobile purchase form is unchanged.** Direct purchase and the purchase type column were built for the web screens only.

## Notes

- Migrations 321 to 325 are in this repo. Nothing in this repo applies them.
- Migration 321 overwrites the e-Way Bill limits on every company row with ₹50,000 and ₹1,00,000. Check the values after running it if a company had its own limits.
- The eight new Vehicle and Driver rights are inserted switched off. Super Admin and Admin pass without them, other roles need them turned on.
- The Vehicle and Driver masters start empty, so Approve Dispatch needs at least one vehicle and one driver first.
- The Gate Pass modal still takes a typed vehicle and driver. It matches them to the masters by name so the saved codes stay correct.

## Test plan

**Automated tests (the files below pass, plus a clean type check):**
- [x] `src/modules/inventory-purchase/direct-purchase-schema.test.ts`: a purchase needs an order or `directPurchase`, and not both.
- [x] `src/modules/dispatch/eway-bill-blockers.test.ts`: one reason per invoice that needs a bill and has none.
- [x] `src/shared/gst/unregistered-buyer.test.ts`: the e-Way Bill rule above and below the limit, and the delivery surcharge case (surcharge added once, outside GST, invoice value adds up).
- [x] `src/modules/master/product/product-gst-schema.test.ts`: HSN Code and Tax Profile rules on a product.
- [x] `src/shared/gst/line-tax-resolver.test.ts`: GST and HSN taken from the product.
- [x] `src/modules/dispatch/dispatch-validation.test.ts` and `tests/dispatch-shipment-schemas.test.ts`: approve takes `vehicleCode` and `driverCode`.
- [x] `tests/master-route-rights.test.ts`: the new master routes are rights checked.
- [x] `npx tsc --noEmit`: clean.

**Manual checks (local, in the browser):**
- [x] New Purchase with From Purchase Order and Direct, including Purchase Type in the list, view and print.
- [x] Create Gate Pass above and below the e-Way Bill limit, with and without a bill.
- [x] Add Product with HSN Code and Tax Profile, then New PI picking up GST and HSN from the product.
- [x] Admin Approval with an Express surcharge leaves the PI unchanged, and the first Final Invoice shows Delivery Surcharges in the total, due amount, detail, print and PDF.
- [x] Add, edit, view and deactivate a vehicle and a driver, with company and customer ownership, and Approve Dispatch picking them.
- [x] Approve Dispatch with a vehicle or driver tied to another customer is not offered.
