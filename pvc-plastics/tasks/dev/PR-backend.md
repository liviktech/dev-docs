# 2026-12-12 - rbac-hr-payroll-and-ui-polish (backend)

## Summary

This PR adds JWT authentication and RBAC (users, roles, permissions), full-page Sales/Purchase backend support including Pick Lists and Delivery Order gatepass/vehicle dispatch tracking, and the HR module (employee directory, Day/Night shift attendance, and configurable Monthly or Weekly payroll). It also updates user management to support editing employee code, username (`loginName`), profile fields, and deleting non-director accounts.

Everything here was verified with `npm run build` (`tsc` compilation and migration copy). **Live server API requests and database migration execution were not run in this environment**, so migrations `003` through `006` and the updated endpoints still need a live test run against Postgres.

**Machine/market allowances, salary advances, and other deductions were removed from payroll calculation on purpose** so payroll computes strictly from Base Salary, Attendance days, and LOP (Loss of Pay) for either Monthly or Weekly cycles.

## What changed

| File | Change |
|---|---|
| `src/app.ts`, `src/config/env.ts` | Added `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, and `JWT_ACCESS_TTL_SECONDS` / `JWT_REFRESH_TTL_SECONDS` env config; mounted `/api/v1/auth`, `/api/v1/users`, `/api/v1/roles`, `/api/v1/permissions`, and `/api/v1/hr` routers. |
| `src/database/migrations/003_auth_rbac_and_eyegen_commercial.sql` (new) | Added `core.role`, `core.permission`, `core.role_permission`, `core.app_user`, `core.refresh_token`, Sales Pick List tables, and commercial document extensions. |
| `src/database/migrations/004_hr_employee_payroll.sql` (new) | Added `hr` schema tables: `designation`, `employee`, `attendance`, `payroll_record`, and legacy advance/deduction tables. |
| `src/database/migrations/005_payroll_settings_and_weekly.sql` (new) | Added `hr.payroll_settings` (`MONTHLY` or `WEEKLY`, `week_start_day`) and `period_type`, `period_start`, `period_end` columns with `(employee_id, period_type, period_start)` unique index on `hr.payroll_record`. |
| `src/database/migrations/006_delivery_transportation_gatepass.sql` (new) | Added `gatepass_number`, `gatepass_date`, `driver_name`, `driver_phone`, `lr_number`, `destination`, and `transportation_remarks` to `sales.delivery_order` and seeded `GP` document sequence (`GP{YY}{SEQ}`). |
| `src/database/seed.ts` | Seeded `GP`, `PICK_LIST`, `HR_EMPLOYEE`, `HR_DESIGNATION` document sequences, RBAC permissions, Director role, and default admin user. |
| `src/middlewares/auth.middleware.ts` (new), `src/shared/constants/permissions.ts` (new), `src/shared/utils/auth.util.ts` (new), `src/shared/utils/rbac-cache.util.ts` (new) | Added JWT Bearer verification, `requirePermission`, `requireFullAccess`, scrypt password hashing, token helpers, permission catalogue (including `ADMIN.USER.DELETE`), and cached role permission lookup. |
| `src/modules/auth/*` (new) | Added login (by email, `login_name`, or `employee_code`), refresh token rotation, logout, and `/auth/me` profile endpoint. |
| `src/modules/users/users.routes.ts`, `src/modules/users/users.service.ts` (new) | Added user CRUD (`GET`, `POST`, `PATCH`, `DELETE /users/:id`), editable `employeeCode` and `loginName`, Director profile editing (role and active status locked), and self/Director delete protection. |
| `src/modules/roles/*` (new), `src/modules/permissions/*` (new) | Added custom role CRUD, permission matrix read/update endpoints, and full assignable permission listing. |
| `src/modules/hr/hr.routes.ts`, `src/modules/hr/employee.service.ts`, `src/modules/hr/attendance.service.ts`, `src/modules/hr/payroll.service.ts` (new) | Added employee directory CRUD, designations, Day/Night shift bulk attendance, `GET/PUT /hr/payroll/settings`, and simplified Monthly/Weekly payroll summary, generation, editing, and deletion (`Base Salary - LOP = Gross Salary`). |
| `src/modules/sales/pick-list/*` (new), `src/modules/sales/delivery-order/delivery-order.routes.ts`, `src/modules/sales/delivery-order/delivery-order.service.ts` | Added Sales Pick List workflow, updated Delivery Order dispatch (`POST /sales/delivery-orders/:id/dispatch`) to save/auto-generate gatepass and vehicle fields, and added `PATCH /sales/delivery-orders/:id/transportation`. |
| `src/modules/sales/*`, `src/modules/purchase/*`, `src/modules/master/master.routes.ts`, `src/modules/production/production.routes.ts`, `src/shared/*` | Wired `authenticate` and `requirePermission(...)` guards across all module endpoints and updated commercial service filters, search, and error details. |

## Why

The ERP needed user login, role-based access control, full user management (create, edit username/details, delete), HR shift attendance and simplified Monthly/Weekly payroll, and gatepass/vehicle capture during Sales Delivery Order dispatch.

## How

**Auth and RBAC**: Every protected router runs `authenticate` and checks role permissions loaded from `core.role_permission` (cached in `rbac-cache.util.ts` and invalidated when role rights change). Full-access roles (`has_full_access = TRUE`) automatically receive `FULL_ACCESS_ADMIN_PERMISSIONS` including `ADMIN.USER.DELETE`.

**User edit and delete**: `users.service.ts` allows editing `employeeCode`, `loginName` (username), `fullName`, `email`, and resetting `password` for all users (including System Director, while keeping Director role assignment and active status locked). `deleteUser` blocks deleting full-access Director accounts and the caller's own active user ID.

**Payroll settings and Monthly/Weekly calculation**: `hr.payroll_settings` holds a single global row (`id = 1`) with `payroll_cycle` (`MONTHLY` or `WEEKLY`) and `week_start_day` (`MONDAY`, `SUNDAY`, `SATURDAY`). `payroll.service.ts` runs an idempotent `ensurePayrollSchema` check on first call so the settings table and weekly columns exist even before running `npm run migrate`. In Monthly mode, `baseSalary` is the employee's monthly salary divided across calendar days in the month; in Weekly mode, `baseSalary` is prorated to 7 days (`(monthlySalary / daysInReferenceMonth) * 7`). Absent days deduct LOP and `grossSalary = max(0, baseSalary - lopDeduction)`.

**Delivery Order gatepass and vehicle details**: `delivery-order.service.ts` runs `ensureDeliveryTransportSchema` and stores `gatepass_number`, `gatepass_date`, `driver_name`, `driver_phone`, `lr_number`, `destination`, and `transportation_remarks` on `sales.delivery_order`. On dispatch, if `gatepassNumber` is empty, `generateDocumentNumber(client, 'GP')` assigns `GP{YY}{SEQ}`.

## Decisions made

**Kept legacy payroll endpoints as stub errors/empty responses in `payroll.service.ts` and removed their routes from `hr.routes.ts`.** The database tables from `004_hr_employee_payroll.sql` were left intact instead of writing a destructive `DROP TABLE` migration so existing rows are not lost.

**Added runtime schema guards (`ensurePayrollSchema` and `ensureDeliveryTransportSchema`) alongside SQL migrations `005` and `006`.** This avoids crashes if a local or staging server boots against an older database before `npm run migrate` is executed.

**Kept Delivery Orders as the single dispatch workflow instead of building a separate Transportation table or module.** Gatepass and vehicle fields live directly on `sales.delivery_order` and are captured at dispatch time.

## Notes

- Legacy `hr.salary_advance`, `hr.market_value_*`, and `hr.other_deduction` tables created in `004_hr_employee_payroll.sql` remain unused in the database.
- `dist/` build output in `pvc-plastic-backend` was updated by `npm run build`.

## Test plan

**Automated tests (TypeScript build passing; no test runner configured in `package.json`):**
- [x] `npm run build`: `tsc` compiled with 0 errors and copied SQL migrations (`001` through `006`) to `dist/database/migrations`.
- [ ] `npm run migrate` and `npm run seed`: not run against Postgres in this session.

**Manual checks (local):**
- [ ] Start backend server and test `/api/v1/auth/*`, `/api/v1/users/*` (create, edit username/code, delete), `/api/v1/hr/payroll/settings`, `/api/v1/hr/payroll/*` (Monthly and Weekly), and `/api/v1/sales/delivery-orders/:id/dispatch` with gatepass/vehicle payload - not run against a live Postgres instance here.
