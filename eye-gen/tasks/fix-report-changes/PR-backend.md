# 2026-12-30 - report-grouping-columns-hsn (backend)

## Summary

This PR updates the eye-gen backend for four reporting changes: grouping on the Sales Register (`none`, `customer`, `invoice`), a Product-wise view on Stock By Item / Lot / Location (`groupBy=item`), user-saved column preferences plus optional master details across reports, and a new HSN Summary (GSTR-1 Table 12) report that also stores `hsn_sac` on invoice lines when invoices are saved.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/140_report_column_settings.sql` (new) | Creates `core.report_column_setting` with row-level security to store each user's chosen column IDs and order per report |
| `src/database/migrations/141_invoice_line_hsn.sql` (new) | Adds `hsn_sac` to `sales.sales_invoice_line` and backfills existing lines from `master.item` |
| `src/modules/reports/column-settings/*` (new) | Adds `GET`, `PUT`, and `DELETE /reports/column-settings/:reportKey` so users can load, save, and reset their column preferences |
| `src/modules/reports/gst/hsn-summary/*` (new) | Adds `GET /reports/gst/hsn-summary` (guarded by `SALES.INVOICE.VIEW`) for GSTR-1 Table 12 HSN/SAC totals across issued invoices, charges, approved credit notes, and debit notes in INR |
| `src/modules/reports/shared/master-details.ts` (new) | Adds `attachMasterDetails` to attach `details.item`, `details.customer`, and `details.supplier` onto report rows in one query per kind per page |
| `src/modules/reports/reports.routes.ts` | Mounts `/column-settings` and `/gst/hsn-summary` under `/reports` |
| `src/modules/sales/sales-invoice/sales-invoice.repository.ts` | Updates `insertInvoiceLines` to copy `hsn_sac` from `master.item` into `sales.sales_invoice_line` when saving an invoice |
| `src/modules/reports/sales/sales-register/sales-register.schema.ts`, `types.ts`, `repository.ts`, `service.ts` | Adds `groupBy` (`none`, `customer`, `invoice`), search by item name and customer code, per-UOM `quantities`, grouped response shapes, and `chargesGst` in totals |
| `src/modules/reports/inventory/stock-position/stock-position.schema.ts`, `types.ts`, `repository.ts`, `service.ts` | Adds `groupBy` (`lot`, `item`) with product-level paging, product status counts, and `lots` plus master `details` attached per product |
| `src/modules/reports/sales/backorders/backorders.repository.ts`, `service.ts`, `types.ts` | Exposes additional item, customer, and order fields on `BackorderRow` for optional columns |
| `src/modules/reports/payables/payables.service.ts` and 33 other report `*.service.ts` files | Calls `attachMasterDetails` on returned report rows so optional master columns are available across reports |

## Why

Reports needed flexible grouping on Sales Register and Stock Position, a way for users to choose and reorder report columns with optional master fields without adding per-report joins everywhere, and an HSN-wise sales tax summary for GST filing.

## How

**Sales Register grouping**: `groupBy` (`none`, `customer`, or `invoice`) controls both the response shape (`SalesRegisterFlatLine`, `SalesRegisterCustomer`, or `SalesRegisterInvoice`) and what `pagination.total` counts. Whole-filter totals continue to be computed in INR across all matching invoices, with `chargesGst` included.

**Stock Position product-wise view**: When `groupBy=item`, `listStockPositionByItem` pages by distinct items first, then fetches matching lot rows for those items so a product is never split across pages. Product-level available quantity counts only released, unexpired stock.

**User column settings and master details**: `core.report_column_setting` stores `(tenant_id, user_id, report_key, column_ids)`. Report services stay focused on their core queries and call `attachMasterDetails`, which inspects `itemCode`, `customerCode`, and `supplierCode` on the current page of rows and attaches `details` from the current master tables.

**HSN Summary and invoice line snapshot**: `insertInvoiceLines` copies `hsn_sac` from `master.item` so future item master edits do not shift historical HSN reporting. `summariseByHsn` groups invoice lines, invoice charges, approved credit notes, and debit notes by B2B/B2C category, HSN/SAC, UQC, and GST rate in INR, flagging missing or short HSN codes and documents missing an exchange rate.

## Decisions made

**Column settings endpoints do not require a separate report permission.** They only read and write the signed-in user's own `column_ids` preference for a `reportKey`, while report data endpoints keep their existing permission checks.

**HSN Summary uses `SALES.INVOICE.VIEW`.** Guarded with the same permission as Sales Register until dedicated report permissions are introduced.

**Master details are read from current master records.** `attachMasterDetails` reads current `master.item`, `crm.customer`, and `purchase.supplier` rows rather than adding historical snapshots to every report table.

## Notes

- `attachMasterDetails` was added to 34 report service files (`payables.service.ts` plus 33 single-service report files across dispatch, inventory, management, notes, purchase, quality, receivables, sales, and traceability).

## Test plan

**Automated tests:**
- [x] TypeScript type check (`tsc -p tsconfig.json --noEmit`): passes with exit code 0 on the current changes.

**Manual checks (local):**
- [x] Sales Register grouping, Stock Position product-wise totals and paging, report column rendering, and HSN Summary taxable value and tax matching against Sales Register were checked against dev database rows.
- [ ] Foreign-currency invoices and approved credit/debit notes in HSN Summary - dev database had no real foreign-currency invoice or approved notes; credit/debit note handling was checked with sample lines.
- [ ] Saving an invoice with the new `hsn_sac` column - not run against a live database in this check.
