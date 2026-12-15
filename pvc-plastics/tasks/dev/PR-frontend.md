# 2026-12-12 - rbac-hr-payroll-and-ui-polish (frontend)

## Summary

This PR implements authentication and RBAC screens (`LoginPage`, `UsersPage` with create/edit/delete, `RolesPage`, `ManageRoleRightsPage`), full-page Sales and Purchase document flows (including Pick Lists and Delivery Order gatepass/vehicle dispatch via `DispatchTransportModal`), and the Employees module (Directory, Shift Attendance, Monthly/Weekly Payroll, and `PayrollSettingsPage`). It also applies app-wide UI polish: charcoal/amber theme in `src/theme.css`, plain compact `StatCard` KPIs, stronger table borders, fixed Tailwind v4 `FormField` width/padding overrides so horizontal filter dropdowns stay on one line, smaller `Button` sizes, larger Add Employee modal with equal footer buttons, and icon-only table row actions across all modules.

Everything was checked with `npm run typecheck`, `npm run lint`, and `npm run build` after the final edits. **The screens were not clicked through against a live running backend in a browser during this session**, so visual layout and live API interactions still need a quick browser pass.

**Machine/market allowances, salary advances, the Employees Report button, and a separate Transportation sidenav page were left out or removed on purpose** based on user requirements to keep payroll focused on Monthly/Weekly calculation and keep dispatch/gatepass inside Delivery Orders.

## What changed

| File | Change |
|---|---|
| `src/theme.css`, `src/App.tsx`, `src/layouts/RootLayout.tsx`, `src/components/layout/Navbar.tsx`, `src/components/layout/Sidebar.tsx` | Updated theme palette to charcoal primary (`#161618`) and amber accent (`#f59e0b`), added `AuthProvider` wrapping and user sign-out card in sidebar, and updated sidebar permission filtering. |
| `src/config/appConfig.ts`, `src/routes/AppRoutes.tsx`, `src/types/navigation.ts` | Added `ProtectedRoute` guards, `/login`, `/employees`, `/payroll-settings` (`PayrollSettingsPage` in sidenav), `/admin/users`, `/admin/roles`, `/admin/roles/:roleId/rights`, and full-page Sales/Purchase routes. |
| `src/components/ui/FormField.tsx`, `src/components/ui/Button.tsx`, `src/components/ui/Table.tsx` | Replaced unconditional `w-full` / `py-2` / `bg-app-surface` defaults in `FormField` with `buildControlClass` so compact dropdown widths work in Tailwind v4; reduced `Button` padding/text sizes (`sm`, `md`, `lg`); darkened `Table` header and row divider borders (`border-slate-300`, `divide-slate-200`). |
| `src/components/common/StatCard.tsx` | Removed colored left accent borders so KPI cards are plain, and reduced padding, icon box (`h-7 w-7`), and value font sizes. |
| `src/components/shared/DataTable.tsx`, `src/components/shared/Pagination.tsx`, `src/components/shared/SearchToolbar.tsx`, `src/components/shared/RowActionsMenu.tsx`, `src/components/shared/DateRangeFilter.tsx` (new), `src/components/shared/DocumentStepper.tsx` (new) | Added `Array.isArray(data)` guard in `DataTable` (fixing `data.map is not a function` on Users), strengthened table/pagination borders, converted `RowActionsMenu` primary cell action to icon-only with tooltip, and added date range and document stepper components. |
| `src/features/auth/*` (new), `src/services/apiClient.ts` | Added auth context, login screen, `Can` permission wrapper, token refresh interceptor, and `PERMISSIONS` map (including `ADMIN.USER.DELETE`). |
| `src/features/admin/*` (new) | Added `UsersPage.tsx` (fixed nested `/users` response unwrapping in `api.ts`; added create, edit username/employee code/profile/Director edit, delete user with confirmation, and icon-only row actions), `RolesPage.tsx` (icon-only row actions), and `ManageRoleRightsPage.tsx`. |
| `src/features/employees/*` (new) | Added `EmployeesPage.tsx` (removed `REPORT` button and added connected charcoal folder-style tabs), `EmployeeDirectoryTab.tsx`, `EmployeeModals.tsx` (`maxWidth="4xl"` and matching `size="sm"` `min-w-[100px]` footer buttons), `AttendanceTab.tsx`, `MarkAttendanceModal.tsx` (single-line filter/bulk toolbar), `SummaryAttendanceModal.tsx`, `EmployeeAttendanceDetailsModal.tsx`, `PayrollTab.tsx`, `PayrollTable.tsx`, `GeneratePayrollModal.tsx` (clean bordered table with only Base Salary, Present, Days, Absent, LOP, and Gross Salary), `EditPayrollModal.tsx`, and `PayrollSettingsPage.tsx` (Monthly/Weekly cycle and Week Start Day). |
| `src/features/sales/*`, `src/components/commercial/*`, `src/utils/commercial.ts`, `src/utils/amountInWords.ts` (new) | Migrated Sales pages to full-page form/detail views, added Pick Lists, and added `DispatchTransportModal.tsx` + gatepass/vehicle fields in `DeliveryOrdersPage.tsx`, `DeliveryOrderFormPage.tsx`, and `DeliveryOrderDetailPage.tsx` (keeping Transportation inside Delivery Orders rather than a separate sidenav tab). |
| `src/features/purchase/*` | Migrated Purchase pages to full-page form/detail views and updated `GoodsReceiptDetailPage.tsx` line-item table actions to icon-only buttons. |
| `src/features/manufacturing/*` | Kept horizontal filter dropdowns compact in `ExtruderFilters.tsx`, `WastagePage.tsx`, and `MaterialStockPage.tsx`; converted table row actions to icon-only in `ExtruderDayWiseTable.tsx` and `RecipesSetupPage.tsx`. |

