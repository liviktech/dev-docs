# 2026-12-14 - multi-tenant-feature-management (backend)

## Summary

This PR implements complete multi-tenant data isolation and a centralized tenant-wise feature, dependency, and business workflow management system in `pvc-plastic-backend`. Previously, `tenant_id` was only present on `core.company_profile` and `core.app_user`, JWTs did not carry `tenantId`, and ERP domain queries did not filter by tenant. All tenant-owned tables now enforce `tenant_id`, all domain queries filter by the authenticated `req.tenantId`, and Superadmin can configure modules, pages, actions, and workflow rules (such as `qc_before_dispatch`) per tenant. Existing single-tenant data (`NS Polymers`) was safely preserved and verified live against the database.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/010_multi_tenant_data_isolation.sql` (new) | Adds `tenant_id UUID NOT NULL`, foreign key to `core.tenant(id)`, and `tenant_id` indexes across all tenant-owned ERP tables; safely backfills only when a single deterministic tenant exists |
| `src/database/migrations/011_tenant_feature_management.sql` (new) | Creates `core.tenant_module_access`, `core.tenant_page_access`, `core.tenant_action_access`, `core.tenant_page_config`, and `core.feature_change_log` |
| `src/database/migrations/005_payroll_settings_and_weekly.sql`, `006_delivery_transportation_gatepass.sql`, `007_accounts_module.sql`, `008_expense_module.sql`, `009_sequence_yyyy_and_gatepass.sql` | Updated seed inserts to include `tenant_id` when the column exists so `npm run migrate` stays idempotent |
| `src/config/env.ts` | Removed hardcoded fallbacks for `CORS_ORIGIN`, `JWT_ACCESS_SECRET`, and `JWT_REFRESH_SECRET` so all three are required from `.env` |
| `src/shared/utils/auth.util.ts` | Added `tenantId?: string` to `AccessTokenPayload` and `signAccessToken` |
| `src/modules/auth/auth.service.ts` | Validates `u.tenant_id` and `t.is_active` on login and token refresh; embeds `tenantId` in signed access tokens |
| `src/modules/auth/auth.routes.ts` | Added `GET /api/v1/auth/features` protected by `authenticate` and `requireTenantContext` |
| `src/middlewares/auth.middleware.ts` | Populates `req.user.tenantId` and `req.tenantId`; added `requireTenantContext` with 30s active-tenant cache |
| `src/shared/constants/feature-registry.ts` (new) | Centralized registry of all 9 modules, 32 pages, subpages, actions, and dependencies |
| `src/shared/utils/tenant-feature.util.ts` (new) | Resolves per-tenant feature & config snapshots with 60s TTL cache and `invalidateTenantFeatureCache` |
| `src/shared/utils/feature-validator.ts` (new) | `WORKFLOW_CONFIG_SCHEMA`, `validateTenantFeatureConfig`, and `assessDisableImpact` |
| `src/middlewares/feature.middleware.ts` (new) | `requireModuleEnabled`, `requirePageEnabled` (including `readOnlyMode`), and `requireActionEnabled` |
| `src/modules/super-admin/super-admin-features.service.ts` (new) | Superadmin service for reading/updating tenant modules, pages, actions, workflow configs, impact previews, and audit history |
| `src/modules/super-admin/super-admin.routes.ts` | Added `/tenants/:id/features*` Superadmin endpoints |
| `src/app.ts` | Scoped `/api/dashboard/summary` and `/api/v1/dashboard/summary` by `tenant_id`; attached `authenticate`, `requireTenantContext`, and `requireModuleEnabled` to all tenant-scoped module routers |
| `src/modules/users/*`, `settings/*`, `master/*`, `hr/*`, `expense/*`, `production/*`, `accounts/*`, `purchase/*`, `sales/*` | Passed `req.tenantId!` from routes/controllers into services/repositories and enforced `tenant_id` filtering and insertion across 535+ SQL queries |

## Why

Before supporting tenant-wise feature customization, tenants needed strict database and query-level isolation so one company can never read or mutate another company's records. On top of that foundation, Superadmin needed a centralized, backend-enforced system to enable/disable modules, pages, actions, and workflow rules per tenant without separate codebases.

## How

**Tenant context & isolation**: `authenticate` extracts `tenantId` from the verified JWT into `req.tenantId`, `requireTenantContext` verifies the tenant is active, and all tenant-scoped SQL queries parameterize `tenant_id` from `req.tenantId` (never from request body/query).

**Hybrid feature registry**: `FEATURE_REGISTRY` defines all modules, pages, actions, and dependencies in code so it stays synced with implemented routes, while per-tenant overrides and workflow configs live in `core.tenant_*` tables and are cached in memory for 60s with immediate invalidation on Superadmin updates.

**Dependency & impact validation**: `validateTenantFeatureConfig` rejects invalid combinations (e.g., `qc_before_dispatch: 'MANDATORY'` when `manufacturing.sample` is disabled) while allowing `SHARED_SERVICE` master-page disablement with a non-blocking warning. `assessDisableImpact` checks dependent enabled pages and open transactions before disabling.

## Decisions made

**Application-level `tenant_id` filtering instead of PostgreSQL RLS.** Explicit `tenant_id` parameters in every service/repository query work cleanly with the existing `pg` connection pool without risking session-variable leakage across pooled connections.

## Notes

- Existing browser sessions issued prior to this change must re-authenticate (or refresh) to receive a JWT containing `tenantId`.
- The tenant feature cache (`tenant-feature.util.ts`) is in-memory per process; multi-replica deployments would need Redis pub/sub invalidation.

## Test plan

**Automated tests (all passing):**
- [x] `npx tsc --noEmit`: 0 TypeScript errors across the entire backend
- [x] `npm run migrate`: Migrations `001`–`011` completed with exit code 0 against the database
- [x] Live DB & JWT isolation check: Verified `signAccessToken`/`verifyAccessToken` preserves `tenantId`, `listUsers(tenantA)` returned 6 users, and `listUsers(tenantB)` returned 0 users
- [x] Live feature & dependency validation check (7/7 assertions): Verified snapshot resolution, `qc_before_dispatch` Mandatory/Not Applicable/Invalid combinations, `MISSING_MANDATORY_DEPENDENCY` rejection, `SHARED_MASTER_PAGE_DISABLED` warning, and `assessDisableImpact`

**Manual checks (local):**
- [x] Verified `Settings -> Payroll Settings` (`hr.payroll_settings`) and `Login` (`login_name: 9988776655`) against the running backend
