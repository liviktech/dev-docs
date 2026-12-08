# 2026-12-05 - bugs-md-fixes (frontend)

## Summary

Three screens loaded far more than they needed. PI Status, Work Orders and Production Plan each fetched the whole production scan list. The role editor fetched every right in one call. Send to Tally made twelve requests, one per record type. The backend now pages the scan list and the rights list and has one Tally endpoint for all kinds, so this PR moves the screens over to them. Everything was checked with the type check only, not live in the app, and the Playwright suite was not re-run.

## What changed

| File | Change |
|---|---|
| `src/features/production-scan/api.ts` | `fetchScanList(workOrderIds = [])` calls `/production-scan` with the ids and `limit=200` and returns the `items`. |
| `src/features/production-scan/queries.ts` | `scanListQueryOptions(workOrderIds)` puts the sorted ids in the query key. |
| `src/features/pi-status/components/pi-status-table.tsx` | Asks for the scan list of the rows on the page only, and only when there are rows. |
| `src/features/production-plan/production-plan-panel.tsx` | Same: scan list for the visible work orders only. |
| `src/routes/work-orders.tsx` | Same: scan list for the visible work orders only. |
| `src/features/roles/api.ts` | `fetchRights` reads pages of 100 until it has every right. |
| `src/features/roles/queries.ts` | `useRights` is cached for 5 minutes. |
| `src/features/tally/api.ts` | New `fetchTallyReadyAll`, one call to the ready endpoint with no `kind`. |
| `src/features/tally/queries.ts` | New `tallyReadyAllQueryOptions`. |
| `src/features/tally/send-view.tsx` | One query replaces the twelve. The records are grouped by their `kind`, and loading follows that one query. |

## Why

The backend fixes for BUG-33, BUG-34 and BUG-35 in `bugs.md` changed what these endpoints return, so the screens had to follow. The real work was keeping the screens showing the same data after paging.

## How

**Scan list**: each screen sends the ids of the work orders it is showing, so a page of 200 is always enough, and the list is only fetched when there is at least one row.

**Rights**: the role editor still gets every right. It just reads them in pages and keeps the result for 5 minutes.

**Tally**: the tabs, counts and totals are built from the one list by grouping on `kind`, so the screen looks the same as before.

## Notes

- The frontend needs the matching backend change. `GET /production-scan` now returns `{ items, totalCount, page, limit }`, and the old array shape is gone.

## Test plan

**Automated tests:**
- [x] Type check (`tsc --noEmit`): no errors.

**Manual checks (local):**
- [ ] PI Status, Work Orders, Production Plan, Roles editor and Send to Tally in the browser: not checked live.
- [ ] Playwright suite (`rubine-e2e-tests`): not re-run, needs a live backend and migration 224.
