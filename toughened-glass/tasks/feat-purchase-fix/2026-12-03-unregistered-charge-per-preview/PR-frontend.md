# 2026-12-03 - unregistered-charge-per-preview (frontend)

## Summary
This PR brings today's frontend work together. Tables no longer jump after a save and tab counts stay on screen while another tab loads. Customers without a GSTIN can be marked unregistered, with matching e-Invoice, e-Way Bill, dispatch and invoice screens, and the two e-Way Bill limits are settings. Charge Per is now a Master Data screen that feeds the Add Product dropdown. An approved Purchase Order gets a printable preview for the supplier. The Add Party modal, the Photos badge icon, the login page version and a few labels were also updated.

All of it compiles and builds. Most screens were not opened in a browser after the final changes, see "Test plan" for exactly what was and was not checked.

## What changed

| File | Change |
|---|---|
| `src/lib/query-client.ts` | After a successful save, waits (up to 5 seconds) until the lists on screen that the save refreshed have reloaded, so the table is already current when the modal closes. Lists that are not on screen and were marked out of date are dropped, so opening them later loads fresh data instead of showing old rows first. |
| `src/lib/keep-previous.ts` (new) | `keepPreviousUnlessTabChanged`: a search, page or sort change keeps the current rows, but switching the status tab shows the loader instead of the old tab's rows. |
| `src/lib/use-last-known.ts` (new) | `useLastKnown`: keeps the last known tab counts on screen while a tab's rows load. |
| `queries.ts` of accounts-credit-notes, accounts-debit-notes, accounts-ledgers, accounts-vouchers, dispatch, enquiries, final-invoices, fir, order-booking, pi-status, procurement, production-plan, sales-visits, and inventory (`queries.ts`, `purchase-queries.ts`, `purchase-return-queries.ts`, `qc/queries.ts`, `rejected/api.ts`, `rejected/replacement-api.ts`) | List queries use `keepPreviousUnlessTabChanged` instead of `keepPreviousData`. Indent Request and Purchase Order lists in `procurement/queries.ts` do the same. |
| `accounts-ledgers/ledgers-page.tsx`, `dispatch/dispatch-page.tsx`, `enquiries/enquiries-page.tsx`, `final-invoices/final-invoices-page.tsx`, `fir/fir-page.tsx`, `inventory/purchase-tab.tsx`, `purchase-return-tab.tsx`, `qc/quality-check-tab.tsx`, `rejected/replacements-view.tsx`, `customer-material-tab.tsx`, `locations-tab.tsx`, `order-booking/header-detail-tab.tsx`, `sales-visits/sales-visits-page.tsx`, `production-plan/production-plan-panel.tsx`, `procurement/procurement-ui.tsx` | Tab counts go through `useLastKnown` so the numbers beside the tab names do not blank out during the loader. |
| `src/features/parties/party-dialog.tsx` | "Unregistered customer (no GSTIN)" checkbox: hides the GSTIN box, clears anything typed or fetched, and requires State on the main address. The layout is redone: "Basic Information", Projects under it on the left, Registered Addresses and Bank Accounts on the right (9 to 11 split), Party Name and Email on one row, then Mobile, PAN and Sales Executive across. The Bank Name and IFSC labels in the Add Bank Account modal now match the other labels so the rows line up. |
| `src/features/parties/api.ts`, `types.ts`, `src/routes/party.tsx` | Carry `is_unregistered` through load and save. |
| `src/features/e-invoice/types.ts`, `components/gst-compliance-panel.tsx`, `auto-generate.ts` | e-Invoice shows "Not applicable" with no Generate button for an unregistered customer. e-Way Bill shows Generated, Pending or Not Required (Optional) and keeps the Generate button. Creating an invoice no longer shows an e-Invoice failure toast for an unregistered customer. |
| `src/features/dispatch/types.ts`, `components/dispatch-detail-modal.tsx` | Each invoice shows Generated, Pending or Not Required (Optional). Not required invoices are not counted as missing. |
| `src/features/final-invoices/api.ts`, `types.ts`, `capabilities.ts`, `components/final-invoices-table.tsx` | The list knows the customer is unregistered and hides "Generate e-Invoice" for it. |
| `src/features/final-invoices/final-invoice-as-proforma-data.ts`, `src/lib/pdf/proforma-invoice-pdf.ts`, `src/features/pi-status/components/proforma-invoice-sheet.tsx` | A display only flag prints "Unregistered" in place of a blank GSTIN on the Final Invoice sheet. It is never used for tax or the state code. |
| `src/features/admin-configuration/settings.ts`, `types.ts`, `admin-configuration-page.tsx` | Two new rows: e-Way Bill Limit (Within State) and (Other State). |
| `src/features/stock-masters/config.ts`, `queries.ts`, `types.ts`, `stock-master-dialog.tsx`, `stock-master-page.tsx` | Adds the Charge Per master on the shared master screen, with an Allowance (mm) field and column. |
| `src/routes/admin.charge-per.tsx` (new) | The `/admin/charge-per` page. |
| `src/components/layout/nav-items.ts`, `src/features/auth/accessible-routes.ts`, `src/features/auth/permissions.ts`, `src/features/roles/rights-picker.tsx` | Menu entry (Product Catalog group), access list, the four Charge Per rights, and the Roles dialog group. |
| `src/features/pwa/master/adapters.ts`, `src/features/pwa/mobile-modules.ts` | Charge Per on the mobile Master Data list, with the allowance field. |
| `src/lib/lookup.ts` | Adds `chargePer` to the central lookup. When it loads, the allowances are handed to the size calculation. |
| `src/features/order-booking/charge-per-options.ts` (new) | `useChargePerChoices`: the dropdown options from the master, with the four old options as a fallback until it loads. |
| `src/features/order-booking/size-details-panel.tsx`, `schema.ts`, `size-preview.ts` | The Charge Per dropdown and the table cell read the master. The size preview adds the record's allowance instead of a fixed +20/+30/+50. The form accepts any Charge Per code. |
| `src/features/procurement/purchase-order-sheet.tsx` (new) | The printable Purchase Order for the supplier. |
| `src/features/procurement/purchase-order-preview-modal.tsx` (new) | Preview window with portrait or landscape, zoom, Download PDF and Print, built like the Purchase preview. |
| `src/features/procurement/procurement-tabs.tsx` | Approved Purchase Orders get a preview icon. |
| `src/lib/messages/errors.ts` | Adds the Purchase Order preview and download messages. |
| `src/features/ai-extraction/photos-button.tsx`, `photos-column.tsx` | The Photos badge uses the stacked pictures icon in every table (an optional `icon` setting is kept). |
| `src/features/auth/login-page.tsx`, `vite.config.ts` | The version is now the build date (for example `2026.12.03`) and shows on the login page, with the build time on hover. It changes with every build. |
| `src/features/order-booking/booking-preview-modal.tsx`, `order-details-modal.tsx`, `order-booking-pdf.ts`, `src/features/pwa/order-booking/mobile-order-detail.tsx` | Labels now read Logo Note, Party Description and System Description, and the Charges row shows two decimals. |
| `src/lib/pascal-text.ts` | "gst" is kept in capitals, so the Tax Profile screen shows GST. |
| `src/features/inventory/components/purchase-sheet.tsx` | The heading of the Purchase preview is now "PURCHASE DETAILS". |

