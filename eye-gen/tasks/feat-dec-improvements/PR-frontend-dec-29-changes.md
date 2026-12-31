# 2026-12-29 - division-profit-numbering-edit-access (frontend)

**Companion PR**: `eyegen-tool-backend` (`<backend PR link>`). Run its migrations and deploy it first, then deploy this close after. The new Sequences page, the number shown on new documents and the Division Profitability report all need the new backend. The old screens cannot save an expense or a sample on it, because a department is now required.

## Summary

| Change | Before | Now |
|---|---|---|
| Division Profitability | No report | New page under Reports, Management, with a breakdown by item and customer. Items, expenses, samples and bill lines ask for a division or department |
| Document Sequences | A side drawer. The draft number format could not be changed | Add, View and Edit are full pages with one shared layout and a live preview. Final and draft series are separate rows in the list. The next number is changed in a dialog. New documents show when they get their actual number |
| Edit pages | Opening the edit address of a locked record showed a message or a form that could not be saved | The user is taken to the View page with the reason, for example "SO260001 is confirmed and can't be edited" |
| Material indent | Division and Department sat in their own row above the indent fields, any department could be picked, and missing fields were shown in a toast | All fields are in one grid. Division is required and picked first, and Department stays disabled until then. Each missing field says so below it |
| Division on items | The field was hidden on Raw Material, Consumable and Fixed Asset items, even when a division had been set from the item list | Shown on every item type, with an info icon. Required for Finished Good, OEM and Trading, optional for the others |
| Generate Purchase Request | One card for every supplier, so the page grew with the supplier list | A searchable supplier dropdown with a fixed height. Remarks is removed |
| Bill payment | The screen updated the bills itself | The server saves the payment and the bills together. A refused payment keeps the form open |
| Purchase bill items | A new row appeared after each item, units and conversions made the rows uneven, and Delete could be off screen | A row is added only with Add Item, the Qty cells line up, the table shows a scrollbar and Delete stays in view |

The type check and the production build pass. **The purchase pages were checked in the browser with sample data only, not with a real backend.** The Document Sequences pages were checked with a real backend on a copy of the local database, but the last small changes were not. Division Profitability was not opened, and the new indent details section, the division field on items and the supplier dropdown were not tried. See "Test plan".

**Not included on purpose:**
- **Choosing draft or single numbering on the Sequences page** - the field was removed. The page changes the format only, and saving keeps the mode the document has today.
- **Letting one variation use another's series** (for example export invoices continuing the regular invoice numbers) - the Number Series field was removed too. No variation in the local database shares a series. The backend still accepts both settings.
- **Limiting indent items to the chosen division** - an indent still lists all items. Most materials have no division, and several divisions can use the same one.
- **The "Generated from Material Indents" text on purchase requests** - only the Remarks field is removed. The backend still adds this text and suppliers see it. See "Notes".

## What changed

### Division Profitability (commit `29fd3b3`)

| File | Change |
|---|---|
| `src/features/reports/division-profit-page.tsx`, `division-breakdown-drawer.tsx`, `division-profit.ts` (all new), `src/routes/reports/management/division-profit.tsx` (new) | The report, its export and the breakdown drawer |
| `src/features/reports/api.ts`, `queries.ts`, `types.ts`, `sales-analysis-page.tsx` | Load the report. Sales Analysis can be grouped by division |
| `src/components/layout/nav-items.ts`, `src/features/auth/permissions.ts`, `route-permissions.ts` | Menu entry and the new right |
| `src/features/purchase/controls/department-dialogs.tsx`, `departments-tab.tsx`, `api.ts` | Code, head, start date, Tally cost centre and types. "Shared by All Divisions" switch, and how shared costs are split |
| `src/features/purchase/controls/centre-selects.tsx` (new) | Shared Department and Division dropdowns |
| `src/features/master-data/items/*` | Division field, column, filter and import column. Select several items and set their division together |
| `src/features/expenses/*`, `src/features/sales/outward/sample-pages.tsx`, `api.ts` | Department is required. Expenses can be filtered by it |
| `src/features/purchase/purchase-bills/purchase-bill-form-page.tsx`, `types.ts` | Optional department on a bill line |
| `src/features/purchase/material-indents/*` | An indent that was approved or cancelled by someone else while open now opens its View page. Return remarks are on the approval page |

