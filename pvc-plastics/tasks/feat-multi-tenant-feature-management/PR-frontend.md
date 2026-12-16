# 2026-12-14 - multi-tenant-feature-management (frontend)

## Summary

This PR integrates tenant-wise feature and workflow enforcement into `pvc-plastic-frontend`, adds the Superadmin **Features & Workflows** management UI (`/super-admin/features`), switches standard ERP login to 10-digit mobile number + password, and implements Rubine Glass-style page entrance animations and a tenant-branded ring loader across the application.

## What changed

| File | Change |
|---|---|
| `src/features/auth/TenantFeatureContext.tsx` (new) | Fetches `GET /api/v1/auth/features` for authenticated users and exposes `isModuleEnabled`, `isPageEnabled`, `isPageReadOnly`, `isActionEnabled`, `getPageConfig`, and `refreshFeatures` |
| `src/App.tsx` | Wraps `<AppRoutes />` with `<TenantFeatureProvider>` inside `<AuthProvider>` |
| `src/features/auth/AuthContext.tsx` | Exports `AuthContext` so `Loader` can safely read tenant branding |
| `src/features/auth/Can.tsx` | Updated `ProtectedRoute` (`moduleKey`, `pageKey`) and `<Can>` (`actionKey`) to enforce tenant feature availability before user RBAC checks |
| `src/components/layout/Sidebar.tsx` | Filters `SIDEBAR_GROUPS` and child pages using `isModuleEnabled` and `isPageEnabled` |
| `src/features/super-admin/superAdminApi.ts` | Added API client methods for tenant features, disable impact preview, module/page/action/config updates, and audit history |
| `src/features/super-admin/SuperAdminTenantFeaturesPage.tsx` (new) | Superadmin UI with tenant selector, `Modules & Pages` (collapsible cards, read-only toggles, dependency details), `Actions` (master-detail table), `Business Workflows` (`qc_before_dispatch` stage preview & boolean rules), `Audit History`, and Disable Impact Preview modal |
| `src/features/super-admin/SuperAdminLayout.tsx` | Added `Features & Workflows` nav item, fixed sidebar viewport scroll (`h-screen overflow-hidden`), and `.content-reveal` route transition wrapper |
| `src/routes/AppRoutes.tsx` | Added `/super-admin/features` and `/super-admin/tenants/:tenantId/features` routes |
| `src/features/auth/LoginPage.tsx` | Updated normal login to 10-digit numeric Mobile Number + Password |
| `src/features/super-admin/SuperAdminTenantsPage.tsx` | Enforced 10-digit numeric-only input on mobile number field; updated table loading state to use `<Loader />` |
| `src/index.css` | Added `.loader-brand-ring` and `.content-reveal` / staggered table-row keyframes with `prefers-reduced-motion: reduce` support |
| `src/features/super-admin/TenantLogo.tsx` | Added `onError` image fallback to two-letter company initials |
| `src/components/shared/Loader.tsx` | Replaced generic spinner with the spinning amber brand-ring loader displaying the tenant's logo or two-letter initials fallback, centered inside `<main>` when `fullHeight` is set |
| `src/layouts/RootLayout.tsx` | Wrapped `<Outlet />` in keyed `.content-reveal` container and added `[transform:translateZ(0)]` on `<main>` for viewport-centered `fullHeight` loaders |

## Why

Superadmin needed a dedicated workspace to configure per-tenant modules, pages, actions, and business workflows without managing separate codebases, and the ERP frontend needed to reflect those settings in navigation, routes, and actions. Additionally, page transitions and loaders were updated to match the Rubine Glass UX pattern with tenant-specific branding.

## How

**Tenant feature hydration**: `TenantFeatureProvider` loads `/auth/features` on login/session hydration; `Sidebar`, `ProtectedRoute`, and `<Can>` check tenant availability before RBAC permissions.

**Page animations & branded loader**: `RootLayout` and `SuperAdminLayout` key `<Outlet />` by `location.pathname` with `.content-reveal` so only the main content animates on navigation while the sidebar stays fixed. `Loader` reads `tenantLogoUrl` and `tenantName` from `AuthContext` (with prop overrides for Superadmin pages) and falls back to `getCompanyInitials()` if no logo is set or if the image fails to load.

## Test plan

**Automated tests (all passing):**
- [x] `npx tsc --noEmit`: 0 TypeScript errors
- [x] `npm run build` (`tsc -b && vite build`): Production bundle built cleanly (`✓ 2180 modules transformed`)

**Manual checks (local):**
- [x] Verified Superadmin `Features & Workflows` page, fixed sidebar scroll, and branded `<Loader />` centering in the browser
- [x] Verified normal mobile-number login (`9988776655`) and tenant-branded loader on ERP pages
