# 2026-12-29 - division-profit-numbering-bill-rules (backend)

**Companion PR**: `eyegen-tool-frontend` (`<frontend PR link>`). Run the migrations, then deploy both close together. The document sequence API changed its fields (`numberOnIssue` removed, `prefix` and `suffix` added), and an expense, a sample issue and a material indent now need a department. While only one side is live, the old screens cannot save expenses or samples, and the new Sequences page does not load.

## Summary

| Change | Before | Now |
|---|---|---|
| Division Profitability report | No way to see sales, cost and margin by division | New report API with its own right. Items, expenses, samples and purchase bill lines now say which division or department they belong to |
| Document numbering | The draft and actual numbers were fixed in code, and a draft was recognised by the text "DRAFT-" | Each series can be set up in Master Data, and a draft is recognised by a flag |
| Purchase bill and payment | A saved bill or payment could be sent again with changes. The paid amount was updated by the screen, separately from the payment | Both are final once saved. The payment is checked and the bills are updated in one step |
| Locked records | Some records could still be changed after they should be fixed | Inactive suppliers and customers cannot be edited, and a billed purchase order keeps its charges |

The type check and the permission check pass, and the bill, payment and billed order rules pass with a mocked database. Migrations 138 and 139 are applied to the local database. **Only the document sequence API was called with a real database** (a copy of the local one). The data changed by migration 138, the report figures and the numbering of real documents still need a real test. See "Test plan".

**Not included on purpose:**
- **Choosing draft or single numbering, or letting one variation use another's series, from the screen** - the API accepts both, but the frontend only edits the format and sends the current settings back.
- **Goods returned are not taken off when the server checks what is due on a bill** - the screens take them off. See "Decisions made".

## What changed

### Division Profitability (commit `b8624ac`)

| File | Change |
|---|---|
| `src/database/migrations/138_division_profitability.sql` (new) | Code, head, start date and Tally cost centre on divisions and departments. Business and centre type on divisions. Division on items and invoice lines, cost on invoice lots, department on expenses and samples. Fills in old data, see "How" |
| `src/database/seeds/admin/002_permissions.sql` | Adds `REPORTS.DIVISION_PROFIT.VIEW` |
| `src/database/seeds/tenant/011_divisions.sql`, `014_departments.sql` (new) | Codes and types for the 4 starter divisions, and 14 starter departments |
| `src/modules/reports/management/division-profit/*` (new), `src/modules/reports/reports.routes.ts` | The report and its breakdown by item and customer |
| `src/modules/master-config/item/*` | Division on items, required for Finished Good, OEM and Trading. Optional for the other types, where it can be cleared by sending `null`. New `PATCH /items/division` sets it on up to 500 items. The item list can be filtered by division |
| `src/modules/purchase/purchase-controls/purchase-controls.ts` | The new division and department fields, the list of heads, and how shared costs are split |
| `src/modules/purchase/purchase-controls/department.guard.ts` (new) | One check that a department exists, is active and has started |
| `src/modules/expense/expense-entry/*`, `src/modules/sales/sample-issue/sample-issue.ts` | Department is required |
| `src/modules/purchase/purchase-bill/purchase-bill.schema.ts`, `purchase-bill.service.ts` | Optional department on a bill line. Refused for Finished Good, OEM, Trading and Raw Material |
| `src/modules/sales/sales-invoice/*`, `src/modules/sales/challan/challan.ts` | Save each line's division and each lot's cost when the invoice is issued |
| `src/modules/purchase/goods-receipt-line/*` | Stock received on a foreign currency order is valued in INR |
| `src/modules/purchase/material-indent/material-indent.schema.ts`, `material-indent.service.ts` | Department is required. A returned indent's new quantities are checked against what its manufacturing order still needs |
| `src/modules/reports/sales/sales-analysis/*` | Can be grouped by division |

### Document numbering (staged)

| File | Change |
|---|---|
| `src/database/migrations/139_document_numbering.sql` (new) | Two setup tables, the `is_draft_number` flag on 9 documents, and two new series |
| `src/database/seeds/tenant/002_document_sequences.sql` | The same setup for new companies |
| `src/modules/master-config/document-sequence/document-numbering.registry.ts`, `.repository.ts`, `.service.ts`, `.types.ts` (all new) | Which documents can be set up, and one place that gives the draft and actual numbers |
| `src/modules/master-config/document-sequence/document-sequence.*` | New endpoints: `GET /numbering`, `GET /numbering/:documentCode/preview`, `PATCH /numbering/:documentCode/:variationCode`. `GET /numbering` returns one record for each series, marked `FINAL` or `DRAFT`, with the next number waiting for approval. The catalog also gives the document and variation names. More documents in the list, for example Pick List, Packing List and Complaint |
| `purchase-order`, `purchase-return`, `challan`, `delivery-order`, `quotation`, `sales-invoice`, `sales-note`, `sales-order`, `sales-return` (services and repositories) | Take their numbers from the new service instead of their own code |