### Document Sequences (staged)

| File | Change |
|---|---|
| `src/features/master-data/document-sequences/sequence-form-page.tsx` (new), 3 new routes | Add, View and Edit pages. View and Edit use the Add layout, with Module, Document Type, Variation and Sequence Type read-only. The button that opens the next number dialog is in the Preview card |
| `src/features/master-data/document-sequences/next-number-dialog.tsx`, `format-mask-field.tsx`, `format-mask.ts`, `numbering-labels.ts`, `sequence-access.ts` (all new) | Next number request and approval, the format field with an Insert Token menu, and labels |
| `document-sequence-drawer.tsx`, `document-sequence-editor.tsx`, `next-number-panel.tsx` | Deleted, replaced by the files above |
| `src/features/master-data/document-sequences/document-sequences-page.tsx`, `src/features/pwa/admin/mobile-document-sequence-list.tsx` | One row for each series, with a Type column (Final or Draft). "Next #" is now Next Number and "Record" is now Status. A next number waiting for approval has a link in the list. On desktop, View is removed from the row menu, and clicking the row opens it |
| `src/features/master-data/document-sequences/use-document-number.ts`, `document-number-hint.tsx` (new) | The number and the line below it on a new document |
| Quotation, sales order, invoice, delivery order, challan, return, note, purchase order and purchase return forms | Use the shared number field instead of their own request |

### Edit access (staged)

| File | Change |
|---|---|
| `src/features/auth/record-access.ts`, `require-record-access.ts`, `use-record-access.ts`, `use-leave-if-locked.ts` (all new) | One rule for each document that says when it can be edited |
| `src/components/auth/record-access-guard.tsx`, `access-denied.tsx` (new), `route-access-guard.tsx` | Send a user without the right to the View page |
| `*-access.ts` (new) for purchase order, RFQ, delivery order, invoice, packing list, proforma, quotation, sales order and transporter bill. `indent-access.ts` extended | The rule for each document |
| `src/routes/purchase/*`, `src/routes/sales/*` | The edit routes check the rule before the page opens |
| `src/features/auth/route-permissions.ts` | "New" pages now need the Create right, not only the View right |
| `src/features/purchase/material-indents/require-indent-status.ts` | Deleted, replaced by the shared check |
| `src/features/purchase/suppliers/*`, `src/features/party/party-form-page.tsx` | An inactive supplier cannot be edited, as with customers |
| `bom-verify-page.tsx`, `go-to-purchase-link.tsx`, `dispatches-page.tsx`, `sales-order-action-items.ts` | Links to create an indent, RFQ, dispatch or receipt follow the user's rights |

### Purchase (staged)

| File | Change |
|---|---|
| `src/features/purchase/material-indents/components/generate-pr-page.tsx` | Supplier dropdown, list of selected suppliers, required mark. Remarks removed |
| `src/features/purchase/rfqs/components/supplier-multi-select.tsx` | Opens upward when there is little space below. The RFQ page uses it too |
| `src/features/purchase/material-indents/components/indent-details-section.tsx` (new), `src/features/purchase/controls/department-field.tsx` | One details section for the general and manufacturing indents. Order: Indent ID, Requested By, Required By Date, Division, Department, Priority. Add Department is at the right end of the Department label, and is disabled until a division is picked |
| `src/features/purchase/purchase-bills/bill-payment-page.tsx`, `bill-payment-store.ts`, `bill-payment-view-page.tsx` | Wait for the server before leaving the form. No file changes on a cancelled payment |
| `src/features/purchase/purchase-bills/purchase-bill-form-page.tsx` | Department has its own column, with an info icon in the header and a warning icon for an item used in an active BOM. A new row is added only with Add Item. The table shows a scrollbar, Delete stays in view, and an empty extra row can be deleted. All rows have the same height |
| `src/features/purchase/purchase-bills/bill-units.tsx`, `src/features/master-data/items/line-unit.tsx` | The unit lines up with the quantity, and the converted quantity (for example "= 0.001 LTR") sits below it in small text. `LineUnit` is shared, so this text is also smaller on the indent, RFQ, purchase order, goods receipt, sales quotation and BOM forms |
| `src/features/purchase/controls/centre-selects.tsx` | The dropdowns accept a class, so they fit in a table row |
| `src/features/purchase/purchase-orders/*` | A billed order can still be edited until goods are received, but not its charges |

