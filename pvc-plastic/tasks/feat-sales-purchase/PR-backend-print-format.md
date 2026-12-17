# 2026-12-16 - purchase-sales-print-format (backend)

## Summary
The RFQ, Purchase Order, Sales Order, and Sales Invoice detail endpoints were missing a few master item and linked-order fields needed by the new print sheets (HSN/SAC and item classification on RFQs, item type/category/grade on POs, item descriptions on Sales Orders and Sales Invoices, and `bankName` on Sales Invoices). This PR adds those read-only columns to the existing detail queries with no schema or migration changes. `npx tsc --noEmit` passes after the final edit; live HTTP calls were not run in this session.

## What changed

| File | Change |
|---|---|
| `src/modules/purchase/rfq/rfq.service.ts` | Added `hsnSac`, `itemType`, `categoryName`, and `polymerGrade` to `linesRes` and `taxInclusive` to `quotesRes` in both `getRfqDetailWithClient` and `getRfqDetail`. |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | Added `itemType`, `categoryName`, and `polymerGrade` to `linesRes` in `getPurchaseOrderDetailWithClient`. |
| `src/modules/sales/sales-order/sales-order.service.ts` | Added `itemDescription` (`i.description`) to `linesRes` in `getSalesOrderDetailWithClient`. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Added `bankName` (from linked `sales.sales_order`) and `itemDescription` (`i.description`) to `getSalesInvoiceDetailWithClient`. |

## Why
The new Purchase and Sales print templates display item classifications (such as `Raw Material`), item descriptions, HSN/SAC codes, and company bank account details without making extra round-trips to master item or sales order endpoints.

## How
**Non-breaking query projection additions**: Each service already joins `master.item` (`i`) and, in `sales-invoice.service.ts`, `sales.sales_order` (`so`), so selecting the extra columns adds no extra joins or migrations and preserves all existing response fields.

## Test plan
**Automated tests (`npx tsc --noEmit` passing after final edit):**
- [x] `npx tsc --noEmit` (`pvc-plastic-backend`): passed with exit code 0.
- [ ] Unit/integration tests: none added for the extra projected fields.

**Manual checks (local):**
- [ ] Fetch RFQ, Purchase Order, Sales Order, and Sales Invoice detail payloads from a running backend and confirm `hsnSac`, `itemType`, `categoryName`, `itemDescription`, and `bankName` populate as expected - not run against a live database in this session.
