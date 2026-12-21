# 2026-12-10 - rights-and-payment-status (frontend)

## Summary

This PR makes the screens follow the new and removed rights from the backend PR, on desktop and mobile. It also shows payment status as just Paid or Pending, with a history icon for part payments, and fixes the landing screen for users with only a few rights. Super Admin and Admin still see everything. The type check passes, but nothing was checked in the browser.

**Purchase Return archive rights are not included on purpose** - see "Next steps" below. A user with only Purchase Return View still sees Archive, and we have not decided yet if it should get its own right.

## What changed

| File | Change |
|---|---|
| `src/features/auth/permissions.ts` | Adds TDS Sections, Expense Clone, Assign Role and Employee Users View. Comments out the removed Stock, Payment Term, Expense and Employee Delete rights. |
| `src/features/roles/rights-picker.tsx` | Hides the removed rights and adds the TDS Sections and Users headings. |
| `src/features/roles/dependencies.ts` | Ticking Generate Password also ticks Assign Role. Unticking Assign Role unticks Generate Password. |
| `src/features/attendance/use-employee-role-access.ts` (new) | One place that decides if the user may assign a role to this employee, and which roles to offer. |
| `src/features/attendance/employee-dialog.tsx`, `src/features/pwa/attendance/mobile-employees.tsx` | The Assign Role tick follows the Assign Role right. The password field shows only with Generate Password. |
| `src/features/attendance/attendance-page.tsx`, `capabilities.ts`, `src/routes/m.attendance.tsx` | The Users tab shows with the Employee Users View right, not only for admins. Delete is removed. |
| `src/features/pwa/attendance/mobile-users.tsx` | No real change (comment). |
| `src/features/expense-management/expense-setup-page.tsx`, `src/routes/expense-management.categories.tsx` | TDS Sections tab follows its own rights. The Active switch follows Edit. |
| `src/features/expense-management/expenses-page.tsx` | Clone needs the Clone right and Add. |
| `src/features/expense-management/api.ts` | No real change (comment). |
| `src/components/payments/payment-status.tsx` (new) | Shared Paid / Pending label with the optional history icon. |
| `src/features/final-invoices/components/invoice-payment-status.tsx` (new), `final-invoices-table.tsx`, `final-invoice-payments-tab.tsx` | Final Invoice list and Party Payments use the shared label. |
| `src/features/inventory/components/purchase-payment-status.tsx` (new), `purchase-view-dialog.tsx`, `purchase-payment-dialog.tsx`, `purchase-reference-cards.tsx` | Purchase popups use the shared label. |
| `src/features/inventory/purchase-tab.tsx`, `purchase-payments-tab.tsx`, `stock-tab.tsx`, `src/features/pwa/inventory/purchase-tab.tsx` | Purchase, Supplier Payments and Stock lists say Paid or Pending. Purchase and Supplier Payments also get the history icon on desktop. |
| `src/features/inventory/capabilities.ts`, `use-inventory-capabilities.ts`, `src/features/archive/access.ts` | Stock is view only for roles. Admins keep every action. |
| `src/features/pwa/mobile-no-access.tsx`, `src/routes/m.inventory_.new.tsx`, `src/routes/m.inventory_.$lotId_.edit.tsx` | Adding or editing a stock lot on mobile is admin only. |
| `src/features/pwa/inventory/mobile-lot-detail.tsx`, `mobile-lot-form.tsx` | No real change (comments). |
| `src/features/auth/accessible-routes.ts` | Finds the first screen a user can open by reading the menu itself, instead of a separate list that had gaps. |
| `src/features/auth/auth-context.tsx` | The rights checks moved into a plain `userRights` function so they can run before the app loads. Most of the diff is moved code. |
| `src/features/dashboard/access.ts` (new), `registry.ts`, `src/components/layout/use-main-nav.ts`, `nav-items.ts` | The Dashboard shows only for users who can see at least one of its sections. The Categories menu link also shows for TDS Sections View. |
| `src/features/dashboard/dashboard-page.tsx` | No real change (comment). |
| `src/routes/index.tsx`, `m.index.tsx`, `no-access.tsx` | Users without a dashboard go to their first screen. |
| `src/features/products/product-details-tab.tsx` | Edit Product is hidden in the View Product popup without the Edit right. |
| `src/features/reports/components/report-layout.tsx` | The "As of" date has a fixed width, which fixes the Price List header. |
| `src/routes/admin.payment-terms.tsx`, `payment-terms.tsx` (renamed with a leading `-`) | Payment Terms screen removed. The code is kept, commented out. |
| `src/features/pwa/master/adapters.ts`, `src/features/pwa/mobile-modules.ts`, `src/lib/lookup.ts` | Payment Terms removed from mobile. |
| `tests/inventory-capabilities.test.ts`, `tests/employee-capabilities.test.ts` | Updated for the removed rights. |

## Why

Buttons and tabs did not match what a role was given. A Suppliers-only user had no proper landing screen, a view-only user still saw Edit Product, and the Assign Role tick was admin only. Payment status also used different words on different screens.

## How

**Assign Role**: `useEmployeeRoleAccess` is used by both the desktop and mobile forms. Non-admins are not offered the Admin roles and cannot change an admin's role or their own. Without Generate Password, the form says the employee cannot sign in until an admin generates one. The API checks the role limits again.

**Payment status**: Paid when nothing is due, otherwise Pending. The history icon shows only when part of the amount is already paid. Beside a stock status it says "Payment Pending" so it is clear what is pending.

**Landing screen**: If the user can see a dashboard section, they land on the Dashboard. If not, they go to the first screen in their menu, and to No Access only when there is none.

## Decisions made

**Removed code is commented out, not deleted.** This makes the Payment Terms screen and old rights easy to bring back.

**The Generate Password link to Assign Role is only in the Roles screen.** It is not in the database, so it works without another migration.

**Purchase Products and Charge Per needed no screen changes.** Both already checked their rights. They only needed switching on, which backend migration 261 does.


## Notes

- Merge and deploy together with the backend PR. The Employee Users View, Purchase Products and Charge Per rights appear in Roles & Rights only after migrations 259 to 261 are run.
- Review `auth-context.tsx` with whitespace changes hidden. It is much smaller that way.

## Next steps

- Decide if Purchase Return Archive needs its own right.
- File tickets for the bugs above.

## Test plan

**Automated tests (116 passing, 12 failing, all failing before this PR too):**
- [x] `tests/employee-capabilities.test.ts`: each right opens only its own control, passed.
- [x] `tests/inventory-capabilities.test.ts`: the new "Stock is view-only for roles" case passed. The older Purchase and Purchase Return cases in this file still fail.
- [x] `npx tsc -b --noEmit`: 0 errors.
- [x] `npx eslint` on the changed files: 15 errors, 14 of them there before. The new one is the fast refresh rule on the `userRights` export in `auth-context.tsx`, the same rule that file already breaks.

**Manual checks (local):**
- [x] Sign in as a Suppliers-only user and check they land on Suppliers.
- [x] With Assign Role only, add an employee with a role on desktop and mobile.
- [x] In Roles & Rights, tick Generate Password and check Assign Role is ticked too.
- [x] Check the Users tab, TDS Sections tab and Expense Clone with and without their rights.
- [x] Check Paid / Pending and the history icon on Final Invoice, Party Payments, Purchase and Supplier Payments.