### Shared and small changes (staged)

| File | Change |
|---|---|
| `src/components/document/form-layout.tsx`, `form-actions.tsx` (new), `document-ui.tsx` | Shared page frame and header buttons for form pages. `DocumentCard` has an optional icon before its title, used only on the Sequences pages for now |
| `src/features/master-data/items/quick-add-fields.tsx`, `quick-add.ts`, `item-details.ts` | Division is shown on every item type when adding, viewing and editing, with an info icon that explains it. It can be left empty or cleared ("No Division") where it is optional. On a new item the required mark appears once a type that needs it is chosen |
| `src/features/master-data/items/item-import-menu.tsx` | The import now saves the division of every type. Before, it was ignored for materials. A division that does not exist is an error on that row |
| `src/routeTree.gen.ts` | Generated, no real change |

## Why

**Division Profitability:** the company wants to see which division makes money.

**Sequences:** users need to set the draft and final number formats themselves, and to see on a new document when its actual number is given.

**Edit access:** each page had its own check, and a user could open the edit address of a record that was already confirmed.

**Material indent:** the division and department came before the indent's own fields, so the section was confusing.

**Division on items:** a division could be set on a material from the item list, but its form did not show it.

**Supplier selection:** with more than 10 suppliers, the cards made the Generate Purchase Request page very long.

## How

**Edit access**: each document has one rule with the right it needs and the reason it can be locked. The list button, the View page and the edit route use the same rule. If the record is locked by someone else while the form is open, the refused save opens the View page. The backend checks the same thing, so this only keeps the screens in step.

**Sequence pages**: the address carries the code of the series, for example `/master-data/document-sequences/INV_EXPORT/edit`. Variation is the kind of a document that has its own numbers, such as Regular, Export With Tax Payment and Export Without Tax Payment (LUT) for a sales invoice. The list is fixed in the backend. It is chosen only when a final series is added, because all variations share one draft series. A user without the edit right who opens an edit address is sent to View.

**Next number**: requesting, approving, rejecting and cancelling a change, and its history, are all in one dialog. It opens from the Preview card on View and Edit, or from the "awaiting approval" link in the list.

**Number on a new document**: the form asks the backend what the document would get now. The line below says, for example, "Actual number (INV/26-27/...) is given on approval."

**Bill payment**: the payment keeps the same id while the form is open, so trying again after a lost connection cannot record it twice.

**Rows on a purchase bill**: a new bill starts with one empty row. Deleting the only row leaves an empty one to start again. Empty rows are not saved. A bill made from purchase orders lists only their items and has no Add Item button, as before.

**Supplier dropdown**: it reuses the one from the RFQ page. The selected suppliers are listed beside it, and the list scrolls after three.

**Report warnings**: a banner lists what makes the figures incomplete, such as items without a division or cost. It links to the item list filtered to items without a division.

## Decisions made

**A locked record opens its View page with a message.** An error page would leave the user with nowhere to go.

**Remarks is removed from Generate Purchase Request.** It was optional and not needed there.

**A shared department is not part of any division.** Turning on "Shared by All Divisions" clears its division.

**Division is required only for items that are sold.** For other types it is optional, because several divisions may use the same material.

**Departments without a division can be picked under every division on an indent.** This covers the shared ones, such as Sterilisation. Otherwise nobody could pick them now that a division is required.

**The division of an indent is not saved, only its department.** When an indent is edited, the division comes from the department. If the department has none, Division is empty but the indent can still be saved. If the company has no divisions, the field is hidden.

**A billed purchase order can still be edited, but its charges cannot.** The first bill has already copied the charges, so changing them later would leave the order and the bill with different totals. The charge fields are read-only and are not sent. If a bill is made while the form is open, the refused save locks them and the user can save the rest.