### Purchase bills, payments and locked records (staged)

| File | Change |
|---|---|
| `src/modules/purchase/purchase-bill/purchase-bill.service.ts`, `.repository.ts`, `.routes.ts` | The bill and payment rules. Files cannot be changed on a cancelled bill or payment |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | Charges cannot change once the order has an active bill |
| `src/modules/purchase/supplier/supplier.service.ts`, `src/modules/sales/customer/customer.service.ts` | An inactive record cannot be edited. Deactivating a customer through the edit call has the same check as the status switch |
| `src/modules/sales/proforma/proforma.ts` | Edit and cancel lock the sales order first |
| `src/modules/sales/quotation/quotation.service.ts`, `sales-order.service.ts`, `delivery-order.service.ts`, `sales-invoice.service.ts` | The "can this be edited" check is moved to its own function. Same rule as before |

## Why

**Division Profitability:** the company wants to see which division makes money. The plan is in `docs/EyeGen-Division-Profitability-Plan.md`.

**Document numbering:** the draft format could not be changed, because the code looked for the text "DRAFT-". Export invoices with and without tax payment also shared one series.

**Stock cost on foreign orders:** the price was saved as if it were rupees, so the cost of those goods was wrong.

**Bills and payments:** the bill's paid amount and the payment were saved by separate requests, so a failed payment could leave a bill marked as paid.

## How

**Report figures**: Net sales are issued invoices plus approved notes, in INR before GST. Cost is the cost of the lots that were sold, saved when the invoice was issued. If a lot has no cost, the item's standard cost is used and the figure is marked as estimated. Direct expenses are approved expenses, issued samples and bill lines of the division's own departments.

**Shared costs**: the cost of departments marked as shared (Sterilisation and Quality by default) is split by sales value, output quantity or machine hours. If no division has anything to split by, the amount is shown separately and not lost.

**Past months stay fixed**: the division and cost are copied to the invoice when it is issued, so moving an item to another division later does not change old figures. The exception is a line sold while its item had no division. It takes the first one that is set.

**Old data (migration 138)**: gives the 4 starter divisions their codes and types, puts items of the Knives and Disposables categories in their division, converts the cost of lots received on foreign currency orders to INR, and fills the division and cost of invoices already issued. A lot cost that was corrected by hand is left alone.

**Numbers**: each document is set as single (one number from the start), draft (a temporary number until it is issued) or on approval (no number until then). Migration 139 copies how each document works today, so only the LUT series below changes. Documents that already have a number keep it.

**Series rules**: two series of one document cannot give the same number. A draft series never restarts, and cannot be switched off while in use. A draft format is saved with `PATCH /:id`, not together with the final series. An inactive series that is already in use can be edited. Numbers of tax documents stay within 16 characters.

**Bill payment**: the server locks the bills and checks that each one is active, belongs to the paid supplier and owes at least its share, and that the shares add up to the amount paid. The payment and the bills are saved together or not at all. The same request sent twice is accepted once.

**Refused requests**: the screens rely on these codes. Payments: `BILL_PAYMENT_EXCEEDS_DUE`, `BILL_PAYMENT_SUPPLIER_MISMATCH`, `BILL_PAYMENT_NOT_FULLY_APPLIED`. Saved bill or payment: `PURCHASE_BILL_NOT_EDITABLE`, `BILL_PAYMENT_NOT_EDITABLE`. Billed order: `PO_CHARGES_BILLED`. Inactive supplier: `SUPPLIER_INACTIVE`. Sequences: `DOC_SEQ_PREFIX_CLASH` (two series would give the same number), `DOC_SEQ_DRAFT_IN_USE` (switching off a draft series in use), `DOC_SEQ_DRAFT_PERIOD_FIXED` (a reset period on a draft series).

## Decisions made

**A billed purchase order can still be edited, but its charges cannot.** The first bill copies the order's charges and later bills leave them out, so a change would make the totals differ. Dates, terms and notes can be saved, and sending the same charges again is accepted. Cancel the bill to change them.

**The final and the draft series are separate records.** The list used to put the draft format on the final record. Now each series has its own record, and its `id` is the series code, such as `INV_EXPORT`.

