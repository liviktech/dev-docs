# 2026-12-19 - employee-designation-and-production-flow (frontend)

## Summary

The employee form asked for many fields the production flow does not need, there was no screen for designations, and production dropdowns showed plain names. The work order screens also had gaps: the detail page showed little about the order, the proforma opened a different page, downtime was only editable from the list, and the progress shown outside (100%) could disagree with what was inside (drafts, QC not done).

This PR simplifies the employee form, adds a Designations page under System, shows "Name (Designation)" in dropdowns, improves the work order detail page, and reworks the progress calculation and the progress modal so they match the real state.

Type check (`npx tsc -b --noEmit`) passes. Nothing was viewed in a browser.

## What changed

| File | Change |
|---|---|
| `src/features/employees/DesignationsPage.tsx` (new) | Designations master page: add, rename, activate or deactivate, delete, with employee count. |
| `src/features/employees/EmployeeModals.tsx` | Add and edit employee form reduced to name, mobile, date of birth, designation (dropdown from the master), salary, salary type (monthly or weekly) and joining date. Role, address, gender, Aadhaar, photo and document upload removed. |
| `src/features/employees/EmployeeDirectoryTab.tsx` | Directory table and filters updated for the new fields. |
| `src/features/employees/types.ts` | Removed role and gender types and the removed fields. Added salary type, designation id, date of birth, designation active flag and employee count. |
| `src/features/employees/api.ts` | Added update and delete designation calls. Removed the role filter. |
| `src/features/employees/PayrollTable.tsx` | Role filter removed, designation column no longer falls back to role. |
| `src/features/employees/SummaryAttendanceModal.tsx` | Role filter removed. |
| `src/config/appConfig.ts` | Designations entry added under System in the navigation and the admin list. |
| `src/routes/AppRoutes.tsx` | Route for `/masters/designations`. |
| `src/features/production/pages/WorkOrderDetailPage.tsx` | Details card above the progress cards (product, against, line, due date). Proforma number is a badge that opens the proforma modal on the same page. Downtime section with add and end downtime. Shift entry row actions moved to the kebab menu. Finish is blocked while a downtime is open. |
| `src/features/production/progress.ts` | Progress is now (produced + in stock) / (2 x total). Drafts are not counted. Rejected pieces count as done. Replaces the old "sent to QC" stage. |
| `src/features/production/components/WorkOrderProgress.tsx` | Progress modal reworked: one solid overall bar with the percentage, and per shift a Pieces made column, a Progress bar (100% for that shift's own pieces, 0% for a draft), a Share of order percentage and a status chip. |
| `src/features/production/types.ts` | `sentToQcQuantity` replaced by `inStockQuantity`. Added `proformaId`. Employee option now has a `label`. |
| `src/features/production/components/DowntimeModal.tsx` | Prop type narrowed so the detail page can open it with the data it has. No behaviour change. |
| `src/features/production/components/QcBatchCard.tsx` | Employee dropdown shows the label with designation. |
| `src/features/production/pages/ShiftEntryPage.tsx` | Operator and helper dropdowns show the label with designation. |

## Why

The employee page was asked to keep only the fields production needs, with one designation master and a weekly or monthly salary choice. The progress change came from the work order list showing 100% while entries were still drafts or not yet in stock, which was misleading.

## How

**Progress**: Two stages, Produced and In stock, each counted in pieces. Only submitted entries count as produced. An entry counts as in stock once QC completes it. The overall percentage is 100% only when everything is in stock. Old work orders with no shift entries that were completed count as fully stocked.

**Progress modal**: The top bar shows the overall percentage in one colour. Each shift row has its own bar that is full for its own quantity, and a separate Share of order percentage so the shift shares add up to the order.

**Dropdown labels**: The backend sends a ready label, "Name (Designation)", and the screens just show it.

## Decisions made

**Per shift bar is always full for a submitted entry.** It shows that the shift's own quantity is done, not how far QC has got. The status chip shows the QC stage instead.

**Designations sit under System, not a master data group.** There was no suitable master data section in the navigation.

**Payroll is not changed beyond removing role.** Salary type is saved but payroll does not use it yet.

## Notes

- The employee form depends on the matching backend change in this branch.
- Nothing was opened in a browser, so layout of the modal and the new page is not visually checked.

## Next steps

- Check the progress modal and the Designations page visually.
- Use salary type in payroll when payroll work starts.

## Test plan

**Automated tests (no automated tests added):**
- [x] Type check `npx tsc -b --noEmit`: passes.

**Manual checks (local):**
- [ ] Designations page, employee form, work order detail page and progress modal were not opened in a browser. Only the type check covers them.
