# 2026-12-04 - global-search (backend)

## Summary
Most list screens only searched a few columns, for example just the number and the party name. Searching by a date, an amount, a status or a quantity found nothing, and a few columns that look searchable on screen (like Dispatch FI Number and Work Order on pending rows, or the Products column on Indents and Purchase Orders) were missed by the SQL. This PR adds one shared search helper and moves every server side list search onto it, so each list now searches every column it shows. Search still runs on the whole result before paging, and the existing filters, tab counts, sorting and paging are untouched.

I ran every changed list against a local scratch Postgres (never the shared Neon database), with and without a search term, and searched every column by its own value on seeded rows. The tests are listed in the test plan.

## What changed

| File | Change |
|---|---|
| `src/shared/utils/global-search.util.ts` (new) | The shared helper `globalSearchCondition`. Takes the search text, the params list and the columns of a table, grouped by kind (text, date, timestamp, number, amount, label, custom). Returns one parenthesised SQL condition, or null for an empty search. |
| `src/shared/utils/global-search.util.test.ts` (new) | Unit tests for the helper (6 cases). |
| `src/modules/accounts/accounts.search.ts` (new) | Small SQL snippets shared by the accounts lists (draft/approved/cancelled words and the Tally status words). |
| `src/modules/proforma-invoice/pi-status-label.sql.ts` (new) | The PI status words (PI Approved, Pending, Closed ...) as SQL, shared by PI Status, Order Booking and the PI Tracking report. |
| `src/modules/accounts/credit-notes.service.ts`, `debit-notes.service.ts`, `vouchers.service.ts`, `ledgers.service.ts` | Search now covers date, reason, amount, status, Tally, type, ledger lines, opening and balance, source and status. |
| `src/modules/archive/archive.service.ts`, `src/modules/attendance/attendance.repository.ts` | Archive now searches Module, Deleted By and Date. Employees now search salary, joining date, App User and status. |
| `src/modules/dispatch/dispatch.repository.ts`, `dispatch-shipment.repository.ts` | Dispatch searches every column on shipped and pending rows: FI Number (including old invoices with only a number), FIR Number, Work Order, Status words, Pieces, Total Amount, Vehicle, Driver, Delivery Date and Dispatch Date (in India time). |
| `src/modules/enquiry/enquiry.repository.ts`, `src/modules/order-booking/order-booking.repository.ts` | Enquiries add Date, Status, Order No and Last Updated. Order Booking adds Enquiry Number, Order Status, Order Type, Invoice Status and Manager Approval. |
| `src/modules/proforma-invoice/proforma-invoice.repository.ts` | PI Status adds Sales Rep, Qty, A-SQM, C-SQM, Advance and Balance amounts, approval columns, Authorizations, Delivery Date and WO Status. Amounts match with commas, including Indian grouping (1,18,000). |
| `src/modules/final-invoice/final-invoice.repository.ts` | Final Invoices add Invoice Date, Status, Total, Remaining Balance, Payment Status and Approval. |
| `src/modules/fir/fir.repository.ts`, `src/modules/work-order/work-order.repository.ts` | FIR adds Date, Status, Department, Priority and Type. Work Orders add Date, Status, Products, Qty, SQM, Plan and Delivery Date. |
| `src/modules/expenses/expense.repository.ts` | Expenses add Date, Status, Payment, Type, Category, Sub-category and Amount. |
| `src/modules/inventory/inventory.repository.ts` | Stock now searches every column (status words, thickness, type, quantities, stock value, purchase total, paid, balance due, payment, lots, offcuts). Movements add Source, Qty, Date and Time. |
| `src/modules/inventory/customer-lot.repository.ts`, `src/modules/master/inventory-location/inventory-location.repository.ts` | Party Material adds Date. Locations add Type and Status. |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | Purchase adds Purchase Order Number, Returned, Paid, Additional Charges and Last Payment Date. |
| `src/modules/inventory-purchase-return/purchase-return.repository.ts`, `src/modules/inventory-qc/qc.service.ts`, `src/modules/inventory-rejected-stock/rejected-stock.service.ts`, `replacement.service.ts` | Returns, Quality Check (pending, entered, approved), Rejected Stock and Replacements search every column shown, including Reject Reason in words ("Wrong size"). |
| `src/modules/procurement/procurement.repository.ts` | Indents and Purchase Orders add dates, status, counts, quantity, area, order status, and the product name shown in the Products column. |
| `src/modules/production-plan/*`, `src/modules/sales-visit/sales-visit.repository.ts` | Sales Visits and the Daily Register add Visit Date, Order Type, Status, check in and out times, visits and km. Production Plans were already complete and are unchanged. |
| `src/modules/report/order-status/order-status-report.repository.ts`, `src/modules/report/sales-income/sales-income-report.repository.ts` | Order Status report searches about 25 columns instead of 3. Debtors, Creditors, Daily Invoice and PI Tracking add dates, amounts and status. |
| `src/modules/master/item`, `party`, `product`, `sales-rep`, `shift`, `tax-profile`, `order-charge`, `stock-option`, `sequence` | Masters search every column shown, for example item tax profile and remarks, supplier contact number and email, charge per allowance, shift times, tax rate, sales rep targets. |
| `src/modules/notifications/customer-log/customer-log.repository.ts`, `src/modules/tally/tally.books.ts`, `src/modules/tally/tally.repository.ts` | Notification customers, Day Book and Tally mapping search every column shown. |

