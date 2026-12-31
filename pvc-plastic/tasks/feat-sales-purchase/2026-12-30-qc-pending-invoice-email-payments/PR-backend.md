# 2026-12-30 - qc-pending-invoice-email-payments (backend)

**Companion PR**: `pvc-plastic-frontend` - `<frontend PR link>` (QC pending tab, send invoice dialog, paying bills and purchase orders together, and other screen fixes). Merge the backend first and the frontend right after. The new frontend asks for a `QC_PENDING` list that the old backend refuses. In between, "Mark Sent" on the old frontend fails, because sending an invoice now needs the PDF.

## Summary
A work order stayed In progress, and kept its extrusion line busy, until QC had moved everything to stock, even when all the pipes were already made. Now a work order whose full quantity is made and submitted shows as QC pending, and its line is free for the next work order. If only part of the quantity is made (30 of 50 pipes), it stays In progress. This PR also emails the tax invoice PDF to the customer instead of only marking it as sent, lets one payment cover purchase bills and unbilled purchase orders together, gives customer approved quotations their own filter, and returns the production batch numbers for invoice lines. Type check passes for the full set of changes. Nothing was checked against a running server or database for this document.

**Stopping a shift entry from being reopened when its line is already on another work order is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### QC pending work orders
| File | Change |
|---|---|
| `src/modules/production/work-order-sources.ts` | New `woAwaitingQcSql` (is only QC left on this work order) and `woStatusSql` (status to show). The rule lives here once and is used everywhere below. |
| `src/modules/production/work-order.service.ts` | List and detail return `QC_PENDING`. The In progress and QC pending filters do not overlap. The "line is already running" check ignores QC pending work orders. Adding a downtime to a QC pending work order is refused. |
| `src/modules/production/shift-entry.service.ts` | Adding a shift entry to a QC pending work order is refused with `WORK_ORDER_QC_PENDING`. |
| `src/modules/production/production.validation.ts` | The list accepts `status=QC_PENDING`. |
| `src/modules/production/work-order-charts.service.ts`, `production.service.ts`, `batch.service.ts` | The status chart, QC screen and batch detail use the new status. |
| `src/modules/dashboard/dashboard.service.ts` | Recent work orders use the new status. The in progress count leaves out QC pending ones. |
| `src/modules/items/item/item-activity.service.ts`, `src/modules/sales/dispatch/driver.service.ts`, `src/modules/reports/definitions/production.reports.ts` | Item work orders, driver work orders and the work order report use the new status. |

### Invoice email
| File | Change |
|---|---|
| `src/modules/sales/sales-invoice/invoice-email.ts` (new) | Emails the invoice PDF, logs the attempt, then marks the invoice as sent. |
| `src/modules/sales/sales-invoice/sales-invoice.routes.ts` | `POST /:id/send` now needs `pdf` (base64) and takes an optional `email`. New `GET /:id/email-log`. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Invoice detail returns `hasEinvoice`. |
| `src/shared/utils/mailer.ts` | `sendMail` accepts attachments. |
| `src/shared/utils/document-email-log.ts` | New `SALES_INVOICE` document type. |

### Payments, quotations, invoice lines and dispatch
| File | Change |
|---|---|
| `src/shared/finance/unbilled-orders.ts` (new) | Works out how much of each purchase order is not on a bill yet. |
| `src/shared/finance/unbilled-orders.test.ts` (new) | 6 unit tests for it. |
| `src/shared/finance/party-settlement.ts` | A payment can include `orderAllocations` (purchase side only). The pending list shows only the unbilled balance of an order, and returns `billsOutstanding` and `ordersOutstanding`. The total now adds both. An advance is limited to the unbilled balance. |
| `src/modules/sales/quotation/quotation.service.ts` | Customer approved quotations have their own `ACCEPTED` count and no longer show under Sent. |
| `src/modules/sales/sales-invoice/invoice-pieces.ts` | Returns `batchNumbers` for each line billed from a work order. |
| `src/modules/sales/dispatch/dispatch.routes.ts`, `dispatch.service.ts` | `GET /eligible-invoices` takes an optional `invoiceId`. |

## Why
Once the last pipe is made the machine is free, but the next work order could not be approved on it until QC finished. For invoices, "Mark Sent" only recorded a date and the customer got nothing from the system. For payments, bills and purchase orders had to be paid one kind at a time, and an order that was partly billed still offered its full balance as an advance, so the same money could be asked for twice.

## How
**QC pending is worked out, not stored**: The table still holds `IN_PROGRESS`. A work order is QC pending when all ordered pieces and metres are made, there is no draft shift entry, there is no open downtime, and at least one entry is not in stock yet. Existing work orders move to the right tab by themselves.
**Completing a work order is unchanged**: It still becomes Completed when the last batch is moved to stock.
**Invoice PDF**: The app draws the PDF, so the customer gets the same document the user previews. The server checks that it is a PDF and that the invoice is issued. If the mail fails, the failure is logged and the invoice stays unsent. A sent invoice can be sent again.
**Unbilled part of an order**: It is based on quantities, not amounts, so a bill with a different price or round off still closes its order. A closed order only expects a bill for what was received.
**Batch numbers on pipes**: Pipes have no tag, so the oldest batches are taken as billed first. Coils use their own batch.

## Decisions made
**No new stored status.** A stored `QC_PENDING` would need a migration, a backfill and a change in every step that moves a work order. The cost of working it out is that the same rule exists in SQL here and in `checkFinishable`, so the two must be kept in step. Both have a comment saying so.
**A shift entry can be reopened while its line is on another work order.** This lets a typing mistake be fixed without waiting for the other work order to finish. Until the entry is submitted again, two work orders can be In progress on the same line.
**An open downtime keeps the work order In progress**, so the user can still end it.
**A work order that is short in metres stays In progress**, even if the piece count is reached. This is the same rule used for Completed.

## Notes
- No migration and no new environment variables.
- Invoice email uses the existing SMTP settings. Without them, a server running with `NODE_ENV=production` returns an error, and a development server only prints the message to its log.
- The request size limit is 10 MB, and base64 makes the PDF about a third larger.
- `POST /advance` still works, but the new frontend no longer uses it.

## Test plan
**Automated tests (type check passing, unit tests not run for this document):**
- [x] `npx tsc --noEmit`: clean
- [ ] `src/shared/finance/unbilled-orders.test.ts`: 6 cases (no bill, fully billed, partly billed, one bill for two orders, extra quantity across orders, closed order). Not run for this document
- [ ] QC pending, invoice email and combined payments: no automated tests yet

**Manual checks (not done yet):**
- [ ] Work order of 50 pipes with 30 submitted: stays In progress, and its line is refused for another work order
- [ ] Submit the other 20: moves to QC pending, and another work order can be approved on the same line
- [ ] Add a shift entry or downtime to a QC pending work order through the API: refused with `WORK_ORDER_QC_PENDING`
- [ ] Reopen one of its entries: goes back to In progress. Submit it again: back to QC pending
- [ ] Move all batches to stock: becomes Completed
- [ ] Full quantity made with a draft entry or an open downtime: stays In progress
- [ ] Dashboard, status chart, batch detail, item and driver pages and the work order report load and show QC pending
- [ ] Send an issued invoice: the mail arrives with the PDF, the email log has a row and the invoice is marked sent. A failed mail is logged and leaves it unsent
- [ ] Pay one bill and one unbilled purchase order together: both balances go down
- [ ] Partly billed purchase order: an advance above the unbilled balance is refused
