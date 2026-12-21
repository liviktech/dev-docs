# 2026-12-17 - transporter-dispatch-flow (frontend)

## Summary

The sales flow from proforma invoice to dispatch had gaps. The proforma page had no way to start a pick list once the advance was in, "Qty to Pick" could be over-filled (the screen showed 32 / 5 PCS), the invoice let people edit lines that pick and pack had already verified, shipping details were typed again on every step, and the dispatch pages looked different before and after saving. "Courier" was also the wrong word for the business, they say "Transporter". This PR fixes all of that on the frontend: Create Pick List on the proforma page, a hard limit on pick quantities, locked invoice lines, shipping details carried forward, one layout for the New Dispatch and Dispatch view pages (with Edit, an Actions kebab, and a time picker for Mark Dispatched), a full Courier to Transporter rename, and transporter bills that are now entered dispatch by dispatch with Edit and a bill copy attachment.

`npm run build` (tsc and vite) passes. Almost none of these screens were **clicked through in a browser**, see the test plan.

**The "Courier" transport mode on delivery orders, the purchase return label "Reference / LR / Courier No." and the Courier-Bold PDF font are not renamed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### Proforma invoice and pick list

| File | Change |
|---|---|
| `src/features/sales/proforma-invoices/proforma-invoice-detail-page.tsx` | New Create Pick List button in the header. Shown only when the proforma is live and the advance is received and verified, and the user has the pick list create right. Opens the new pick list with the order already chosen. |
| `src/features/sales/proforma-invoices/proforma-invoices-page.tsx` | Same Create Pick List action in the row kebab, with the same rule. |
| `src/features/sales/pick-lists/pick-list-new-page.tsx` | "Qty to Pick" is limited per lot (its available stock) and per line (what can be picked now). A value that is too big is cut back to the maximum with a message under the field. The Create button is disabled while any quantity is over the limit. |

### Invoice lines and shipping details

| File | Change |
|---|---|
| `src/features/sales/quotations/quotation-lines-grid.tsx` | New `lockLines` option. Item, quantity, rate, discount, tax and unit become read-only and the remove button is disabled. Other screens that use the grid are unchanged. |
| `src/features/sales/invoices/invoice-form-fields.tsx` | Turns `lockLines` on and hides Add Item for new-flow orders (`flowVersion === 2`), because pick and pack were already verified. Old-flow invoices behave as before. |
| `src/features/sales/invoices/invoice-order-field.tsx` | Shipping bill no, date and port from the sales order are filled into the invoice, only into empty fields, still editable. |
| `src/features/sales/invoices/invoice-action-items.ts` | Comment wording only (courier to transporter), no real change. |

### Dispatch

| File | Change |
|---|---|
| `src/features/sales/dispatches/dispatch-summary.tsx` (new) | Shared read-only block used by both dispatch pages: Customer, Sales Order No., Reference # (row 1), Invoice Date, Invoice Amount, Lots (row 2). |
| `src/features/sales/dispatches/dispatch-lots-field.tsx` (new) | The Lots box. Shows the first two lot numbers, then a green View button (all lots fit) or a +N button (more lots). Clicking opens a small list of every lot with the quantity taken. |
| `src/features/sales/dispatches/dispatch-form-page.tsx` | Uses the shared summary. Shows the GST e-Invoice and e-Way Bill panel once an invoice is chosen. Transporter and AWB are filled from the invoice's packing list and stay editable. |
| `src/features/sales/dispatches/dispatch-detail-page.tsx` | Same layout as New Dispatch, fields read-only until Edit is pressed (Edit, Save and Cancel are in the header, the old Save Details button is gone). Track button removed, the tracking URL now sits in Shipment with a copy icon. Dispatch Date is read-only (today) and Dispatch Time is a time input (not later than now). Delivery Date cannot be before the dispatch date. Shows Dispatched On, Delivered On and a link to the transporter bill. Also shows the GST panel. Opens in edit mode when the URL has `edit`. |
| `src/features/sales/dispatches/dispatches-page.tsx` | New Actions column with a kebab: Create Dispatch (waiting invoices), View, Edit (until Delivered). |
| `src/features/sales/dispatches/api.ts` | Adds `dispatchTime`, `transporterBillId`, `transporterBillNumber` to the type and an optional `time` on the status call. |
| `src/routes/sales/dispatches_.$dispatchId.tsx` | Accepts an optional `edit` search value so the list's Edit action can open the page in edit mode. |

