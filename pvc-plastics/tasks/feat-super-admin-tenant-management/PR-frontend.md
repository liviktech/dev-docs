# 2026-12-14 - super-admin-tenant-management (frontend)

## Summary

This PR adds a dedicated `/admin-login` page and `/super-admin` portal (Dashboard and Tenants pages) so super admins can log in with their mobile number and manage tenants. It also introduces reusable `ActionMenu` and `DetailModal` UI components and refactors the Tenants page to use the shared UI component library. Existing tenant `/login` and application routes were kept untouched.

## What changed

| File | Change |
|---|---|
| `src/components/ui/ActionMenu.tsx` (new) | Reusable kebab (`⋮`) dropdown menu using `fixed` positioning to avoid table `overflow-x-auto` clipping, with outside-click and Escape key handling |
| `src/components/ui/DetailModal.tsx` (new) | Reusable `DetailModal`, `DetailSection`, and `DetailField` components built on `Modal.tsx` for consistent 2-column detail views |
| `src/features/super-admin/superAdminApi.ts` (new) | API client for `/api/v1/super-admin` endpoints (`loginSuperAdmin`, `listTenants`, `createTenant`, `updateTenant`, `deleteTenant`) with `localStorage` token management |
| `src/features/super-admin/AdminLoginPage.tsx` (new) | Super-admin login page at `/admin-login` with 10-digit mobile number and password validation |
| `src/features/super-admin/SuperAdminLayout.tsx` (new) | Protected layout with sidebar navigation for **Dashboard** (`/super-admin/dashboard`) and **Tenants** (`/super-admin/tenants`) plus logout |
| `src/features/super-admin/SuperAdminDashboardPage.tsx` (new) | Super-admin Dashboard page with an "In Development" placeholder |
| `src/features/super-admin/SuperAdminTenantsPage.tsx` (new) | Tenants list using `Table`, `Badge`, `ActionMenu` (View, Edit, Delete), `DetailModal` for viewing tenant details, and `Modal` + `Input` for creating/editing a company and its first admin account (with `Mobile Number` instead of `Username` and `autoComplete="off"` / `new-password`) |
| `src/features/super-admin/index.ts` (new) | Barrel exports for the `super-admin` feature |
| `src/routes/AppRoutes.tsx` | Added `/admin-login` and `/super-admin/*` routes |

## Why

To provide a separate super-admin entry point (`/admin-login`) and tenant management UI matching the Add Company and View Tenant designs, while keeping UI primitives (`ActionMenu`, `DetailModal`, `Table`, `Modal`, `Badge`, `Input`) reusable across both super-admin and tenant pages.

## How

**Separate super-admin session**: `superAdminApi.ts` stores the super-admin JWT under `super_admin_token` in `localStorage` so super-admin sessions do not collide with tenant user sessions.

**Reusable UI components**: `ActionMenu` anchors its dropdown via `getBoundingClientRect()` with `fixed` positioning so it renders cleanly over scrollable tables. `DetailModal` wraps `Modal` with `DetailSection` and `DetailField` helpers.

## Test plan

**Automated tests (type check passing):**
- [x] `npx tsc --noEmit`: passed with exit code `0` in `pvc-plastic-frontend`.