## Why

The frontend needed role-based access control, full user management (create, edit username/code, delete), Employee/Attendance/Payroll management with configurable Monthly or Weekly calculation, gatepass and vehicle details during Delivery Order dispatch, and consistent compact UI styling (single-line dropdowns, visible table borders, plain compact KPI cards, smaller buttons, and icon-only table row actions).

## How

**Tailwind v4 FormField width and padding fix**: In Tailwind CSS v4, `w-full` and `py-2.5` appear after `w-36` / `w-44` / `py-1.5` in the generated stylesheet, causing compact filter selects and inputs across Employees and modals to stretch to 100% width and wrap onto new lines. `buildControlClass` in `FormField.tsx` inspects `className` and omits conflicting default width, padding, text-size, and background classes when the caller specifies them.

**Users page response unwrapping and edit/delete**: The backend `/users` endpoint wraps `{ data, pagination }` inside `sendSuccess`, so `adminUsersApi.list` now unwraps nested `payload.data` and computes `totalPages` when missing. `UsersPage.tsx` also includes `DataTable` array safety, full user editing (`employeeCode`, `loginName`, `fullName`, `email`, `password`, and `refreshUser()` when editing the signed-in user), and user deletion via `ConfirmDialog`.

**Payroll cycle configuration**: `PayrollSettingsPage.tsx` persists `payrollCycle` (`MONTHLY` or `WEEKLY`) and `weekStartDay` via `/hr/payroll/settings`. `PayrollTab.tsx`, `PayrollTable.tsx`, and `GeneratePayrollModal.tsx` read the active cycle and switch between a month picker (`YYYY-MM`) and a 7-day week selector (`DD MMM - DD MMM YYYY`) while showing only Base Salary, attendance days, LOP, and Gross Salary.

**Icon-only table actions**: Table row action buttons in `RowActionsMenu.tsx`, `UsersPage.tsx`, `RolesPage.tsx`, `ExtruderDayWiseTable.tsx`, `RecipesSetupPage.tsx`, and `GoodsReceiptDetailPage.tsx` now render compact icon buttons with `title` and `aria-label` attributes, matching `EmployeeDirectoryTab.tsx` and `PayrollTable.tsx`.

## Decisions made

**Kept Transportation inside Delivery Orders instead of adding a separate Transportation sidenav item.** Creating `TransportationPage.tsx` was skipped so Delivery Orders remains the single place for dispatch, challans, gatepasses, and vehicle details.

**Used the dark charcoal folder-tab variant (`from-zinc-700 via-zinc-800 to-brand-primary` with a 4px `brand-primary` base bar) for Employees tabs.** This matches the charcoal and amber palette in `src/theme.css`.

**Removed unused Employee report, salary advance, and machine/market allowance modals.** Because `tsc -b --noEmit` checks all files in `src/`, leaving unreferenced files that imported removed `hrApi` methods caused TypeScript errors, so those unused files were deleted after moving `AttendanceSummaryRow` to `types.ts`.

## Notes

- `oxlint` reports 56 pre-existing warnings (`react(set-state-in-effect)` and `react(only-export-components)`) across the codebase with 0 errors.
- `vite build` notes a chunk-size advisory for the main JS bundle (`890.52 kB`).

## Test plan

**Automated tests (`typecheck`, `lint`, and `build` passing after final edit; no unit/E2E suite configured):**
- [x] `npm run typecheck` (`tsc -b --noEmit`): passed with 0 errors.
- [x] `npm run lint` (`oxlint`): passed with 0 errors and 56 pre-existing warnings across 155 files.
- [x] `npm run build` (`tsc -b && vite build`): passed (`dist/assets/index-CKeg_OX1.css`, `dist/assets/index-CevzpOuE.js`).

**Manual checks (local):**
- [ ] Open Employees (Directory, Attendance, Payroll), Payroll Settings, Users (create/edit username/delete), Roles, Sales Delivery Orders (dispatch gatepass/vehicle modal), and Manufacturing filters in a running browser to visually verify layout and live API calls - not run in a browser in this session.
