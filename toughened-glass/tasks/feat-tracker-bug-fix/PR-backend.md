# 2026-12-02 - stock-lots-with-summary (backend)

## Summary

The Stock screen needed two calls to draw itself: `/inventory/lots` for the rows and `/inventory/summary` for the four cards. This PR makes the lots response also carry the card totals, so the frontend needs only one call. The numbers are worked out exactly as before and still follow the date range only.

Checked with `npx tsc --noEmit` (clean). The endpoint was not called live to compare the new `summary` with the old `/inventory/summary` output.

## What changed

| File | Change |
|---|---|
| `src/modules/inventory/inventory.service.ts` | `listLots` now also reads the inventory summary for the `startDate` and `endDate` of the request and returns it as `summary`. The rows query and the summary query run together with `Promise.all`. |

`inventory.repository.ts`, `inventory.controller.ts` and `inventory.routes.ts` have no change.

## Why

The other inventory screens return their card numbers in the same response as the list. Stock was the exception. Merging the two calls removes one round trip on every load and keeps the cards and rows from the same moment.

## How

**Same query, new place**: the service calls the existing `getInventorySummary` repository function with only the date range. No SQL was changed.

**Cards ignore the filters**: the summary is given only `startDate` and `endDate`, not the status tab, search or product filter. So the cards behave the same as when they came from `/inventory/summary`.

**Parallel**: the rows query and the summary query are started together, so the response time is about the slower of the two, not the sum.

## Decisions made

**Kept `GET /inventory/summary`.** The mobile (PWA) stock tab still calls it, so the route, controller and service function stay.

**Summary on every request.** The summary is worked out on every lots request (page, sort, search, tab), not only when the date range changes. It is two small aggregate queries. If this turns out slow on a big table, it can be skipped when only the page changes.

## Notes

- Other changes in the same commit (lookup, sales visit) are separate from this work and not covered here.

## Test plan

**Automated tests (no test cases for this endpoint, type check only):**
- [x] `npx tsc --noEmit` in the backend: clean, no errors.

**Manual checks (local):**
- [ ] Call `GET /inventory/lots?view=table&startDate=...&endDate=...` and compare `summary` with `GET /inventory/summary` for the same range - not run.
- [ ] Change the status tab and search, and confirm `summary` stays the same for the same date range - not run.
