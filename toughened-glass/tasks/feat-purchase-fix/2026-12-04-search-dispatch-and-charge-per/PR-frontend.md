# 2026-12-04 - search-dispatch-and-charge-per (frontend)

## Summary
This PR does four things on the frontend. It makes the search bar work on every column in the lists that filter in the browser (including the Order Booking Products tab, whose search did nothing before). It adds a Quick Add for Charge Per in the Add Product modal. It hides Convert Purchase on a Purchase Order until the order status is saved. It tidies the Dispatch screen: a new order for the row menu, Select all / Clear all only when there is more than one piece, and View Invoice on the gate pass that returns to the gate pass when closed.

The lists that search on the server are fixed in the backend PR, so nothing changes in those screens here. All the changes below were checked in the browser.

## What changed

| File | Change |
|---|---|
| `src/lib/search-match.ts` (new) | Shared `matchesSearch(search, values)` for lists that filter in the browser. Matches anywhere in a value, ignores case, and matches numbers without the rupee sign and commas. |
| `src/features/order-booking/products-tab.tsx` | Each column now gives its text to the table (product, thickness, SQM, rate, charges, quantity, sizes, total), so the search bar works. Before, every column was cell only, so the search was ignored and all rows stayed. |
| `src/features/order-booking/import-from-history-modal.tsx` | Search also matches type, colour, thickness, job type, layer, port, destination, description and remark. |
| `src/features/attendance/daily-attendance-tab.tsx` | Search covers Total, Present and Absent Days. |
| `src/features/superadmin/companies-page.tsx` | Search covers Status and Last Login. |
| `src/features/admin-configuration/admin-configuration-page.tsx` | Search covers Value and Description. |
| `src/features/tally/history-view.tsx`, `send-view.tsx`, `tally-ui.tsx` | History and Send search every column (type, date, amount, status, details). `tally-ui.tsx` adds `jobStatusText` so the status words can be searched. |
| `src/features/accounts-ledger-mapping/ledger-mapping-page.tsx` | Search covers Status and Posts To Now. |
| `src/features/inventory/new-purchase/new-purchase-page.tsx` | Purchase Order picker searches quantity and the request and order placed dates. |
| `src/features/invoices/create-proforma-invoice.tsx` | Order picker searches Proforma Generated, Total Amount and Booking Date. |
| `src/features/production-plan/production-plan-modal.tsx` | Work order picker searches Products, Total Qty, Delivery Date and Order Booking. |
| `src/features/expense-management/expense-setup-page.tsx` | Types, Categories and TDS lists are filtered in the browser over every column (name, type, category, description, rate, status). They no longer send the search to the server, which only matched names. |
| `src/features/pwa/attendance/mobile-attendance.tsx`, `src/features/pwa/inventory/locations-tab.tsx` | Mobile Daily Attendance and Locations search the same columns as the desktop tables. |
| `src/features/order-booking/size-details-panel.tsx`, `add-product-modal.tsx` | Quick Add for Charge Per: the Charge Per dropdown in the size row has a "+ Add Charge Per" option. It closes the Add Product modal, opens the Charge Per Add form, and brings the modal back with the new option selected. Only shown to users with the Add right on Charge Per. |
| `src/features/procurement/procurement-tabs.tsx` | Convert Purchase stays hidden on a Purchase Order until its order status (supplier and date) is saved. An order that is already converted keeps it, disabled, so its purchase can still be seen. |
| `src/features/dispatch/components/dispatch-table.tsx` | New order for the row menu: Packing Slip / Delivery Order, e-Way Bill (Download or Generate), Gate Pass, Update Vehicle, Postpone Dispatch. Approve stays first and Cancel / Reopen stay last. |
| `src/features/dispatch/components/approve-dispatch-modal.tsx` | Select all / Clear all shows only when more than one piece is ready. |
| `src/features/dispatch/components/gate-pass-modal.tsx`, `src/features/dispatch/dispatch-page.tsx` | The gate pass button "Download Invoice" is now "View Invoice", styled like Delivery Order. It opens the invoice preview over the gate pass, so closing the preview returns to the gate pass. It needs the invoice preview right instead of the download right. |

## Why
Users could not find records by the values they see in a column, and one search bar (the Order Booking Products tab) did nothing at all. The Dispatch changes are small usability fixes asked for on the Dispatch screen.

## How
**Search in the browser**: lists that filter in the browser now call `matchesSearch` with the text each column shows, as shown on screen and as a plain number, so `1,250.50` and `1250` both find an amount. Lists that search on the server are not touched here.

**Why the Products tab search did nothing**: the shared table only searches columns that give it a value. The Products tab columns only drew cells, so the table had nothing to search and left every row in place. Each column now gives its text.

**Quick Add Charge Per**: it follows the same flow as the other Quick Adds in the Add Product modal. The modal state is kept while the Charge Per form is open, and the new record is picked in the size row you were filling when the modal comes back.

**Kept the same on purpose**: the Dispatch menu items themselves (labels, rules for when they are disabled, and who can use them). Only their order changed.

## Decisions made
**Approve, Cancel and Reopen keep their places in the Dispatch menu.** Only the five items you listed were reordered. Approve is shown only while a dispatch waits for approval, and Cancel and Reopen follow Postpone as before. "e-Way Bills (per invoice)", which only shows for a dispatch with several invoices, sits in the e-Way Bill slot.

**View Invoice uses the preview right.** It opens the same preview the Dispatch table opens, so it follows the same preview right, not the download right.

## Notes
- The Order Booking Products tab, the Import from History picker and the Add Product modal are in Order Booking, which another developer owns. The edits are small and contained, but they are worth a look from the owner.
- No backend change is needed for these screens. The search for lists that run on the server is in the backend PR of the same date.

## Test plan
**Automated tests:**
- [x] `npx tsc -b`: no errors.
- [x] Table search check with the real table library: a column with only a cell leaves the search ignored, and a column with its own text finds names, plain and formatted amounts and quantities (13 checks together with the `matchesSearch` cases: partial, any case, ₹ and commas, dates as shown, empty values).

**Manual checks (local):**
- [x] Checked in the browser by the developer: the lists above, the Order Booking Products tab search, Quick Add Charge Per, Convert Purchase on the Purchase Order list, the Dispatch row menu order, Select all / Clear all on the Approve Dispatch modal, and View Invoice on the gate pass.