### Transporter bills

| File | Change |
|---|---|
| `src/features/sales/outward/transporter-bill-pages.tsx` (new) | New, Edit and View pages for a bill. After the transporter is chosen, dispatches are picked and the AWB / LR no, vehicle and shipped kg come from the dispatch. Only billed kg and billed amount are typed. Remarks and a Bill Copy attachment (up to 5 files) are on the same form. |
| `src/features/sales/outward/dispatch-multi-select.tsx` (new) | Dropdown with a checkbox per dispatch, used by the bill form. |
| `src/features/sales/outward/register-pages.tsx` | The old bill pages are removed from here. The list page gets a kebab with View, Edit and Delete. |
| `src/features/sales/outward/api.ts` | New hooks for billable dispatches and for updating a bill. |
| `src/lib/document-files.ts` | New `transporterBill` file kind for the attachment calls. |
| `src/routes/sales/transporter-bills.tsx`, `transporter-bills_.new.tsx`, `transporter-bills_.$billId.tsx`, `transporter-bills_.$billId.edit.tsx` (new) | Routes for the renamed bill pages, plus the new edit route. |
| `src/routes/sales/courier-bills.tsx`, `courier-bills_.new.tsx`, `courier-bills_.$billId.tsx` (deleted) | Replaced by the routes above. |

### Courier to Transporter rename

| File | Change |
|---|---|
| `src/features/settings/packing/transporters-tab.tsx` (new), `couriers-tab.tsx` (deleted) | Renamed settings tab. |
| `src/features/settings/packing/master-ui.ts`, `packing-record-modal.tsx`, `packing-settings-page.tsx`, `use-packing-table.ts`, `src/routes/settings/packing.tsx` | Labels, types and tab keys renamed. |
| `src/features/sales/packing-lists/api.ts`, `queries.ts`, `types.ts`, `packing-list-form-page.tsx`, `packing-list-detail-page.tsx`, `packing-box-card.tsx`, `packing-weights.ts` | `courier` renamed to `transporter` in fields, hooks, API paths and labels. |
| `src/features/reports/transporter-reconciliation-page.tsx`, `transporter-reconciliation-columns.tsx` (renamed from courier-reconciliation), `src/routes/reports/dispatch/transporter-reconciliation.tsx` (renamed) | Renamed report page, columns and route. |
| `src/features/reports/api.ts`, `queries.ts`, `types.ts`, `dispatch-register-columns.tsx`, `freight-recovery-columns.tsx`, `freight-recovery-page.tsx`, `pending-pod-columns.tsx` | Field names and column headings renamed. |
| `src/components/layout/nav-items.ts`, `src/features/auth/route-permissions.ts` | Sidebar entries and route paths renamed. |
| `src/routeTree.gen.ts` | Regenerated by the build, not edited by hand. |

## Why

The flow was agreed after reviewing the Sales Order, Proforma Invoice, Pick List, Packing List, Invoice and Dispatch screens. Each shipping detail should be entered once, at the step that knows it, and later steps should only prefill and show it. Quantities that were verified in pick and pack should not be editable again at invoicing. The easy parts were the button, the lock and the rename. The real work was the dispatch pages (one layout for create and view) and the transporter bill, because a bill is the transporter's invoice for shipments already made, so the bill must pull from dispatches and not the other way round.

## How

**Create Pick List**: one rule decides it on both the header and the kebab, advance verified and proforma live. The pick list page already knew how to open for a given order.

