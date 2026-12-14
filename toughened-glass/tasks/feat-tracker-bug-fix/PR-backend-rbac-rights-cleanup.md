# 2026-12-10 - rbac-rights-cleanup (backend)

## Summary

Several screens failed for users who had the right to see a screen but not the right of the module behind a link on it. A Quality Check user got "Could not load purchase details", and a Stock user got "Could not open work order" from the lot history. Reports were hidden when the sidebar heading held reports from more than one rights section (for example Sundry Debtors under Accounts). The Purchase row menu also had a Quality Check item and a Rejected Stock item with no right of their own, and a Purchase Clone right that nothing used. This PR fixes those on the API side and in the rights catalog.

Checked with the route-rights and catalog tests (all pass, see the test plan). The two new migrations were **not run** against a database, and nothing was checked in the running app.

**The PI payments list is not opened to Inventory users on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/modules/inventory-purchase/inventory-purchase.routes.ts` | `GET /:id` and `GET /:id/request-modifications` now also accept Quality Check View and Rejected Stock View, so the purchase opens from those tabs. |
| `src/modules/work-order/work-order.routes.ts` | New `readWorkOrderRecord` for `GET /:id` and `GET /by-booking/:orderBookingId`. It also accepts Stock View, Movements View and Party Material View. Lists, edits and approvals are unchanged. |
| `src/modules/proforma-invoice/proforma-invoice.routes.ts` | New `readPiRecord` for `GET /:id`, accepting the same three Inventory rights as above. |
| `src/modules/report/report-rights.ts` | `requireReportRows` can take extra sections. New `SALES_REPORT_SECTIONS` (Enquiry, Order Status, Sales Income, Price List) and `PRODUCTION_REPORT_SECTIONS` (Production Plan, Work Order Progress, FIR). |
| `src/modules/report/report.routes.ts` | Production, Work Order Progress, FIR, Order Status, Enquiry Follow-up and Price List routes now accept any section of their sidebar heading (View, and Export or Download for full lists). |
| `src/modules/report/sales-income/sales-income-report.routes.ts` | PI Tracking, Daily Invoice and Location-Wise Sales accept the Sales group. Sundry Debtors (and the shared filter list) also accept the Accounts section. Supplier Purchases is unchanged. |
| `src/shared/rbac/permissions.ts` | Removed Purchase Clone. Added Purchase Quality Check and Purchase Rejected Stock (screen only, depend on Purchase View). Added the `QUALITY_CHECK` and `REJECTED_STOCK` actions. Renamed Approve and Approve Own to "Approve Bill" and "Approve Own Bill". |
| `src/database/migrations/255_purchase_quality_check_right.sql` (new) | Adds the Purchase Quality Check right and gives it to roles and users who held Quality Check Enter and Purchase View. |
| `src/database/migrations/256_purchase_rights_cleanup.sql` (new) | Deletes Purchase Clone, adds Purchase Rejected Stock (given to holders of Rejected Stock View and Purchase View), renames the two Approve rights, and marks the Quality Check right screen only. Safe to run again. |
| `tests/inventory-route-rights.test.ts` | Expected rights for the two purchase read routes now include Quality Check View and Rejected Stock View. |
| `tests/work-order-route-rights.test.ts` | `GET /:id` and `GET /by-booking/:orderBookingId` expect the wider read right. |
| `tests/pi-status-route-rights.test.ts` | `GET /:id` expects the wider read right. |
| `tests/report-route-rights.test.ts` | Expected rights follow the shared headings. A route can list more than one section for its full-rows check. |
| `tests/rbac-permission-catalog.test.ts` | Lists the new migrations, drops Clone from the screen-only list, adds the two new screen-only rights, and allows the two renamed labels. |

## Why

Users reported that rights they had given (View only on a tab) were not enough to open a record from that tab. The sidebar lists reports by business area but the rights belong to report sections, so a user with some of a heading's rights saw only some of its reports. The Purchase row menu items need rights in the Purchase group like every other row action. Clone was removed from the screen earlier and nothing read its right any more.

## How

**Read-only links open across modules**: a link that opens a record read-only (a purchase from Quality Check or Rejected Stock, a work order or PI from the Stock lot history) now needs only the right of the screen the user is on. This copies what Order Booking already did with its Inventory read rights.

**Shared report headings**: the sections shown together under one sidebar heading open each other's reports. The backend lists them in one place (`report-rights.ts`) and the frontend menu mirrors it.

**Row menu rights**: Quality Check and Rejected Stock in the Purchase row menu follow the same pattern as Reopen Bill (migration 248): catalog entry, migration that inserts it, and a copy to the people who had the old behaviour.

## Decisions made

**The PI payments list stays closed to Inventory users.** The PI drawer also loads payments (`GET /:id/payments`). That is financial data, so only `GET /:id` was opened. A Stock-only user may see no payments in the drawer, with no error.

**One shared set of sections per heading, not one right per heading.** A single "Sales View" style right would mean changing the whole rights catalog and every role. Letting the sections of a heading open each other is a small change and keeps the existing rights.

**Supplier Purchases and the GSTR reports are left alone.** Supplier Purchases sits under Purchase and still needs Sales Income View. GSTR HSN Summary, GSTR Exports and Closing Stock still need Accounts View, so a Sales Income user does not get them.

**Migration 255 was edited in place, and 256 repeats the change.** 255 was marked screen only before it was run anywhere I know of. 256 also sets the flag, so a database that already ran the older 255 ends up the same.

**The Quality Check and Rejected Stock rights are screen only.** The APIs they lead to already check their own rights. The row menu item also needs the tab rights (Quality Check View and Enter, Rejected Stock View), so it never opens a tab the user cannot see.

## Bugs found while testing (already there before, not fixed here)

**1. The PI route-rights test table is out of date.** `tests/pi-status-route-rights.test.ts` has 2 failing cases. The table is missing `GET /:id/payments`, `POST /:id/payment` and `POST /payment-upi-apps`, and it does not list `FINAL_INVOICE_PAYMENT_ADD` on `GET /:id/payment-options`. These routes were not touched here.

**2. Three roles share the name "Tester".** The codes are `TEST`, `TEST-01` and `TESTING-01`. Rights ticked on one are easy to mistake for another, which caused confusion while checking the reports menu. This is data, not code.

## Notes

- This branch holds other staged work that is not part of this PR (migrations 246 to 254, attendance, notifications, the role access guard and similar). It is not described here.
- Rights were read from the dev database with read-only queries to check that the report rights are active and that no role holds Create PO without its Purchase Order rights.

## Next steps

- Run `npm run migrate` and restart the backend so 255 and 256 reach the database. Until then the two new rights do not exist there and nobody holds them.
- About 20 frontend screens still disable a control when the right is missing instead of hiding it (see `PR-frontend-rbac-rights-cleanup.md`).

## Test plan

**Automated tests:**
- [x] `tests/report-route-rights.test.ts`: 57 pass, 0 fail. Checks every report route against the shared headings, the Accounts access to Sundry Debtors, and the full-rows Export or Download check.
- [x] `tests/rbac-permission-catalog.test.ts` and `tests/inventory-route-rights.test.ts`: 533 pass, 0 fail (run together). Covers the new rights, the removed Clone, the screen-only list and the purchase read routes.
- [x] `tests/work-order-route-rights.test.ts`: passes with the wider read right on the two routes.
- [ ] `tests/pi-status-route-rights.test.ts`: 2 fail, both from bug 1 above. The `GET /:id` case passes.
- [x] `npx tsc --noEmit`: clean.

**Manual checks (local):**
- [x] Read-only database queries: all 34 report rights are active, and the dialog's own dependency function selects the expected rights for Create PO, Enquiry Convert and Quality Check Approve Own.
- [ ] Migrations 255 and 256 run on a database - not run, they write to the database and the user runs them.
- [ ] A Quality Check only user opening a purchase, a Stock only user opening a work order and a PI from the lot history, and an Accounts only user opening Sundry Debtors - not checked in the running app. The route-rights tests cover the right checks.
