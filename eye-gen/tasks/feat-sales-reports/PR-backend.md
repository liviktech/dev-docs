# 2026-12-11 - sales-reports (backend)

## Summary

There was no Reports module in the backend, so the client's Sales report list (Sales Register, Open / Pending Orders, Backorders, OTIF) had nothing to read from. This PR adds a read-only `/reports/sales/...` API with four reports, each built from the real sales, invoice, stock and manufacturing tables with live queries (nothing is stored or cached). It also makes Expected Delivery Date mandatory on a sales order, because OTIF judges every dispatch against that date. Orders with no date still work and simply show as "Not Rated". All four reports and the new required-date rule were tested in the browser.

**Roles and rights for the reports are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/api/route-mapper.ts` | Mounts the new reports router at `/reports`. |
| `src/modules/reports/reports.routes.ts` (new) | One router with `authenticate`, mounting `/sales/sales-register`, `/sales/open-sales-orders`, `/sales/backorders` and `/sales/otif`. |
| `src/modules/reports/sales/sales-register/*` (new) | Six-file module. One row per invoice line (issued invoices only) with the CGST / SGST / IGST split, charges, TCS, round-off, e-invoice number, and INR totals. |
| `src/modules/reports/sales/open-sales-orders/*` (new) | Six-file module. One row per line of a confirmed or partly fulfilled order that still has quantity to send. Shows allocated, picked, invoiced and dispatched quantity, due date, days overdue and pending value. Shown in the app as "Orders To Ship". |
| `src/modules/reports/sales/backorders/*` (new) | Six-file module. Lines where pending quantity is more than the stock allocated to them (backorder qty = pending minus allocated), plus the open manufacturing orders linked to the line (numbers, most advanced status, planned qty, planned end date, priority). |
| `src/modules/reports/sales/otif/*` (new) | Six-file module. Each line is judged against the order's Expected Delivery Date and its dispatch dates. Returns result, in full, on time, days late, plus a summary with OTIF %, On Time % and In Full % over all matching lines (not only the page). |
| `src/modules/sales/sales-order/sales-order.service.ts` | New `assertDeliveryDateSet`. Creating a direct sales order without Expected Delivery Date is refused (`EXPECTED_DELIVERY_REQUIRED`), and so is confirming a draft that has none. |

## Why

The client sent a Sales reports requirement table. Four of the nine reports can be built honestly from data the app already holds, so they were done first. Sales by Territory, Price Variance and similar ones need data the app does not capture yet, so they are left for later. The easy part was the listing queries. The real work was getting the numbers right: tax-inclusive line maths, the GST split, counting each invoice once for totals, and matching invoiced quantity to order lines.

## How

**Read-only and tenant safe**: every query filters on `tenant_id` explicitly and runs inside `withTenantTransaction`. The explicit filter matters because the database role used in development bypasses row level security, so relying on RLS alone would mix tenants.

**Same shape as the other modules**: routes, controller, service, repository, schema and types per report. Lists use the shared pagination and the shared date range filter on the order date (or invoice date for the register).

**Sales Register**: invoice lines are tax-inclusive, so net is worked out as amount * 100 / (100 + tax). Intra-state supply is split into CGST and SGST (odd paisa goes to SGST), inter-state and export go to IGST. The company state comes from the GSTIN, then the state name. Totals count each invoice once, in INR.

**Open orders**: pending is ordered plus free minus shipped. Allocated comes from `sales_order_allocation` (status ALLOCATED), picked from picked pick lists, invoiced from issued invoices matched on order and item (invoice lines have no order line link).

**Backorders**: pending minus allocated must be above zero. Manufacturing orders are matched on `manufacturing_order.sales_order_line_id`. Only draft, confirmed and in progress ones are shown, because done and cancelled ones add no stock to come.

**OTIF**: In full means shipped reached the ordered quantity. On time means the last dispatch (the one that completed the line) was on or before the promised date, using the dispatched delivery orders and IST calendar dates. Results are On Time In Full, Late, Overdue (still short after the date), In Progress (still short, date not reached) and Not Rated (no promised date). Percentages use only judged lines (On Time In Full, Late, Overdue). The summary is computed in SQL over every matching line.

**Confirmed orders are already locked**: only a draft sales order can be edited today, so the promised date cannot be changed after confirmation. No extra lock was needed.

## Decisions made

**Roles and rights are skipped for now.** There are no `REPORTS.*` permissions yet. Each report is guarded by an existing right (`SALES.INVOICE.VIEW` for the Sales Register, `SALES.SO.VIEW` for the others), with a `TODO(reports permissions)` comment on each route. The developer will add proper rights later.

**Sales Register shows issued invoices only, with a CGST / SGST / IGST split.** Draft and cancelled invoices are not shown, and tax is not shown as one lump.

**Backorder means pending minus allocated.** The other option was pending minus free stock, which is more exact but depends on how well allocations are used. Allocation was picked because it is simple to explain and matches how the app reserves stock.

**Expected Delivery Date is required on direct orders and before confirming, not on quotation conversion.** A draft made from a quotation with no date can still be created. The user then adds the date in Edit, and confirm is blocked until it is set. This keeps the quotation flow from breaking.

**Orders with no promised date are Not Rated, not On Time.** They stay out of the percentages. Older orders without a date are left as they are.

**OTIF is judged per order line, not per order.** A late item then cannot hide an on-time one. A line shipped in several parts is judged on its last dispatch.

## Notes

- Sales order delivery dates are optional on older orders. Today 9 of 17 non-draft orders across three tenants had none, so they show as Not Rated in OTIF.
- Only 2 of 22 manufacturing orders in the dev data are linked to a sales order line, and those two are Done and Cancelled, so the production columns of Backorders show "No production linked" on today's data. The join itself was checked against the schema and the live data, but it has not seen an open linked manufacturing order yet.
- No schema changes and no migrations. Nothing to run after pulling.

## Next steps

- Add `REPORTS.*` rights to `seeds/admin/002_permissions.sql` and swap the guards on the four report routes.
- Add Swagger entries for the four report endpoints.
- Build the remaining Sales reports: Quotation Conversion, Sales by Customer / Product / Territory, Price Variance.

## Test plan

**Automated tests (none in this repo):**
- [x] `npx tsc --noEmit`: clean.

**Manual checks (local):**
- [x] Sales Register, Orders To Ship, Backorders and OTIF all open from the sidebar and load, filter by date and search, and export, tested in the browser.
- [x] Sales order form: Expected Delivery is marked required and saving without it is refused, tested in the browser.
- [x] Ran each report service against the dev Neon database for tenants EYE-001, EYE-004 and DEV-001 with read-only queries. The per-tenant Sales Register count matched the invoice table (23 for EYE-001), and Backorders, Open orders and OTIF rows matched the order and delivery data. For example OTIF on EYE-001 gave 18 lines, 8 judged, 1 on time in full (12.5%).
