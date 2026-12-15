# 2026-12-14 - reports-rbac-customer-rename (backend)

## Summary

Report routes checked one right per section. Each of the 24 reports now has its own View and Download right (49 rights with Save Stock Figure). Existing roles and users keep the access they had. Error messages, notifications, archive details and right names now say "Customer" instead of "Party".

**Swagger docs and dev seed scripts still say "Party" on purpose.** End users do not see them.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/269_remove_reports_export_rights.sql` (new) | Holders of Export get Download, then Export is removed |
| `src/database/migrations/270_reports_per_report_rights_catalog.sql` (new) | Adds the per report rights, inactive |
| `src/database/migrations/271_reports_per_report_rights_cutover.sql` (new) | Copies old section access to the new rights, then removes the section rights |
| `src/database/migrations/272_customer_rights_labels.sql` (new) | Renames "Party" in right names and descriptions |
| `src/database/migrations/277_reports_purchase_register_right.sql`, `278_reports_purchase_register_cutover.sql` (new) | Rights for the Purchase / ITC Register |
| `src/modules/report/report-rights.ts`, `report.routes.ts`, `sales-income/sales-income-report.routes.ts` | Every route asks for the right of its own report |
| `src/shared/rbac/permissions.ts` | New catalog entries and labels |
| `src/shared/constants/*`, notifications, archive, party, proforma invoice, tally | "Party" to "Customer" in messages |
| `tests/report-route-rights.test.ts`, `tests/rbac-permission-catalog.test.ts` | Updated for the new rights |

## Why

Admins need to control each report on its own.

## How

**Route guards**: View opens a report. Download is also needed to fetch every row at once.

**Shared filter lists**: they open for anyone who can view one of the reports that use them.

**Backups**: migrations 269 and 271 save every removed assignment in backup tables.

## Decisions made

**Purchase / ITC Register access.** Whoever has GSTR-1 HSN Summary View or Download gets the matching register right, because both came from the old Accounts right.

**Repeated migration numbers.** 269 to 272 are used twice after merging `dev`. Migrations are tracked by file name, so they were not renamed.

## Bugs found while testing (already there before, not fixed here)

**1. 7 tests in `tests/` fail.** `dev` alone has the same failures (dashboard route rights, expense delete, `list-paging-schemas.test.ts`, PI reminders).

**2. The test run does not exit by itself.** It needed `--test-force-exit`.

## Notes

- Run `npm run migrate`.
- `npm test` only runs tests under `src`. Run `tests/` separately.

## Test plan

**Automated tests (1587 passing, 7 failing as on `dev`, 19 todo):**
- [x] `npm test`: 120 of 120 pass
- [x] `tests/**/*.test.ts`: 1467 pass, 7 fail as on `dev`, 19 todo
- [x] `tsc --noEmit`: passes
- [x] In-memory Postgres: 400 random roles and users keep the same access after 269 to 271, and 278 matches HSN Summary rights

**Manual checks (local):**
- [ ] API calls against a real database with different roles. Not done, covered by the route rights tests
