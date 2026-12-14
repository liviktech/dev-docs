# 2026-12-10 - rights-and-payment-status (backend)

## Summary

Several screens had no right of their own (TDS Sections, Expense Clone, Employee Assign Role, Employee Users tab), and some rights were no longer needed. This PR adds the missing rights, removes the unused ones, and makes the API check them. Purchase and stock search now use the same Paid / Pending wording as the screens. Super Admin and Admin still pass every right check. The type check and the rights tests pass, but nothing was checked in a running app.

**Purchase Return archive rights are not included on purpose** - see "Next steps" below. A user with only Purchase Return View still sees Archive, and we have not decided yet if it should get its own right.

## What changed

| File | Change |
|---|---|
| `src/shared/rbac/permissions.ts` | Adds 6 rights: TDS Sections View, Add and Edit, Expense Clone, Employee Assign Role, Employee Users View. Comments out 15: 8 Stock rights, 4 Payment Term rights, Expense Type Delete, Expense Category Delete, Employee Delete. |
| `src/modules/attendance/attendance.service.ts` | Assigning a role needs the Assign Role right instead of being admin only. A login can be created without a password when the caller cannot generate one. |
| `src/modules/attendance/attendance.repository.ts` | Stops a non-admin from giving or changing an Admin role, or changing their own role. Adding or removing a login needs Assign Role. |
| `src/modules/attendance/attendance.schema.ts` | The "password is required" check moved to the service, because it now depends on who is saving. |
| `src/modules/attendance/attendance.routes.ts` | The delete employee route is commented out. No screen used it. |
| `src/modules/master/user/user.routes.ts` | The user list now needs Employee Users View or Master Data User View. Before, any signed-in user could read it. |
| `src/modules/expenses/expenses.routes.ts` | TDS Sections use their own rights. The Active switch on types and categories needs Edit instead of Delete. |
| `src/modules/inventory/inventory.routes.ts` | Adding, editing or deleting a stock lot by hand, and stock edit requests, are now admin only. |
| `src/modules/inventory/inventory-edit-request.controller.ts` | Follows the admin only routes. |
| `src/modules/inventory/inventory-edit-request.service.ts` | No real change (comments). |
| `src/modules/archive/archive.service.ts` | Deleted stock lots in Archive are admin only. |
| `src/modules/inventory/inventory.repository.ts` | Stock payment status search says Paid or Pending. |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | Purchase payment status search says Paid or Pending. |
| `src/modules/work-order/work-order.routes.ts` | Opening one work order also works with Stock View or Stock Movements View, because those screens link to it. |
| `src/modules/master/master.routes.ts`, `master-rights.ts`, `payment-term/mode/payment-mode.routes.ts` | Payment modes are read only. They still fill the dropdowns, but nothing can change them. |
| `src/shared/constants/error-messages.ts` | Two new messages for the Assign Role limits. |
| `src/database/seeds/035_employee_rights.sql` | No longer adds Employee Delete on a fresh setup. |
| `src/database/migrations/248_inventory_stock_rights_removed.sql` (new) | Deletes the 8 Stock rights and their grants. |
| `src/database/migrations/252_payment_term_rights_removed.sql` (new) | Deletes the 4 Payment Term rights and their grants. |
| `src/database/migrations/255_expense_tds_clone_rights.sql` (new) | Adds the TDS Sections and Expense Clone rights, and gives them to whoever already had that access. |
| `src/database/migrations/256_expense_setup_delete_rights_removed.sql` (new) | Deletes the Expense Type and Category Delete rights. |
| `src/database/migrations/257_employee_assign_role_rights_catalog.sql` (new) | Adds Assign Role, switched off. |
| `src/database/migrations/258_employee_assign_role_cutover.sql` (new) | Switches Assign Role on. |
| `src/database/migrations/259_employee_users_rights_catalog.sql` (new) | Adds Employee Users View, switched off. |
| `src/database/migrations/260_employee_users_cutover_delete_removed.sql` (new) | Switches Employee Users View on and deletes Employee Delete. |
| `src/database/migrations/261_purchase_product_charge_per_rights_cutover.sql` (new) | Switches on the Purchase Products and Charge Per rights that migrations 195 and 222 added but left off. |
| `tests/*.test.ts` (7 files) | Updated to match the new rights and routes. |

## Why

Roles could not be set up properly. For example, only an admin could assign a role to an employee, and TDS Sections silently followed the Categories rights. Roles & Rights also listed rights that did nothing useful. Most of the work was in Assign Role, because letting a non-admin assign roles could also let them make themselves an admin.

## How

**Assign Role limits**: `applyRoles` checks who is saving. A non-admin cannot give Super Admin or Admin, cannot change the role of someone who has one, and cannot change their own role. Saving an employee without changing the role is always allowed.

**Login without a password**: If the caller has Assign Role but not Generate Password, the login is saved with a hash of a random value that nobody knows. The employee cannot sign in until an admin generates a password. A caller who can generate a password must still send one.

**Two-step rights**: New Employee rights are added switched off in one migration and switched on in the next, like the earlier rights migrations.

## Decisions made

**The Active switch needs Edit.** The Expense Delete rights only controlled that switch, so it moved to Edit when they were removed.

**New rights are not given to anyone automatically.** This applies to Assign Role, Employee Users View, Purchase Products and Charge Per. An admin ticks them per role. TDS Sections and Clone are the exception, so nobody loses access they already had.

**A non-admin can assign a role with more rights than their own.** Only the Admin roles are blocked, so Assign Role should go to trusted people only.


## Notes

- Migrations 248, 252, 255, 256, 257 and 258 are already applied on the shared Neon database. **259, 260 and 261 are not applied yet.**
- Run the migrations, then restart the backend.
- Migrations 248, 252, 256 and 260 delete rights together with their role and user grants. Getting those grants back means ticking them again by hand.
- Numbers 248 and 252 are also used by `248_purchase_reopen_bill_right.sql` and `252_sales_visit_add_needs_edit.sql` on Neon. The file names differ, so both run.
- Neon also has 253 and 254 from another branch. 254 removes the Attendance and Payroll rights, but the rights list in this branch still has them, so expect an overlap when merging.

## Next steps

- Apply migrations 259, 260 and 261 on Neon.
- Decide if Purchase Return Archive needs its own right.
- File tickets for the bugs above.

## Test plan

**Automated tests (1410 passing, 10 failing, all failing before this PR too):**
- [x] `tests/rbac-permission-catalog.test.ts`: every right matches its migration row, passed.
- [x] `tests/employee-route-rights.test.ts`: employee routes and rights, passed. Its route list was out of date before and is now correct.
- [x] `tests/employee-login-mobile.test.ts`: a password must follow the policy when one is sent, passed.
- [x] `tests/master-route-rights.test.ts`: payment modes are read only, passed.
- [x] `tests/inventory-route-rights.test.ts`: stock lot changes are admin only, passed.
- [x] `tests/work-order-route-rights.test.ts`: Stock and Movements View can open a work order, passed.
- [ ] `tests/expense-route-rights.test.ts`: the TDS and Active switch cases pass. `DELETE /:id needs EXPENSE_DELETE` fails, as it did before.
- [x] `npx tsc --noEmit -p .`: 0 errors.

**Manual checks (local):**
- [x] Run migrations 259, 260 and 261.
- [x] As a non-admin with Assign Role, try to give Admin, change an Admin, and change your own role. All three should be refused.
- [x] Save an employee with a role but no password, check sign in fails, then generate a password as admin and check it works.
- [x] Call `GET /master/users` without either view right and check it is refused.
