# 2026-12-02 - stock-fewer-api-calls (frontend)

## Summary

The Stock screen made extra API calls on load: a separate `/inventory/summary` call for the four cards, and an `edit-requests?status=ALL` call that was not needed for the table. It also showed an Edit Request column, an Actions column and an "Edit Requests" header button, and the last column was sticky. This PR removes those columns, the header button and the extra calls, and makes the cards read their numbers from the lots response. The Stock table now loads with one call (`/inventory/lots`).

Checked with `npx tsc --noEmit` (clean). The numbers on the cards were not compared before and after in the running app. The Network tab was checked by the user on the Stock page, which is how the stray Purchase edit-requests call was found.

**Edit and Delete of a stock lot from the table, and the Stock Edit Requests dialog, are not available from the Stock screen any more on purpose** - see "Decisions made" below. This was a request, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/inventory/stock-tab.tsx` | Removed the Actions column, the Edit Request column and the sticky last column. Removed the `useLotEditRequests` call and the `useInventorySummary` call. The cards now read `lotsQuery.data.summary`. Removed the `onOpenEditRequests` prop and the imports and variables only those parts used. |
| `src/features/inventory/types.ts` | Added an optional `summary` field to `InventoryLotsPage`. |
| `src/routes/inventory.tsx` | Removed the Stock "Edit Requests" header button, its dialog and open state, and the pending count that fed it. The Purchase edit-requests fetch now runs only when the Purchase tab is open. |

## Why

The user asked to simplify the Stock screen: take out the Actions and Edit Request columns, the header Edit Requests button and the sticky last column, and stop the extra API calls. The other inventory tabs (Purchase Return, Rejected Stock, Quality Check, Purchase) already get their card numbers in the same response as the rows, so Stock was the odd one out with its own summary call.

## How

**Cards from the lots response**: the lots call now returns a `summary` next to the rows and `statusCounts`. `stock-tab.tsx` reads it from there. The card loading state follows the lots loading state.

**Same card rules**: the numbers still follow the header date range only, not the tab, search or product filter. That is done on the backend, see `PR-backend.md`.

**Stray Purchase call**: `inventory.tsx` is shared by every inventory screen. It fetched the Purchase edit requests (for the Purchase header badge) whatever tab was open, which is the `edit-requests?status=ALL` call seen on the Stock page. It is now enabled only when `openTab === "purchase"`. The Purchase tab's own query for the same data is unchanged.

**Cache refresh kept**: every place that refreshed the summary also refreshes the lots query, so the cards still update after receive, edit, delete and approve.

## Decisions made

**Removed the Edit Request column with the call.** The column only showed data from `useLotEditRequests`. Without the call it would always say "No pending requests", which would mislead. So the column went with the call, and so did the dialog wiring that only the column and the header button opened.

**Kept the summary endpoint and hook.** `useInventorySummary` and `fetchInventorySummary` are still used by the mobile (PWA) stock tab, so they are untouched.

**Did not touch the edit dialogs.** `lot-group-edit-dialog.tsx` and `receive-stock-dialog.tsx` still raise edit requests when someone submits an edit. They do not fire on page load.

## Notes

- The mobile (PWA) stock tab still has its "Edit requests" button and pending badges, and still calls `useLotEditRequests`. It was not part of this change.
- `lot-edit-requests-dialog.tsx` is no longer opened from the desktop Stock screen. Nothing else imports it now, and the file was left in place on purpose (it can be deleted later if nobody needs it).
- The summary is now worked out on every page, sort, search or tab change, not only when the date range changes (see `PR-backend.md`).
- Other changes in the same commit (enquiry form, sales visits, lookup) are separate from this work and not covered here.

## Test plan

**Automated tests (no test cases for this screen, type check only):**
- [x] `npx tsc --noEmit` in the frontend: clean, no errors.

**Manual checks (local):**
- [x] Stock page Network tab (checked by the user): the `summary` call is gone, and `edit-requests?status=ALL` was traced to the Purchase fetch in `inventory.tsx`, which is now limited to the Purchase tab.
- [ ] Reload the Stock page after the last change and confirm no `edit-requests` call appears - not re-run by me.
- [ ] Compare the four card numbers with the old values for the same date range - not run.
- [ ] Open the Purchase tab and confirm the Edit Requests button and its count still show - not run.
- [ ] Receive, edit or delete a lot and confirm the cards refresh - not run.
