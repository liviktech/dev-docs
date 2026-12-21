# 2026-12-17 - credit-note-for-return (backend)

## Summary

The sales return and credit note lists could not tell the screens how many documents each tab holds, and the credit note page had no way to ask for only the returns that still have something left to credit. This PR adds the count of each status to both list responses and a `creditable` filter to the sales return list.

The backend type check passes. The new SQL was not run against a database, see the test plan.

## What changed

| File | Change |
|---|---|
| `src/modules/sales/sales-return/sales-return.repository.ts` | The list counts Open, Verified, Cancelled and All returns for the current search and dates (not the chosen status). New `creditable` filter: only verified returns where at least one line has more quantity than the credit notes (not cancelled) already take. |
| `src/modules/sales/sales-return/sales-return.schema.ts` | New optional `creditable` query value (`true`). |
| `src/modules/sales/sales-return/sales-return.service.ts` | The list response carries `statusCounts`. |
| `src/modules/sales/sales-return/sales-return.types.ts` | New `ReturnStatusCounts`. The paginated list type includes `statusCounts`. |
| `src/modules/sales/sales-note/sales-note.repository.ts` | The list counts Draft, Approved, Cancelled and All notes for the current search and the credit or debit kind (not the chosen status). |
| `src/modules/sales/sales-note/sales-note.service.ts` | The list response carries `statusCounts`. |
| `src/modules/sales/sales-note/sales-note.types.ts` | New `NoteStatusCounts`. The paginated list type includes `statusCounts`. |

## Why

The tabs on the credit note, debit note and sales return lists show a count each, and the credit note page must not offer a return that was already credited. Both need the server to say it, because the lists are paged.

## How

**Status counts**: One extra query with `COUNT(*) FILTER (WHERE status = ...)` over the same joins and the same search, before the status filter is added. So every tab shows how many it would hold for the current search, whichever tab is open.

**Creditable filter**: The same sum the return lines already use for the credited quantity (credit note lines of notes that are not cancelled), compared with the returned quantity per line. The existing check that stops a note from crediting more than what is left is unchanged, so this only hides returns from the picker.

## Decisions made

**The counts ignore the chosen status but follow the search.** If they followed the status, every other tab would show 0.

**The list response keeps its shape.** `statusCounts` is only added, nothing was renamed or removed, so the other callers of these lists are not affected.

## Notes

- `GET /sales/sales-notes` and `GET /sales/sales-returns` now run one more small query each per list call.
- The returns register report has its own query and was not changed.

## Next steps

- Report gaps found while reading the report queries (returns register without credit status, credit notes by reason with approved notes only, no use of the credit note settlement, sales analysis not deducting returns) are not fixed here.

## Test plan

**Automated tests (none added):**
- [x] `npx tsc --noEmit`: passes
- [ ] There are no tests for these modules (the backend has no test script), so none were added or run.

**Manual checks (local):**
- [ ] The count query and the `creditable` filter were not run against a database or called from the app. Only the type check covers them.
