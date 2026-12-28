# 2026-12-19 - ui-modals-dn-sidebar (backend)

## Summary

Updates the `items.diameters` feature registry display label, description, and action labels from **Nominal Diameter (DIA)** to **Diameter Nominal (DN)** so Roles & Rights and Tenant Feature Management match the frontend sidebar and item master naming. No database migrations, API routes, or permission keys changed.

## What changed

| File | Change |
|---|---|
| `src/shared/constants/feature-registry.ts` | Updated `items.diameters` label to `Diameter Nominal (DN)`, description to `Finished goods diameter nominal (DN) in mm`, and action labels (`view`, `create`, `edit`) to reference `Diameter Nominal (DN)`. |

## Why

Aligns backend feature registry metadata with the frontend rename from `Nominal Diameter (DIA)` to `Diameter Nominal (DN)` (matching `Pressure Nominal (PN)` and `Standard Dimension Ratio (SDR)`).

## How

**Metadata-only rename**: Only human-readable `label` and `description` strings changed on the `items.diameters` entry. The feature key (`items.diameters`), route path (`/items/diameters`), and permission keys (`MASTER_DATA.DIAMETER.VIEW`, `CREATE`, `EDIT`) are unchanged.

## Test plan

**Automated tests (typecheck passing):**
- [x] `npm --prefix pvc-plastic-backend exec -- tsc -p pvc-plastic-backend/tsconfig.json --noEmit`: passed with 0 errors.

**Manual checks (local):**
- [ ] Not checked live against a running server — verify the Roles & Rights matrix displays `Diameter Nominal (DN)`.
