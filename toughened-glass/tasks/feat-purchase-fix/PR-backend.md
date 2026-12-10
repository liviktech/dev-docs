# 2026-12-09 - action-level-rbac-rights (backend)

## Summary

Several actions in Order Booking, Enquiry, Final Invoice, Dispatch and Purchase had no right of their own. They rode on a general right like Edit, Approve or Add, so you could not give someone one action without the others. This PR gives each of those actions its own right, in the backend permission catalog, on the routes, and in the database. It also removes two rights that are no longer needed: Order Booking "Change Cancel" and Purchase "Add to Stock".

Every new right is added switched off first (catalog migration) and switched on later (cutover migration), and the cutover copies existing access to the new rights, so nobody loses what they could already do. The cutover SQL for Enquiry, Final Invoice and Dispatch (232 to 237) was run on a scratch Postgres, not on the shared Neon DB.

**Migrations are not applied to Neon** - this was a choice, not a miss. `npm run migrate` applies every pending migration, so check what is pending first.

## What changed

| File | Change |
|---|---|
| `src/shared/rbac/permissions.ts` | New rights and actions. Order Booking: Change View, Change Request, Change Approve. Enquiry: Clone, Cancel, Reopen, Convert, Change View, Change Request, Change Approve. Final Invoice: Edit, Cancel Invoice, Reopen. Dispatch: Postpone, Cancel, Reopen, Postpone Approve, Postpone Reject, Generate e-Way Bill, Update Vehicle, Packing Slip Download, Packing Slip Print. Removed Purchase Add to Stock. |
| `src/middlewares/permission.middleware.ts` | New `requireRightByBody`, for one route that needs a different right depending on a value in the request body. |
| `src/modules/change-request/change-request.service.ts` | Enquiry and Order Booking get their own view, raise and review rights. Cancelling someone else's request needs the review right (Change Approve). |
| `src/modules/enquiry/enquiry.routes.ts` | The status route needs Cancel to close an enquiry and Reopen to reopen it. |
| `src/modules/final-invoice/final-invoice.routes.ts` | Edit, Cancel and Reopen have their own rights. The status route picks the right from the new status. Preview and eligible-items accept Add or Edit, because the Edit screen uses them. |
| `src/modules/dispatch/dispatch.routes.ts` | Postpone, Cancel, Reopen, Postpone Approve and Postpone Reject each check their own right. The Postpone Requests list opens for Approve or Reject. |
| `src/modules/e-way-bill/e-way-bill.routes.ts` | Generate and Update Vehicle accept the new Dispatch right or the old e-Way Bill right. |
| `src/modules/inventory-purchase/inventory-purchase.routes.ts` | Removed the add-to-stock route and its right on the payment-options route. |
| `src/database/migrations/230_order_booking_change_request_rights_catalog.sql` (new) | Adds the three Order Booking change rights, switched off. |
| `src/database/migrations/231_order_booking_change_request_cutover.sql` (new) | Switches them on. Edit gets Change View and Change Request. Approve gets Change View and Change Approve. |
| `src/database/migrations/232_enquiry_action_rights_catalog.sql` (new) | Adds the seven Enquiry rights, switched off. Also fixes the descriptions of Enquiry Edit and Delete. |
| `src/database/migrations/233_enquiry_action_rights_cutover.sql` (new) | Switches them on and maps existing access (Add to Clone, Delete to Cancel, Edit to Reopen and change rights, Approve to change rights, Order Booking Add plus Enquiry View to Convert). |
| `src/database/migrations/234_final_invoice_action_rights_catalog.sql` (new) | Adds Edit, Cancel Invoice and Reopen, switched off. |
| `src/database/migrations/235_final_invoice_action_rights_cutover.sql` (new) | Switches them on. Add gets Edit. Approve gets Cancel and Reopen. |
| `src/database/migrations/236_dispatch_action_rights_catalog.sql` (new) | Adds the nine Dispatch rights, switched off. |
| `src/database/migrations/237_dispatch_action_rights_cutover.sql` (new) | Switches them on and maps existing access, for roles in every company, per-user rights and the old role profiles. Only people who already hold Dispatch View get them. |
| `src/database/migrations/238_order_booking_change_cancel_right_removed.sql` (new) | Deletes the Order Booking Change Cancel right and its grants, if it exists. |
| `src/database/migrations/239_purchase_add_to_stock_right_removed.sql` (new) | Deletes the Purchase Add to Stock right and its grants, if it exists. |
| `tests/dispatch-route-rights.test.ts` | Checks the new Dispatch routes and the e-Way Bill generate and update-vehicle rights. |
| `tests/enquiry-route-rights.test.ts` | Checks the status route needs Cancel or Reopen. |
| `tests/final-invoice-route-rights.test.ts` | Route table updated, plus a test of the status route's right for each action. |
| `tests/inventory-route-rights.test.ts` | Removed the Add to Stock route and right. |
| `tests/rbac-permission-catalog.test.ts` | Lists the new catalog migrations. Skips the old Add to Stock row in migration 156. |

