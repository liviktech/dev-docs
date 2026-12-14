# 2026-12-05 - bugs-md-fixes (backend)

## Summary

The bug list in `bugs.md` had 19 confirmed bugs in the backend: enquiry status could be set to anything, a deleted booking left its enquiry stuck on Converted, booking rates ignored thickness and glass type, a PI could be created with any status, PI areas were multiplied by quantity twice, lots could be created with a wrong received area, a request with no body crashed the validator, work orders had no company snapshot column, the shift-wise report lost the stage name, rejecting pieces cut from an offcut did not restore the sheet, several work center filters and error messages were wrong, expense delete needed two rights, the final invoice dashboard answered in its own format, and three lists (production scan, rights, Tally ready) loaded far more than the screen needed. This PR fixes all 19 on the server. Everything was checked with the type check and the existing unit tests only, not live in the app, and the Playwright suite was not re-run.

## What changed

| File | Change |
|---|---|
| `src/modules/enquiry/enquiry.schema.ts` | The status update only accepts `OPEN` or `CLOSED` now (BUG-02). |
| `src/modules/enquiry/enquiry.service.ts` | `changeEnquiryStatus` has a transition table (Open to Closed, Approved to Open or Closed, Closed to Open). Same status is a no-op. A refused move gives `INVALID_STATUS_TRANSITION`. |
| `src/modules/order-booking/order-booking.repository.ts` | New `reopenEnquiryIfNoBookingsInTx` (BUG-12) and `findProductRateForItemSpec` (BUG-18). |
| `src/modules/order-booking/order-booking.service.ts` | Deleting a booking sets its enquiry back to Approved in the same transaction when no other booking uses it. The rate lookup uses thickness, glass type and colour first, then falls back to the old product rate. Submit refuses sizes with no rate (`ORDER_BOOKING_SIZE_RATE_REQUIRED`), except Without Material items. |
| `src/modules/proforma-invoice/proforma-invoice.schema.ts` | `status` removed from the create schema (BUG-03). |
| `src/modules/proforma-invoice/proforma-invoice.repository.ts` | A PI is always inserted as `DRAFT`. The extra `* quantity` is removed from both area sums, in the list and the detail query (BUG-15). |
| `src/modules/inventory/inventory.service.ts` | New shared `assertReceivedMatchesSheets`, used by both lot edit and lot create (BUG-25). Create also refuses an empty lot (`INVENTORY_LOT_EMPTY`). |
| `src/shared/validators/validate.middleware.ts` | When the request has no body (`req.body` is undefined in Express 5), the parsed result is set on the request instead of being assigned into nothing (BUG-19). |
| `src/database/migrations/224_work_order_company_snapshot.sql` (new) | Adds `company_snapshot JSONB` to `production.work_order` (BUG-23). Safe to run again. Not run yet. |
| `src/modules/report/production/production-report.repository.ts` | The shift-wise report now selects `stage_name AS stage_name_snapshot` (BUG-24). |
| `src/modules/work-order/work-order-inventory.service.ts` | When rejected pieces are returned to stock, pieces are sorted so a piece cut from an offcut is reversed before the piece that made that offcut (BUG-26). |
| `src/modules/master/work-center/work-center.schema.ts` | `activeOnly` is read as `"true"` or `"false"` and turned into a real boolean (BUG-27). |
| `src/modules/master/work-center/work-center.controller.ts` | `search` or `status` now switch the list to the filtered, paged path (BUG-28). |
| `src/modules/master/work-center/work-center.service.ts` | Duplicate code and duplicate name errors match the real constraint names (BUG-29). The code `HOLE` is refused on create and rename (BUG-30). |
| `src/modules/expenses/expenses.routes.ts` | The duplicate `DELETE /:id` route is removed. One route remains, behind Edit or Delete (BUG-31). |
| `src/modules/expenses/expense.controller.ts`, `src/modules/expenses/expense.service.ts` | The controller works out whether the user has the Delete right. A draft can be deleted with the Edit right. Any other status needs the Delete right. |
| `src/modules/dashboard/final-invoice/dashboard-final-invoice.controller.ts` | Now a normal handler with `next`, `sendSuccess` and the shared errors (BUG-32). |
| `src/modules/tally/tally.schema.ts`, `src/modules/tally/tally.service.ts` | `kind` is optional on `GET /tally/admin/ready`. Without it every kind comes back in one flat list, each item with its `kind`, up to `limit` of each kind (BUG-33). |
| `src/modules/production-scan/production-scan.schema.ts` | New `scanListQuerySchema` (`page`, `limit` up to 200, `workOrderIds` as a comma list of up to 200 uuids). |
| `src/modules/production-scan/production-scan.repository.ts` | New `listReleasedWorkOrdersPage` with a total count. |
| `src/modules/production-scan/production-scan.service.ts`, `production-scan.controller.ts`, `production-scan.routes.ts` | `GET /production-scan` is paged (50 by default) and returns `{ items, totalCount, page, limit }` (BUG-34). The route validates the query. |
| `src/modules/master/rights/rights.schema.ts`, `rights.routes.ts`, `rights.controller.ts` | `GET /master/rights` is always paged (50 by default, 100 at most) and takes `search`, `status` and `activeOnly` (BUG-35). |
| `src/shared/constants/error-messages.ts`, `src/shared/constants/success-messages.ts` | New messages for the work center reserved code, the refused enquiry move, unpriced sizes, an empty lot and the dashboard success. |