**Pick quantity limit**: the maximum for a lot is the lesser of the lot's available stock and what is still pickable on the line after the other lots. Typing above it cuts the value back and keeps a message under the field. The Create button reads the same rule so the two cannot disagree.

**Locked invoice lines**: the grid takes a `lockLines` flag. Number inputs are set to read-only (not disabled) so the form still submits their values.

**Carry-forward of shipping details**: the invoice copies the order's shipping bill fields once, when the order loads. The dispatch form reads the packing list of the chosen invoice and uses its transporter and tracking number unless the user has already typed something.

**One dispatch layout**: a shared summary block feeds both pages. The detail page holds an `editing` flag, the header shows Edit or Save and Cancel, and every field is disabled while it is off.

**Dispatch time**: Mark Dispatched sends today's date and the chosen time. Delivery keeps a date picker whose lowest allowed date is the dispatch date.

**Transporter bill from dispatches**: the bill form asks the server for shipped dispatches of the chosen transporter that are not on another bill. Ticking a dispatch adds a line and unticking removes it, and what was typed on the other lines is kept.

## Decisions made

**Rename scope.** The user chose a full rename on frontend and backend. Labels, types, API paths, routes and files all say transporter now.

**What kept the word "Courier".** The "Courier" transport mode on delivery orders is a real way of moving goods (like Sea or Air), so it stays. The purchase return label "Reference / LR / Courier No." was left alone because it is not part of the dispatch flow. The Courier-Bold name is a PDF font, not a label.

**Dispatch date is not selectable.** The user said dispatch is the actual movement, so the date is today and only the time can be set. The time cannot be later than now.

**Bill lines are dispatches.** The first idea was to pick a bill at dispatch time and pull vehicle no from it. That was not built, because the bill only exists after goods are shipped, and one bill covers many AWBs but a vehicle belongs to one shipment. The link goes from bill to dispatch instead.

**GST panel stays on the invoice too.** The same panel is now on the dispatch pages. It works on the same invoice data, so doing it in either place shows in both.

**Invoice lock is for the new flow only.** Old-flow invoices keep editable lines.

## Bugs found while testing (already there before, not fixed here)

**1. Lint errors in files this PR does not touch.** `npm run lint` reports errors (mostly "set state inside an effect") in `header-date-picker.tsx`, `data-table.tsx`, `auth-provider.tsx` and a few other layout and ui files. They were there before this work.

## Notes

- The working tree also holds the unit conversion work (`src/features/master-data/*`, `src/features/settings/general/*`). It is staged and belongs to another task. It is **not part of this PR**.
- The database must be migrated (see the backend PR) before this frontend will work, because the API paths and field names changed.
- Bills entered before this change keep their typed AWB lines and show without a dispatch link. Saving such a bill in the edit form replaces its lines with the dispatches picked. The edit page says so.

## Next steps

- Add the same pick quantity limit on the server, today it is only enforced on the screen.
- Check the dispatch date against the invoice date on the server too. The screen blocks it now, the API still accepts it.
- Decide whether old typed-in bill lines should be linked to dispatches by AWB.

## Test plan

**Automated tests (no automated tests were added or run):**
- [x] `npm run build` (tsc and vite): passes, route tree regenerated with the new transporter routes
- [x] `npx eslint` on the changed sales folders: no errors in changed files
- [ ] `npm run lint` on the whole project: fails on files this PR does not touch (see bugs above)

**Manual checks (local):**
- [ ] Create Pick List on the proforma header and kebab - not clicked in a browser, covered by type checks only
- [ ] Qty to Pick limit with the 32 / 5 case - not run in a browser
- [ ] Locked invoice lines on a new-flow order - not run in a browser
- [ ] New Dispatch and Dispatch view layout, Edit, tracking URL copy, Mark Dispatched with a time - not run in a browser
- [ ] Dispatches kebab and Transporter Bills kebab, bill create, edit and attachment upload - not run in a browser, and the new bill API calls were not called end to end
- [x] Database side of the rename was checked with queries after the migrations ran (see the backend PR)
