# 2026-12-14 - super-admin-tenant-management (backend)

## Summary

Previously, the backend only supported single-tenant authentication and had no super-admin or tenant management endpoints. This PR adds the super-admin database schema, super-admin authentication using mobile number and password, and full CRUD endpoints for managing tenants and their first admin accounts. Existing tenant user login and RBAC routes were kept untouched.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/007_multi_tenant_super_admin.sql` (new) | Idempotent migration creating `core.super_admin` and `core.tenant`, adding `tenant_id` and `mobile` to `core.app_user` (making `email` nullable), adding `tenant_id` to `core.company_profile`, and linking existing company/users as the first tenant |
| `src/modules/super-admin/super-admin.service.ts` (new) | Service layer for super-admin login (`loginSuperAdmin`), profile lookup (`getSuperAdminProfile`), listing tenants with their first admin (`listTenants`), creating a tenant + company profile + first admin user in a transaction (`createTenant`), updating tenant and first admin details (`updateTenant`), and deleting a tenant (`deleteTenant`) |
| `src/modules/super-admin/super-admin.routes.ts` (new) | Express router with Zod validation for `POST /auth/login`, `GET /auth/me`, `GET /tenants`, `POST /tenants`, `PATCH /tenants/:id`, and `DELETE /tenants/:id`, guarded by `authenticate` and `requireSuperAdmin` |
| `src/app.ts` | Registered `superAdminRouter` under `/api/v1/super-admin` |

## Why

To enable multi-tenant onboarding from a dedicated super-admin portal, where the existing company is preserved as the first tenant and new tenants can be created, viewed, edited, and deleted along with their first admin account.

## How

**Super-admin authentication**: `loginSuperAdmin` verifies credentials against `core.super_admin` using `scrypt` password hashing and issues a JWT with `role: 'SUPER_ADMIN'` via `signAccessToken`. If `core.super_admin` is empty on first login, it seeds a default super-admin (`9999999999` / `password123`).

**Transactional tenant creation & updates**: `createTenant` inserts into `core.tenant`, `core.company_profile`, and `core.app_user` (using `mobileNumber` for both `login_name` and `mobile`) inside a `BEGIN`/`COMMIT` transaction. `updateTenant` updates both `core.tenant` and `core.company_profile`, and optionally updates the first admin's `full_name`, `mobile`, `email`, and `password_hash`.

**Validation**: `super-admin.routes.ts` validates 10-digit mobile numbers, 15-character GSTIN format (when provided), email format, and minimum 6-character passwords using Zod schemas.

## Test plan

**Automated tests (type check passing):**
- [x] `npx tsc --noEmit`: passed with exit code `0` in `pvc-plastic-backend`.
