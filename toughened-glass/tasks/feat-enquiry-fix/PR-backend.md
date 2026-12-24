# 2026-12-16 - enquiry-fir-stock-fixes (backend)

## Summary

This PR lets an open enquiry be deleted (it moves to the Archive and can be restored), lets a FIR piece carry a list of extra work charges, stops customer material being saved under a sales product, and changes how low stock is handled for Order Booking. A user can now submit past the block level with Submit Anyway, and the app can ask about stock before it submits. Type check and the related tests pass. Nothing here was checked against a running server.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/286_fir_item_extra_charges.sql` (new) | Adds `extra_charges` (JSON list) to `sales.fir_item`. Safe to run again. |
| `src/database/migrations/287_enquiry_delete_description.sql` (new) | Updates the text of the `enquiry_delete` right. |
| `src/modules/enquiry/enquiry.routes.ts`, `.controller.ts`, `.service.ts`, `.repository.ts` | New `DELETE /enquiries/:id` for open enquiries only. It archives first, then deletes, in one transaction. |
| `src/modules/archive/archive.specs.ts`, `archive.snapshot.ts`, `archive.service.ts` | Enquiry can be archived and restored. Cancelled enquiries are still listed as live rows. |
| `src/modules/fir/fir.schema.ts`, `fir-config.ts`, `fir-ro.repository.ts` | Saves and reads the extra charges. Hole and cutout charges are added to the six count columns. |
| `src/modules/inventory/inventory.service.ts` | Customer material must use an active Purchase Product. An old lot can still be edited if its product is not changed. |
| `src/modules/order-booking/order-booking-stock-check.ts` | Shortages now include the sizes needed. New lookup of short orders for a list of order codes. An accepted warning now also passes the block level. |
| `src/modules/order-booking/order-booking.routes.ts`, `.controller.ts`, `.schema.ts` | New `GET /order-bookings/stock-shortages` (for the table) and `GET /order-bookings/:id/stock-check` (asked before submit). |
| `src/shared/constants/error-messages.ts`, `success-messages.ts` | New messages. The "too low" message no longer says the order cannot be submitted. |
| `src/shared/rbac/permissions.ts` | Text of the Enquiry Delete right only. |
| `tests/enquiry-route-rights.test.ts`, `tests/order-booking-route-rights.test.ts` | Added the new routes and their rights. |

## Why

Users needed to remove enquiries made by mistake, ask for any extra work on a rework piece, and not be fully stopped when stock is short (an Indent Request should not hold up the order). The separate stock check also stops a low stock submit from showing as a failed request in the browser.

## How

**Enquiry delete**: the row is locked, checked to be `OPEN`, copied to the Archive and then deleted. Items go with it by cascade. Photos are not linked by a foreign key, so they stay and show again after a restore.

**FIR extra work**: the list is kept on the piece as JSON. The six hole and cutout count columns stay and are filled from the list, so the Replace Order and its route work as before.

**Stock check before submit**: the new route only reads. `PATCH /:id/status` still runs its own check, so a client that skips the new route is still refused.

## Decisions made

**Submit Anyway now works past the block level.** Before, an order below the block level was always refused. Now an accepted warning lets it through. Reviewers should confirm this is wanted.

**A separate check route, not a success reply for a refused submit.** Returning success for a refused submit was rejected, because every caller would then have to read the body to know if it failed.

## Notes

- Run the migrations (286 and 287) and restart the server before testing.
- The frontend calls the new routes, so deploy the backend first or together with it.
- A submit without an accepted warning now works out stock twice (once in the check, once in the status change).
- Saving a change to a submitted order can still reply 400 for low stock. That path was not changed.

## Test plan

**Automated tests (652 passing, 0 failing):**
- [x] `tests/order-booking-route-rights.test.ts`: every route names its right, including `GET /stock-shortages` and `GET /:id/stock-check`.
- [x] `tests/enquiry-route-rights.test.ts`: `DELETE /:id` needs Enquiry Delete.
- [x] `tests/inventory-route-rights.test.ts`, `tests/fir-route-rights.test.ts`, `tests/rbac-permission-catalog.test.ts`: pass.
- [x] `src/modules/order-booking/order-booking-stock-check.test.ts`, `src/modules/fir/fir-penalty.test.ts`: pass.
- [x] `tsc --noEmit -p tsconfig.json`: passes.
- [ ] The rest of the test suite: not run.

**Manual checks (local):**
- [ ] Delete an open enquiry, then restore it from the Archive - not run.
- [ ] Save a FIR with extra charges and check the Replace Order counts - not run.
- [ ] Add customer material under a sales product and see it refused - not run.
- [ ] Submit a short order and check the `stock-check` and `status` requests - not run.