**Export invoices without tax payment get their own series.** New invoices under Bond/LUT are numbered `EXL/26-27/001` instead of using the shared `EXP` series. This is a visible change, so tell the accounts team. The format can be changed.

**Invoices are always numbered as drafts first.** Single numbering is not offered for them, because a deleted draft would leave a gap in the tax series.

**A saved bill or payment is cancelled and made again, never edited.** This keeps the bill, its payment and the stock in step.

**The server checks the bill total less what is paid, without returns.** The screens already take returned goods off. This leaves a small gap if the API is called directly.

**The report has its own right.** Margins are sensitive, so seeing invoices is not enough.

**A foreign order with no exchange rate gives a stock cost of 0.** The cost is unknown, and using the foreign price as rupees would be wrong. The report lists such items.

## Bugs found while testing (already there before, not fixed here)

**1. `check:permissions` lists 9 routes without a clear permission guard.** They are in supplier, customer, payables and invoice exception. None of those route files are changed here, and some do pass a guard under another name that the script does not recognise.

**2. A purchase order that has a bill can still be cancelled.** Cancelling checks for received goods and for payments on the order, but not for an active bill. The bill would then belong to a cancelled order.

## Notes

- **Migration numbers clash with other branches.** Today's release notes mention `138_qc_inspector_no_run_delete.sql` and a 139 for NCR closing remarks (`fix-validation-errors`), and `138_proforma_advance_type.sql` (Sales work). Migrations are tracked by file name, so all of them run, but agree on numbers before merging.
- **Expect a conflict in the purchase bill code.** The `fix-validation-errors` branch also adds payment checks, and its version takes approved returns off the balance. Keep one version. Its rule on returns is the stricter one.
- **Setup, in this order:** `npm run migrate`, then `npm run root:seed` for the new right, then `npm run seed -- --all` for the starter departments of existing companies. Without any active department, expenses, samples and indents cannot be saved.
- Give `REPORTS.DIVISION_PROFIT.VIEW` to the roles that need the report.
- The item form now shows Division on every type, and an indent asks for a division before the department. Both are frontend changes only. The item API already accepted a division on every type, and an indent still saves only its department.
- OEM items are not given a division by the migration. The user sets them in the item list.
- RFQs made from an indent still carry the text "Generated from Material Indents: ..." as remarks, and suppliers see it in the PDF, email and WhatsApp message. This is old behaviour and was not changed.

## Next steps

- Decide whether an order with an active bill should be blocked from cancelling.
- Renumber the clashing migrations before the branches are merged.
- Run both migrations on a copy of real data, and check one month of the report by hand.
- Decide whether the "Generated from Material Indents" text should be sent to suppliers.

## Test plan

**Automated checks (whole working folder):**
- [x] Type check (`npx tsc --noEmit`): passed
- [x] `npm run check:permissions`: passed, all 259 codes in use are in the catalogue. The 9 routes it lists are noted above
- [ ] Unit or integration tests - none were added

**Rule checks with a mocked database (scripts are not in the repo):**
- [x] Bills and payments: every refusal leaves the bills unchanged, the same payment sent twice is saved once, a saved bill or payment cannot be changed, and files are locked on cancelled ones
- [x] Billed purchase order, 8 checks: a changed, added or removed charge is refused and nothing is saved, the other fields are saved

**API checks on a copy of the local database (scripts are not in the repo):**
- [x] Sequence list: every record has its own `id`, and final and draft series are separate
- [x] Draft series: one in use cannot be switched off, an unused one can, its format is saved on its own, and a new one with a reset period is refused
- [x] Rules: a prefix clash is refused, draft numbering without an active draft series is refused, and an inactive series can be edited
- [x] Next number: a request shows on the list, the person who asked cannot approve it (403), and the Director can

**Manual checks:**
- [ ] Migrations 138 and 139 on a copy of real company data, with the changed data checked, and running them twice
- [ ] Report: one month with sales, a return, a foreign invoice and shared costs, compared with a manual calculation
- [ ] Numbering: change a draft format, then create and issue each of the 9 documents
- [ ] Item division: set and clear it on a Raw Material, and clearing it on a Finished Good is refused
- [ ] Export invoice without tax payment: gets an `EXL` number
- [ ] Bill payment on a real database: pay part, pay too much, pay another supplier's bill, send the same payment twice
- [ ] Purchase order with a bill: changing the charges is refused, the other fields can be saved
- [ ] Inactive supplier and customer: editing is refused
