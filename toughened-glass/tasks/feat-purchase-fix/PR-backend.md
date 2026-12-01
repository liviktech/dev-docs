# 2026-12-01 - item-unification-and-invoice-payment-fix (backend)

## Summary
This PR removes the `FINISHED_GOOD` and `RAW_MATERIAL` separation from `master.item`, exposes washing stage remarks and production plan shift names to the frontend, updates purchase autofill to return tax profile details from previous purchases without falling back to `master.item`, and fixes a 500 error when recording a Final Invoice payment. Migration `214_remove_item_type_separation.sql` was run against the database, and the TypeScript build and GST unit tests pass.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/214_remove_item_type_separation.sql` (new) | Drops `item_type` check constraints, remaps or clears foreign keys pointing to `RAW_MATERIAL` items, deletes the 51 `RAW_MATERIAL` rows, sets `is_sales = TRUE` and `is_purchase = TRUE` on remaining items, and recreates `uq_item_combination` without `item_type`. |
| `src/modules/final-invoice/final-invoice.repository.ts` | Adds `LEFT JOIN`s for `invoice.proforma_invoice pi` and `invoice.proforma_invoice_payment_term adv` in `insertFinalInvoicePaymentInTx` so `REMAINING_SQL` resolves without a missing FROM-clause error. |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | Selects `i.tax_profile_code` and `i.tax_percent` in `findPreviousPurchaseLine`. |
| `src/modules/inventory-purchase/inventory-purchase.service.ts` | Returns `taxProfileCode` and `taxPercent` in `getPreviousPurchaseLine`, and stops falling back to `master.item` for `hsnCode` and `taxProfileCode` in `resolveItems`. |
| `src/modules/master/item/item.repository.ts` | Removes `item_type` from `findItemByCombination` and removes the `RAW_MATERIAL` and `is_purchase` filters from `findActiveRawPurchaseItems`. |
| `src/modules/master/item/item.schema.ts` | Makes `itemType` optional with a default of `"FINISHED_GOOD"` on `createItemSchema`. |
| `src/modules/master/item/item.service.ts` | Sets `isSales` and `isPurchase` to `true` for all items and requires `hsnCode` and `taxProfileCode` on every active item. |
| `src/modules/production-plan/production-plan.types.ts` | Adds `shift_names` to `ProductionPlanListRow` and `shiftNames` to `ProductionPlanListItemDto`. |
| `src/modules/production-plan/production-plan.repository.ts` | Aggregates distinct shift names from `production.production_plan_line` and `master.shift` in `listPlans`. |
| `src/modules/production-plan/production-plan.service.ts` | Maps `shiftNames` in `toListItem`. |
| `src/modules/production-plan/production-plan-approve-request.repository.ts` | Aggregates `shift_names` onto `PlanApproveRequestRow` from `production_plan_line` and `master.shift`. |
| `src/modules/production-scan/production-scan.types.ts` | Adds `washing` to `ScanStageConfig` and `{ kind: "WASHING"; remark?: string }` to `ScanStageDetail`. |
| `src/modules/production-scan/production-scan.repository.ts` | Queries `sales.order_booking_item_washing_detail` (`remark`) inside `findStageConfig`. |
| `src/modules/production-scan/production-scan.service.ts` | Maps `case "WASH"` in `stageDetailFor` to `{ kind: "WASHING", remark }`. |
| `src/modules/superadmin/superadmin.repository.ts` | Removes `RAW_MATERIAL` and `FINISHED_GOOD` special-casing when cloning company items. |
| `src/modules/work-order/work-order-inventory.service.ts` | Matches `master.item` directly by glass type, colour, and thickness instead of joining `RAW_MATERIAL` to `FINISHED_GOOD`. |
| `src/shared/gst/gst-invoice-source.repository.ts` | Removes `item_type = 'FINISHED_GOOD' AND is_sales` from fallback HSN lookup. |

## Why
Hidden `RAW_MATERIAL` items without HSN codes (such as `ITM-16`) were blocking per-item GST calculation on Proforma Invoices even when a valid item existed for that glass type, thickness, and colour combo. Purchases needed to autofill HSN, supplier product code, and tax profile or tax amount strictly from previous purchases rather than `master.item`. Operators also needed washing stage remarks in production scan, shift names in Production Plan Approve Requests, and a fix for a 500 error when recording Final Invoice payments.

## How
**Unified `master.item` table**: Migration `214_remove_item_type_separation.sql` remaps or nulls foreign key references from `master.product`, `inventory.inventory_purchase_item`, `inventory.indent_request_item`, and `inventory.purchase_request_item` before deleting all `RAW_MATERIAL` rows and enforcing uniqueness on `(company_id, LOWER(product_name), glass_type_code, color_code, thickness_mm)`.

**Previous-purchase-only tax and HSN**: `getPreviousPurchaseLine` now returns `taxProfileCode` and `taxPercent` alongside `hsnCode`, `supplierItemCode`, and `taxAmount`, while `resolveItems` keeps only what the purchase line itself supplies.

**Final Invoice payment lock query**: `insertFinalInvoicePaymentInTx` selects `REMAINING_SQL`, which references `pi` and `adv` via `ADVANCE_SHARE_SQL`. Adding `LEFT JOIN`s for `invoice.proforma_invoice pi` and `invoice.proforma_invoice_payment_term adv` while keeping `FOR UPDATE OF fi` resolves the missing FROM-clause error without locking the joined tables.

**Washing remarks and plan shifts**: `findStageConfig` reads `order_booking_item_washing_detail` for `WASH` stages, and both `listPlans` and `production-plan-approve-request` aggregate `shift_names` from `production_plan_line` joined with `master.shift`.

## Test plan
**Automated tests (6 passing):**
- [x] `src/shared/gst/line-tax-resolver.test.ts` and `src/shared/gst/line-tax.test.ts`: 6/6 tests passed via `node --import tsx --test src/shared/gst/*.test.ts`.
- [x] TypeScript build (`npm run build` / `tsc`): passed with exit code 0.

**Manual checks (local):**
- [x] Ran `npm run migrate` against Neon DB: `214_remove_item_type_separation.sql` applied cleanly and removed all 51 `RAW_MATERIAL` rows, leaving 166 unified items.
- [ ] Record Payment on Final Invoice in browser: not re-tested via UI after the `insertFinalInvoicePaymentInTx` fix; verified SQL joins match `LIST_BASE_FROM`.