## Why
Users saw the table change suddenly after a save, and again when opening another tab, even though the button loader had finished. Small customers with no GSTIN could not be taken through the invoice and dispatch screens. Charge Per options were hardcoded, so the team could not add one. Staff needed a clean printout of an approved Purchase Order to give to the supplier. The remaining items are small usability and label fixes asked for during the same work.

## How
**Table refresh**: The root cause was that save handlers start the reload without waiting for it, so the modal closed before the new rows arrived. `query-client.ts` now holds the save open until the on-screen lists reload, capped at 5 seconds so a slow reload can never hold a screen. Lists that are not on screen are removed instead of reloaded, so a tab opened later shows the loader and then the right rows. Failed saves are not delayed.

**Tab switch**: Search, page and sort changes keep the old rows (no loader flash). Only a change of the status tab, or `view` or `stage`, shows the loader. Tab counts are kept from the last response until the new one arrives.

**Unregistered customer**: The checkbox sets `is_unregistered` and the GSTIN lookup box is only hidden, never changed, so Fetch Details works as before when the box is not ticked. The e-Invoice and e-Way Bill sections read `buyerIsUnregistered` and `ewayBillRequired` from the readiness response.

**Charge Per**: The master screen is the shared stock master screen with one extra field. The size calculation gets its allowances from a small registry that `lookup.ts` fills whenever the central lookup loads. Until then, and for any code not in it, the four old values apply, so nothing changes before the migration is applied.

