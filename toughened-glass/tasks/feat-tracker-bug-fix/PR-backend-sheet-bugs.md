# 2026-12-03 - tracker-sheet-bugs-2 (backend)

## Summary

A Quality Check line could store only one reject reason, so rejecting 1 broken and 1 wrong size sheet on the same line was not possible. A Sales Rep had no State, only a free text region. The Rejected Stock list could not be limited to one supplier. This PR adds the data and API support for all three.

Checked with `npx tsc --noEmit` (clean). The migrations and endpoints were not run against a fresh database for this write-up. The `sales_rep` `state` column was already present in the dev database when the Sales Rep save was tried.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/220_qc_reject_breakdown.sql` (new) | Adds `reject_reasons` (JSONB list of reason and pieces) to `inventory.purchase_qc_line`. Existing rejected lines get a one-entry list from their old reason. Safe to run again. |
| `src/database/migrations/221_sales_rep_state.sql` (new) | Adds a nullable `state` column to `master.sales_rep`. Safe to run again. |
| `src/modules/inventory-qc/qc.schema.ts` | Each line accepts `rejectReasons` (reason and pieces). The old single `rejectReason` still works when the list is empty. Checks that the pieces add up to the rejected total and that a reason is not repeated. |
| `src/modules/inventory-qc/qc.service.ts` | Writes and reads `reject_reasons`. The main `reject_reason` is the reason with the most sheets. The approval note and the search were updated for the new data. |
| `src/modules/inventory-rejected-stock/rejected-stock.schema.ts` | New optional `supplierCode` filter. |
| `src/modules/inventory-rejected-stock/rejected-stock.service.ts` | Filters by supplier and returns `reject_reasons` and the QC id. |
| `src/modules/master/sales-rep/sales-rep.{types,schema,service,repository}.ts` | `state` is accepted, saved and returned. |

## Why

The reason split and the State field were asked for on the screens, and both need a stored value. The supplier filter lets the Rejected Stock screen offer the same supplier dropdown the Purchase tab has.

## How

**Old data stays valid**: `reject_reason` is kept as the main reason so screens that show one reason keep working. The migration fills the new list from it.

**Old clients keep working**: if a request has no `rejectReasons`, the single `rejectReason` is turned into a one-entry list.

**Search**: the extended QC search escapes the `%` and `_` wildcards typed by the user.

## Notes

- While adding `state`, the Sales Rep query builder first produced wrong placeholder numbers, which made saving fail with "Could not save sales representative". It is fixed in this PR, so check the dollar placeholders in `sales-rep.repository.ts`.
- Run `npm run migrate` to apply 220 and 221.
- The Rejected Stock list still has only the Open and All views.

## Test plan

**Automated tests (no test files were added or run):**
- [x] `npx tsc --noEmit`: clean.

**Manual checks (local):**
- [x] Saving a Sales Rep with a State: this failed with the placeholder bug, was fixed, and the project typechecks. Not re-run in the app after the fix.
- [ ] Create a QC with two reasons on one line: not run end to end.
- [ ] Rejected Stock with `supplierCode`: not run against the API.