## Why

These come from `bugs.md`, which was checked against the code end to end before any fix. Two choices were made by the user: page the rights list (BUG-35), and use one endpoint that returns every kind for Tally (BUG-33). The real work was BUG-26 (order of the offcut reversal), BUG-18 (the rate lookup) and the two paging changes, because the screens that call them had to keep working.

## How

**Enquiry status**: the endpoint only takes Open or Closed, which is all the screen sends. Approved and Converted are set by the booking flow, not by hand.

**Booking delete**: the enquiry goes back to Approved only when it is Converted and no booking points to it, and this happens inside the delete transaction, so there is no gap.

**Booking rates**: the item's own thickness, glass type and colour pick the base rate. If no such rate exists the old product rate is used, so existing bookings still price. Without Material items stay at 0 on purpose, so submit does not complain about them.

**Lot quantity**: received area must match sheets times sheet area within the larger of 0.01 or 1 percent. Purchase and replacement flows call the repository directly and are not affected.

**Offcut reversal**: each piece gets a depth from the offcut it was cut from. Deeper pieces are reversed first, and the sort is stable so other pieces keep their order.

**Paging**: production scan accepts `workOrderIds` so a screen can ask only for the rows it shows. The rights list pages the same way as other master lists.

**Kept the same on purpose**: Tally `kind` still works as before when it is given. Purchase and replacement lot flows are unchanged.

## Decisions made

**Enquiry status is narrowed, not left open.** The old schema took any status. It now takes only what the UI already sends, so nothing in the UI breaks.

**Rights list is always paged.** The user picked paging over a "return everything" flag. The role editor reads the pages one after another.

**One Tally endpoint for all kinds.** The user picked this over twelve calls. `limit` applies to each kind, not to the whole list.

**Without Material is exempt from the rate check.** These jobs are priced 0 on purpose.

## Notes

- Migration `224_work_order_company_snapshot.sql` must be run before BUG-23 is fixed in a running system. It was not run here, as the project rule is that the user runs migrations.
- `GET /production-scan` now returns an object, not an array. Any client other than the web app would need updating.
- Creating a lot with 0 m2 and 0 sheets, or a received area that does not match the sheets, is now refused. Submitting a booking with unpriced sizes is now refused.

## Test plan

**Automated tests (94 passing):**
- [x] Backend unit tests: all 94 pass. None of them exercise the new behaviour directly.
- [x] Type check (`tsc --noEmit`): no errors.

**Manual checks (local):**
- [ ] Playwright suite (`rubine-e2e-tests`): not re-run, needs a live backend and migration 224.
- [ ] Each fix against a running server: not checked live.
- [ ] Migration `224_work_order_company_snapshot.sql`: not run, the user runs it.
