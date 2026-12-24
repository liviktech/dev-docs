# 2026-12-16 - production-work-order (frontend)

## Summary

The five old manufacturing screens are replaced by two screens under Production: Work Order (extruder and pipe production) and QC. The unit of measure screen now has only Name and Value, opening stock has a unit dropdown, and status is changed with the same toggle across master and admin lists.

## What changed

| File | Change |
|---|---|
| `src/features/production/` (new) | Work Order page with Extruder Production and Pipe Production tabs, QC page with Pending and Moved to stock tabs, forms, API and types |
| `src/features/manufacturing/` (deleted) | Old manufacturing screens |
| `src/config/appConfig.ts`, `src/routes/AppRoutes.tsx`, `src/types/navigation.ts`, `src/components/layout/Sidebar.tsx` | New Production menu and routes. Old `/manufacturing` links redirect to `/production` |
| `src/features/auth/permissions.ts`, `src/features/super-admin/SuperAdminTenantFeaturesPage.tsx` | New production permissions and pages |
| `src/features/dashboard/pages/DashboardPage.tsx`, `hooks/useDashboardData.ts` | Links and cards point to the new screens, removed the fixed extruder line list |
| `src/utils/production.ts` | Removed helpers only the old screens used |
| `src/components/shared/StatusToggle.tsx` (new) | Shared active or inactive switch |
| `src/features/items/pages/UomsPage.tsx` | Form has Name and Value. Table has Name, Value, Status and Actions |
| `src/features/items/pages/ItemsPage.tsx`, `BrandsPage.tsx`, `src/features/admin/UsersPage.tsx`, `RolesPage.tsx`, `src/features/employees/EmployeeDirectoryTab.tsx` | Use the shared status toggle |
| `src/features/items/api.ts`, `types.ts`, `components/ItemCreateModal.tsx`, `components/ItemDetailsTab.tsx`, `src/services/masterApi.ts` | Removed unit type, decimals and weight |
| `src/features/inventory/api.ts`, `components/OpeningStockModal.tsx` | Added a required unit dropdown from the unit master |

## Why

The production screens follow the new plant flow. The unit screen is cut down to the fields the team uses, and one status control keeps the lists consistent.

## How

**Production screens**: they reuse the existing filter tabs, header buttons and data table. Tabs and buttons show based on the user's permissions.

**Status toggle**: one click changes the status. The old Activate and Deactivate menu entries and confirm popups are removed.

**Opening stock unit**: the item's own unit is picked by default and the rate label shows the selected unit.

## Decisions made

**No confirm popup on status change**, to match how the Items page already worked.

**Full access users cannot be toggled**, the switch is disabled for them.

## Test plan

**Automated tests (no test suite, type check, lint and build only):**
- [x] `npm run typecheck`: passed.
- [x] `npm run lint`: 0 errors, 98 warnings.
- [x] `npm run build`: passed, with the chunk size advisory.