**Final and draft series are separate records.** Each one is opened and saved on its own page, instead of editing the draft format inside the final series.

**The BOM warning does not block saving.** The same item can be used in production and by a department. The icon only warns that its cost may be counted twice.

## Bugs found while testing (already there before, not fixed here)

**1. Two lint errors in files this PR touches.** One "setState in effect" in `purchase-bill-form-page.tsx`, and one "only export components" in `src/routes/purchase/rfqs_.$rfqId_.edit.tsx`. Both were there before.

**2. The supplier dropdown only knows the first 100 active suppliers.** The search looks within those 100, so a company with more cannot find the rest here.

## Notes

- **This clashes with the shipping bill change in today's release notes.** That work lets a confirmed export order be edited for its shipping bill fields. Here the sales order edit page only opens for a draft, so after the merge a confirmed export order would be sent back to View. `sales-order-access.ts` must allow that case.
- **Expect a conflict in the bill payment files** with the `fix-validation-errors` branch, which also changed when a bill is marked as paid.
- The purchase request still sends "Generated from Material Indents: ..." as remarks. The backend adds it, and suppliers see it in the PDF, email and WhatsApp message.
- Roles that can view a module but not create in it now see "You don't have access to this page" on its New page. Check the roles before release.
- The Division Profitability page needs `REPORTS.DIVISION_PROFIT.VIEW`.

## Next steps

- Allow confirmed export orders in the sales order rule when the shipping bill work is merged.
- Decide whether suppliers should see the "Generated from Material Indents" text.
- Search suppliers on the server, so more than 100 can be found.

## Test plan

**Automated checks (whole working folder):**
- [x] Type check (`npx tsc -b`): passed
- [ ] Lint on the 140 changed files: 2 errors, both there before (see above), and 6 warnings
- [x] Production build (`npx vite build`): passed

**Browser checks with sample data (backend replies were mocked, scripts are not in the repo):**
- [x] Purchase access, 66 checks: edit pages of locked, missing and not allowed purchase orders, RFQs, indents and suppliers, supplier prices, New pages, and lists without the View right. One check timed out in the full run and passed when run again
- [x] Bill payment, 11 checks: saved, refused and lost connection. The form stays open, only the payment is sent, and trying again uses the same id
- [x] Billed purchase order, 6 checks: charges are read-only, a bill made while the form is open, and Edit is hidden once goods are received
- [x] New Purchase Bill: one row at the start, no row added after picking an item, one row for each Add Item, delete, Qty cells in line, scrollbar and Delete in view

**Browser checks with a real backend, on a copy of the local database:**
- [x] Sequences, first version of the pages: list, add a series with missing fields and then save it, view and edit a draft series, approve a next number from the list link, phone list and phone edit page
- [x] Sequences, after View and Edit took the Add layout: Add, View and Edit open correctly, saving a new counter width on `INV_EXPORT` reached the database, the next number dialog opens, and the Edit page fits a phone screen
- [x] Sequences, user without the edit right: Edit goes to View, and Add shows "You don't have access to this page"
- [ ] Sequences, last changes (View removed from the row menu, Number Series removed): type check and lint only, not opened in the browser

**Manual checks:**
- [ ] Division Profitability: open a month, open a division, export
- [ ] Items: set the division on several items, and import a file with the Division column, including a material and a division that does not exist
- [ ] Item form: Division shows on a Raw Material, can be set and cleared, and is required on a Finished Good
- [ ] Sequences: save a final series with variations once more, and reject and cancel a next number request
- [ ] Each new document form: shows the number and the line below it
- [ ] Open the edit address of a confirmed or cancelled record for each document: goes to View with the reason
- [ ] Sign in as a user with view rights only: New and Edit pages are closed
- [ ] Generate Purchase Request: search, select more than three suppliers, remove one, save without a supplier
- [ ] Material indent, both types: save with the division, department and date empty. Department opens after a division is picked, changing the division clears a department of another division, and Add Department adds it to the chosen division
- [ ] Edit an indent whose department is shared: it can be saved without picking a division
- [ ] Bill payment on a real backend: a refused payment keeps the form open and the bills unchanged
- [ ] Converted quantity text on the other forms that use the shared unit field