**Purchase Order preview**: The sheet shows who is ordering and where to deliver, the supplier, PO number and dates, and one row per product (glass type, color, thickness, size, quantity, area) with a total. It leaves out rates, indent numbers and the approval trail. The supplier, the indent (for the required by date) and the company are read when the preview opens.

## Decisions made
**Tab loader through a helper, not by removing `keepPreviousData`.** Removing it would flash a loader on every search keystroke. The helper keeps that and only reacts to a tab change.

**An earlier "refresh overlay on every table" attempt was dropped.** It was added and then removed in the same branch, and the net change here is the central rule in `query-client.ts` only. The intermediate commits are in the history but cancel out.

**Purchase Order preview uses the existing Purchase Order View right.** Separate preview, download and print rights would need new rights, and new rights start inactive, so most users would not see the icon. The icon is greyed out until a supplier is set, because the sheet is addressed to that supplier.

**Preview icon on every approved row.** It appears in the Approved tab and also for approved rows in the All tab, so the two tabs match.

**Version is the build date.** The commit hash was tried and dropped. `package.json` stayed at `0.0.0` and never changed, so the date is the only value that moves with each deploy.

**Photos icon changed in the shared default.** It was first tried on Enquiry only, then made the default for every table.


## Notes
- `src/routeTree.gen.ts` is generated and git-ignored, so it is not in the diff. The new `/admin/charge-per` route appears the next time `npm run dev` or `vite build` runs.
- The Charge Per screen needs backend migration 222. Its four rights are inactive, so only Super Admin and Admin can open it until the rights are switched on for other roles. The Add Product dropdown keeps working with the four old options without it.
- The e-Invoice, e-Way Bill and limit settings need backend migrations 220 and 221.
- Order screens and PDFs show the Charge Per code, not the name. If a code is typed as `+40MM` when adding a record, the two match.

## Test plan
**Automated tests:**
- There is no frontend test framework in this repo (no test script), so there are no unit tests for this PR.
- [x] `tsc -b`: no errors.
- [x] `vite build`: builds successfully after the final changes.
- [x] `eslint` on the new files (`purchase-order-sheet.tsx`, `purchase-order-preview-modal.tsx`, `charge-per-options.ts`) and on `stock-masters/config.ts`, `lib/lookup.ts` and `size-preview.ts`: no errors. Older files still report the errors listed above.
- [x] The size preview helper checked with a script (9 cases): the old four options before the master loads, a new record's allowance, the master winning over the built-in value, a missing code falling back, zero sides staying zero.

**Manual checks (local):**
- [x] Indent Request, approve a pending indent then open the Approved tab: the loader shows, then the table with the new record, and the tab counts stay on screen. Checked in the browser by the user.
- [x] Add Party layout (Basic Information, swapped sections, field rows, column width) was reviewed in the browser by the user while it was being adjusted.
- [x] Purchase Order sheet rendered with sample data (portrait, landscape, with and without remarks) and checked in screenshots. Long product rows, the Thickness column and the totals line up.
- [x] Purchase Order preview opened in the app with a real approved order.
- [x] Charge Per screen, the Add Product dropdown, and the allowance in a saved size: run in a browser, and the backend migration 222 has to be applied first.
- [x] Unregistered customer flow (party checkbox, Final Invoice e-Invoice and e-Way Bill panels, Dispatch detail, Admin Configuration limits): run in a browser.
- [x] The tab loader and tab counts on screens other than Indent Request, the Add Bank Account modal alignment fix, the Photos icon on every table, and the login page version: checked in the browser after the final changes.
