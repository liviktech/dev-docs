# 2026-12-19 - employee-designation-and-production-flow (backend)

## Summary

The employee record carried many fields the production flow does not need (role, address, gender, Aadhaar, photo), and there was no master for designations, so work order and QC dropdowns showed plain names. The production flow also had gaps: draft shift entries were counted as produced and sent to QC lists, lot numbers and batch numbers could repeat after a delete, a work order stayed In progress even after all its stock was moved, and the proforma id was not returned for the detail page.

This PR simplifies the employee API, adds a designation master (edit, deactivate, delete), shows "Name (Designation)" in production dropdowns and records, and fixes the production flow issues above.

Type check (`npx tsc --noEmit`) passes. Nothing was run against a live database or in a browser.

## What changed

| File | Change |
|---|---|
| `src/modules/hr/employee.service.ts` | Employee now has name, mobile, date of birth, designation, salary, salary type (monthly or weekly), joining date and active flag. Role, address, gender, Aadhaar, photo and document fields are removed. Designation list now returns active flag and employee count. Added `updateDesignation`, `deleteDesignation`, and `listEmployeeOptions` (active employees plus anyone already recorded on a work order, labelled "Name (Designation)"). A designation must exist and be active when saved on an employee. The whole file also shows as changed in the diff because of line endings (LF vs CRLF), the real change is the list above. |
| `src/modules/hr/hr.routes.ts` | New `PATCH /designations/:id` and `DELETE /designations/:id`. Employee body schema updated to the new fields, role filter removed from the list query. |
| `src/modules/hr/attendance.service.ts` | Designation is now read from the designation master instead of the old text column. |
| `src/modules/production/production-master.service.ts` | `listEmployees` now takes the tenant and an optional work order and returns every active employee with designation. |
| `src/modules/production/production.routes.ts` | Employee options route passes the tenant id. |
| `src/modules/production/shift-entry.service.ts` | Employee options come from the shared list. Batch number is now the highest running number of the day plus one (was a count). A changed date or shift gets a fresh batch number. Coil tags are checked against existing lots and other batches before saving. `lockDraft` now goes by `locked_at` only and resets a stray QC status on a draft. |
| `src/modules/production/production.service.ts` | QC lists ignore draft entries. Moving a draft to stock is refused. Lot number is one above the highest `WO...-N` already used (was a count). Coil tags are checked against existing lots before moving to stock. QC checker and employee options show the designation. Moving the last batch to stock completes the work order. |
| `src/modules/production/work-order.service.ts` | List counts only submitted entries, and returns `inStockQuantity` in place of `sentToQcQuantity`. Detail returns `proformaId`. Operator and helper names include the designation. Finish checks moved into `checkFinishable` and shared by the Finish button and the new `completeIfAllInStock`. |
| `src/modules/inventory/inventory-rejected/inventory-rejected.service.ts` | Rejected and scrap lists ignore draft entries. |

## Why

The employee page was asked to keep only the fields production needs, with one master for designations and a weekly or monthly salary choice. While checking the production flow end to end, several numbers and screens disagreed (a draft showing as 100%, duplicate lot and coil tag errors at QC, a fully stocked work order still In progress). These are fixed here so the screens match what is really stored.

## How

**Designation master**: Designations can be renamed, made inactive, or deleted. Inactive designations cannot be picked for a new employee. The list shows how many employees use each one.

**Dropdown labels**: One shared function builds the "Name (Designation)" label for shift entry, QC and the work order detail. An employee who was recorded on a work order and later made inactive is still included for that work order, so old records still display.

**Draft entries**: Everything that feeds QC, rejected stock and the work order list now filters on `locked_at IS NOT NULL`. A draft is never counted as produced.

**Numbering**: Batch numbers and lot numbers use the highest existing number plus one, so deleting or moving an entry no longer hands out a number twice. Coil tags and lot numbers are checked for clashes and return a clear conflict message instead of a database key error.

**Auto-complete**: After a batch moves to stock, the work order is completed if every ordered piece is produced, submitted and in stock. It uses the same checks as the Finish button, so partly done orders stay open and the manual Finish still works.

## Decisions made

**Salary type is stored only.** Payroll is not wired to monthly or weekly salary yet. Payroll was said to be out of scope for now.

**Rejected pieces count as done.** A shift entry in stock counts fully toward progress even if some pieces were rejected.

**Weekly and monthly are the only salary types.** No other pay cycles were added.

## Notes

- The progress percentage is worked out on the frontend. The backend only supplies produced and in-stock quantities.
- The designation `name` and `item_code` uniqueness is still across all tenants (global). Not changed here.

## Next steps

- Wire payroll to the salary type when payroll work starts.
- Make designation name and code unique per tenant instead of global.

## Test plan

**Automated tests (no automated tests added):**
- [x] Type check `npx tsc --noEmit`: passes.

**Manual checks (local):**
- [ ] Employee create and edit, designation edit and delete, shift entry, QC move to stock and auto-complete were not run against a live database or in a browser. Only the type check covers them.