## Why
Users type a value they see in a column and expect to find the record. Before this, only the primary columns were searched, and several columns were missed because of how the SQL was written (a status stored as a code but shown as words, a date stored in one format but shown as dd/MM/yyyy, an amount shown with commas). One shared helper means the same rules apply everywhere instead of each screen writing its own.

## How
**One helper, many lists**: each list calls `globalSearchCondition` with its own columns. The helper pushes its own bound parameters and returns one condition. The search text is only ever a bound parameter, never part of the SQL string.

**Matching rules**: text and codes match anywhere in the value. Dates match as dd/MM/yyyy and as stored (yyyy-mm-dd), and timestamps are matched in India time. Numbers and amounts match with or without the rupee sign, commas and trailing zeros. Status words are matched from the start of a word, so "paid" finds Paid and Partially Paid but not Unpaid.

**Wildcards**: a typed `%` or `_` is matched as the character itself, not as a wildcard.

**Search on the full result**: every search is part of the WHERE of the list query, so it works across pages and the tab counts and totals follow it. For the Order Status report, which builds each row from many tables, the search is applied to the finished rows so every column can be searched.

**Kept the same on purpose**: the list queries, joins, company scoping, permission checks, sorting and paging. Search is only an extra condition when a term is typed. The Purchase and Procurement searches kept their existing special cases (for example matching Paid and Unpaid from the start of the word).

## Decisions made
**Search words, not stored codes.** Where the screen shows a label (for example "Wrong size", "PI Approved", "Partly Settled"), the search matches the label as the user sees it, built in SQL from the stored value, not the raw code.

**Pending Dispatch rows get their own search.** Pending rows come from a separate query, so their FI Number, Work Order, Pieces and Status words are searched there, in the same way as shipped rows.

## Notes
- No migration was added and no schema changed. Nothing was run against the shared Neon database.
- The existing search on Charges, Work Centers, Payment Terms, Purchase Charges, Invoice Terms, Roles, Rights, Users, Glass Type, Glass Thickness, Production Plans and Attendance Users was already complete and is not changed.

## Test plan
**Automated tests (94 passing):**
- [x] `src/shared/utils/global-search.util.test.ts`: empty search adds no condition, search text stays a bound parameter, wildcards are literal, numbers match without ₹ and commas, each column kind adds its match with a valid parameter number, parameters follow the ones already in the list.
- [x] Full backend suite (`npm test`): 94 passing, 0 failing.
- [x] `npx tsc --noEmit`: no errors.

**Manual checks (local scratch Postgres, not Neon):**
- [x] All 47 changed list functions run without SQL errors, with a search term and with no search.
- [x] Seeded rows, every column searched by its own value: Dispatch (shipped and pending rows), Enquiries, Order Booking, PI Status and Final Invoices (62 searches), Procurement, Purchase, Payments, Purchase Return, Quality Check, Rejected Stock, Replacements, Stock, Movements, Party Material and Locations (128 searches), Work Orders, Production Plans, FIR, Stock statuses and grouped Movements (56 searches), Vouchers, Ledgers, Items and Locations (29 searches).
- [x] Helper matching on real rows: partial text, dd/MM/yyyy dates, amounts with ₹ and commas, status words, literal `%` and `_`, empty search (23 checks).
- [x] Checked in the browser by the developer.
