# 2026-12-12 - reports-module (backend)

## Summary

The Reports module only had a handful of sales and dispatch reports. This PR adds 34 more, across inventory, dispatch, receivables, payables, sales, quality, traceability, GST, notes and management, plus the data fields some of them were missing. Existing report endpoints keep their URLs. I checked the newest reports with read-only calls to the services against the development database. I did not call them over HTTP, and I did not re-check the older reports in this pass.

**Gross Margin, Division Profitability, Sales vs Target, GSTR-3B Summary and Customer-owned Stock are not included on purpose** - see "Next steps" below. They need data the system does not record yet. This was a choice, not a miss.

## What changed

All paths are under `src/`.

| File | Change |
|---|---|
| `modules/reports/inventory/` (new) | Stock Position, Near Expiry, Expired And Quarantine Stock, Stock Ledger, Stock Ageing, Reorder Alert, Quarantine Ageing |
| `modules/reports/dispatch/` (new folders) | Dispatch Register, Courier Reconciliation, Freight Recovery, Pending POD |
| `modules/reports/receivables/` (new) | Outstanding, Ageing, Credit Utilisation, DSO, Receipts Register, and the shared open invoice query |
| `modules/reports/payables/` (new) | Ageing, MSME Due, Payment Schedule, Vendor Ledger, TDS Register |
| `modules/reports/sales/` (new folders) | Price Variance, Quotation Conversion, Sales Analysis |
| `modules/reports/quality/` (new) | Returns Register, Credit Notes By Reason, Complaint Register |
| `modules/reports/traceability/` (new folders) | Distribution Record, Sample Register, Mock Recall |
| `modules/reports/gst/einvoice-register/` (new) | E-invoice Register |
| `modules/reports/notes/credit-note-deadline/` (new) | Invoices still open for a credit note before the 30 November cut off |
| `modules/reports/management/` (new) | Daily Dashboard, Price History |
| `modules/reports/sales/otif/otif.repository.ts` and the other existing report files | Delivery performance now reads the invoice based dispatch flow |
| `modules/reports/reports.routes.ts` | Mounts the new report routers |
| `modules/sales/complaint/`, `courier-bill/`, `recall-drill/` (new) | Entry screens' APIs for customer complaints, the courier's monthly bill and mock recall drills, which three reports read |
| `modules/sales/sales.routes.ts` | Mounts those three routers |
| `modules/sales/sales-note/sales-note.ts`, `sales-note.reason-codes.ts` (new) | Credit notes now need a reason code. Sales returns record who made the QA decision and when |
| `modules/purchase/supplier/` | New `msmeAgreedDays` and `tdsSection` fields |
| `modules/purchase/purchase-bill/` | New `tdsSection` field |
| `modules/master-config/item/item-view.config.ts` | New `minSalePrice` field in the item sales view |
| `database/migrations/097_sales_note_reason_code.sql` (new) | `reason_code` on sales notes |
| `database/migrations/098_report_fields_and_registers.sql` (new) | QA decision stamp, minimum price, courier bill, complaint and recall drill tables, two document sequences |
| `database/migrations/100_payables_report_fields.sql` (new) | Supplier agreed payment days and TDS section, purchase bill TDS section |
| `database/migrations/101_einvoice_sales_note.sql` (new) | Lets an e-invoice record point to a credit or debit note instead of an invoice |
| `database/seeds/tenant/002_document_sequences.sql` | Complaint and recall drill numbering for new companies |

## Why

The report list asked for by the business was mostly missing. Most reports only needed queries over data already recorded. The real work was the few that needed new fields or new records (complaints, courier bills, recall drills, TDS and MSME details).

## How

**Same module shape everywhere**: each report has routes, controller, service, repository, schema and types. All are read only, and lists are paginated with a maximum page size of 100.

**Tenant filter in every query**: each query filters by tenant itself and does not rely on row level security.

**Permissions**: each report is guarded by the view right of the module its data comes from. Separate report rights do not exist yet.

**Totals over the whole filter**: summary figures count every matching row, not only the page shown.

**Amounts in INR**: foreign currency documents are converted with their exchange rate, and left out when there is none.

**Cancelled purchase bills**: the payables reports exclude them through `to_jsonb(alias)->>'status'`, so they work whether or not the bill cancel columns exist in that database.

## Decisions made

**Credit notes now require a reason code.** This changes the API: a create call for a credit note without `reasonCode` is rejected. Debit notes are not affected. Without it, the reason based report could not be trusted. Old notes keep a blank code.

**Price History works out the previous rate over all history.** The date filter is applied afterwards, so a short date range still shows what a rate changed from.

**Daily Dashboard uses one right (`SALES.INVOICE.VIEW`).** It shows orders, dispatches and collections too. I did not filter section by section the way the home dashboard does.

**Overdue on the Daily Dashboard is always as of today.** Past balances are not stored.

**Profit centre on the item master was tried and removed.** It was only needed for Division Profitability, which is not being built.

## Bugs found while testing (already there before, not fixed here)

**1. Row level security did not limit the test connection.** A query run inside a tenant transaction still returned rows of both companies. This affects anything that relies on row level security alone. The new reports filter by tenant explicitly.

## Notes

- The branch also contains merged work from `feat/new-order-flow` (migrations 092 to 096 and the new sales and purchase flow). That work is not described here.
- Migrations 097, 098, 100 and 101 of this branch show as applied on the development database.
- That database also has migrations from other branches with the same numbers (`097_hsn_master`, `098_item_label_content`, `100_purchase_order_cancel_reason`, `101_division`). The runner tracks full file names, so they do not collide, but the numbering is worth tidying at merge time.
- `check:permissions` lists the five payables routes as unguarded. This is a false alarm: they are guarded through a shared `VIEW` constant that the script cannot read.

## Next steps

- Add the missing data for Gross Margin, Division Profitability, Sales vs Target, GSTR-3B Summary and Customer-owned Stock, if they are still wanted.
- Add `REPORTS.*` rights so reports do not borrow other modules' view rights.
- Call the new endpoints over HTTP with a normal user to confirm the permission checks.

## Test plan

**Automated tests (none exist, this repo has no test script):**
- [x] `npx tsc --noEmit -p .`: passes
- [x] `npm run check:permissions`: all 234 codes in use are in the catalogue. Five payables routes are listed, see "Notes"

**Manual checks (local):**
- [x] Payables reports called read only: the ageing total matched the payment schedule total, and the ledger difference was explained by debit notes
- [x] Distribution Record and Quarantine Ageing called read only: both returned rows for a company with data and nothing for a company without
- [x] E-invoice Register called read only before migration 101 was applied, with the note link replaced by NULL: invoice rows came back
- [x] Price History and Daily Dashboard called read only: rates, previous rates, day and month totals and overdue came back for two companies
- [ ] E-invoice Register credit and debit note rows - there was no approved note in the data
- [ ] MSME Due with rows - no matching bill in the data
- [ ] The other new reports and the complaint, courier bill and recall drill APIs - not checked in this pass
- [ ] Calls over HTTP with a logged in user - not done