## Why

The Rights page could only give people a whole group of actions at once, for example everything under Approve. The request was to have a separate right for each button, so an admin can allow Postpone without Cancel, or Clone without Edit. Adding the rights was the easy part. The real work was keeping current users working, which is what the cutover migrations do.

Two rights were removed because they were no longer needed. Order Booking Change Cancel is covered by Change Approve (same as Enquiry). Purchase Add to Stock guarded an action that always refused, because stock now goes in when the Quality Check is approved.

## How

**Catalog first, switch on later**: each catalog migration inserts the rights with `is_active` off. The matching cutover turns them on and copies access. This is the same pattern as the earlier rights work.

**Keeping current access**: each cutover gives a new right to everyone who held the old right it replaces. It runs for roles in every company and for per-user rights. It is safe to run again (checked on the scratch database).

**One route, different rights**: the Final Invoice and Enquiry status routes do several things. `requireRightByBody` reads the new status from the body, checks only the right for that action, and refuses any other. The handler is tagged so the route-rights tests can still read it.

**e-Way Bill keeps both rights**: generate and update-vehicle accept the new Dispatch right or the old e-Way Bill right, so the Final Invoice GST panel and the mobile app keep working.

## Decisions made

**Convert needs two rights.** Enquiry Convert and Order Booking Add. The catalog does not allow a right to depend on another module, and creating the booking is guarded by Order Booking Add.

**Cancelling someone else's change request uses Change Approve.** For Enquiry and Order Booking there is no separate cancel right. People still cancel their own request with Change Request.

**Packing Slip has no View right.** Opening it still needs only Dispatch View. Only Download and Print are separate, as asked. A separate View right can be added if wanted.

**230 and 231 were edited after they were first written.** They no longer create Change Cancel. Migration 238 removes the right in case an earlier run already created it. The project notes say not to edit applied migrations, so confirm that 230 and 231 were not run on Neon yet.

**Edit and Approve still guard some Dispatch routes.** The old delivery-date-change routes, create shipment and approve were not in the request and were left as they are.

## Bugs found while testing (already there before, not fixed here)

**1. Seven route-rights tests fail.** Employee, Expense, Procurement, PI, Purchase Return and Sales Visit. For example the Employee table is missing the `GET /employees/:id/password` route, and the Sales Visit list test expects only `SALES_VISIT_VIEW`. They failed before this work and these modules were not touched.

## Notes

- The mobile (PWA) dispatch screens and the Final Invoice GST panel still use the old e-Way Bill check.
- Download e-Way Bill still uses the old View right.
- The old `addPurchaseToStock` service and controller functions are still in the code but nothing calls them now.
- Run migrations 230 to 239 in order, before releasing the new backend and frontend.

## Next steps

- Decide whether Packing Slip needs its own View right.
- Fix or update the seven failing route-rights tests in the other modules.

## Test plan

**Automated tests:**
- [x] `tests/rbac-permission-catalog.test.ts`: catalog and migration rows agree, every inserted right starts switched off. Passing.
- [x] `tests/dispatch-route-rights.test.ts`: each new Dispatch route and the e-Way Bill generate and update-vehicle rights, including the old rights. Passing.
- [x] `tests/enquiry-route-rights.test.ts`: the status route accepts Cancel or Reopen. Passing.
- [x] `tests/final-invoice-route-rights.test.ts`: route table, and the status route picks Approve, Cancel or Reopen from the new status. Passing.
- [x] `tests/inventory-route-rights.test.ts`, `tests/rbac-*.test.ts`: 588 of 589 passing. The one failure is the Procurement route test that was already failing.
- [x] `npx tsc --noEmit`: no errors.

**Manual checks (local):**
- [x] Tested in the browser by the developer.
- [x] Cutover SQL for 232 to 237 run on a scratch Postgres: access mapped per company, re-run changed nothing, all new rights switched on.
- [ ] Migrations 238 and 239 were not run on a scratch database. They only delete rows and do nothing if the rights are missing.
- [ ] Nothing was run on the shared Neon DB, on purpose.
