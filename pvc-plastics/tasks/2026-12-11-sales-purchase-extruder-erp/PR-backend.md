# 2026-12-11 - sales-purchase-extruder-erp (backend)

## Summary

The `pvc-plastic-backend` repo only had an initial health check server with no database schema or business modules. This PR builds the full PostgreSQL (Neon) schema and Express 5 REST API for two pillars: commercial **Sales and Purchase** workflows modeled after Eyegen (`quotation -> sales order -> FEFO allocation -> delivery order -> GST invoice -> receipt` and `RFQ -> supplier quotation -> purchase order -> GRN quarantine/QC release -> bill -> payment -> return`), plus **Extruder and PVC Plastics Manufacturing** modeled after Knits (`resin/chemical/color intake stock -> extruder batch -> submit -> atomic approval -> wastage and reversal`). It also wires `/api/dashboard/summary` and `/api/v1/dashboard/summary` to live Postgres aggregates and recent extruder activity.

Checked live: `npm run migrate` and `npm run seed` ran cleanly against the configured Neon database, `npm run build` compiled cleanly, and end-to-end API smoke tests exercised CRUD, state transitions, atomic stock deduction, and reversal flows before temporary test rows were cleaned up.

**Legacy employee, payroll, attendance, and generic QC endpoints were not built on purpose** - the scope was narrowed strictly to Dashboard, Sales, Purchase, and Extruder Manufacturing to match the frontend navigation.

## What changed

| File | Change |
|---|---|
| `.gitignore`, `package.json`, `package-lock.json` | Updated dependencies (`pg`, `zod`, `cors`, `dotenv`, `express` 5, `tsx`) and scripts (`migrate`, `seed`, `build` copying SQL migrations to `dist/database/migrations`). |
| `src/server.ts`, `src/app.ts` (new) | Split app creation (`app.ts`) from process startup (`server.ts`), added CORS config, `/api/health`, `/api/dashboard/summary`, `/api/v1/dashboard/summary`, error handler, and `/api/v1` router mounts. |
| `src/config/env.ts`, `src/config/database.ts` (new) | Added env validation (`PORT`, `DATABASE_URL`, `DATABASE_POOL_MAX`, `CORS_ORIGIN`, `NODE_ENV`) and `pg.Pool` setup with OID 1082 date parser returning `'YYYY-MM-DD'` strings. |
| `src/database/migrations/001_schema.sql` (new) | Added `core`, `master`, `inventory`, `crm`, `purchase`, and `sales` schemas, tables, indexes, and `core.next_document_number()` sequence function. |
| `src/database/migrations/002_production_extruder.sql` (new) | Added `production` schema: lookups (`brand`, `chemical`, `color`, `size`, `extruder_line`, `wastage_type`), `color_consumption_standard`, `material_stock`, `material_intake`, `production_record`, `extruder_detail`, `wastage_record`, and `audit_log`. |
| `src/database/migrate.ts`, `src/database/seed.ts`, `src/database/seedProduction.ts` (new) | Added sequential SQL migration runner and idempotent seeders for document sequences, UOMs, warehouses/locations, items, charges, terms, resin/chemical/color baselines, recipe standards, and opening material stock. |
| `src/shared/*` (new) | Added typed `AppError` hierarchy (`error.middleware.ts`, `app-error.ts`), Zod `validateBody` / `validateQuery` middlewares, `withTransaction()`, `sendSuccess` / `sendCreated`, `generateDocumentNumber()`, shared `party.helper.ts` for customer/supplier CRUD, and `document-charges.ts` totals calculator. |
| `src/modules/master/master.routes.ts` (new) | Added `/api/v1/master` endpoints for UOMs, items, charges, terms, locations, company profile, and stock lots. |
| `src/modules/sales/*` (new) | Added customer master and ledger (`customer`), `quotation`, `sales-order`, `delivery-order`, `sales-invoice`, and `sales-receipt` routes and transactional services under `/api/v1/sales`. |
| `src/modules/purchase/*` (new) | Added `supplier`, `rfq`, `purchase-order`, `goods-receipt`, `purchase-bill`, `purchase-payment`, and `purchase-return` routes and transactional services under `/api/v1/purchase`. |
| `src/modules/production/*` (new) | Added `/api/v1/production` controller, Zod validation schemas, repository, service, and routes covering lookups, recipes, material stock/intake, extruder CRUD, `submit`, `approve`, `reject`, `reverse`, wastage, and audit logs. |
| `dist/server.js` | Rebuilt compiled output from TypeScript build. |
| `.claude/` (new) | Local Claude configuration folder (kept untracked or local per workspace setup). |

## Why

The backend needed full Postgres persistence and transactional guarantees for both Eyegen-style commercial document chains (inventory lots, FEFO allocations, GST invoicing, quarantine QC) and Knits-style PVC extruder batch tracking (recipe pigment check, atomic raw material deduction on approval, and non-destructive reversal).

## How

**Shared helpers instead of duplicated CRUD**: Customer and supplier address/bank/profile handling lives in `src/shared/utils/party.helper.ts`, and document GST/charge/round-off math lives in `src/shared/utils/document-charges.ts`, reused across `sales` and `purchase` services.

**Advisory locks on stock balance updates**: All `production.material_stock` and `inventory.inventory_balance` mutations run inside `withTransaction()` and take `pg_advisory_xact_lock` before checking and updating quantities so concurrent approvals or dispatches cannot drive stock negative.

**Immutable approved extruder batches**: Once `POST /api/v1/production/extruder/:id/approve` succeeds (`status = 'APPROVED'`, `is_approved = TRUE`), `PATCH` and `DELETE` reject edits. Corrections go through `POST /api/v1/production/extruder/:id/reverse`, which inserts a linked `REVERSAL` record and restores `RESIN`, `CHEMICAL`, and `COLOR` stock atomically.

**Recipe pigment deviation check**: Creating or updating an extruder batch checks configured color dosing in `production.color_consumption_standard` against total raw weight (`bagCount * bagWeightKg + looseWeightKg`) and stores variance metadata for supervisors before approval.

## Decisions made

**Sequential queries on transaction `PoolClient`.** Instead of `Promise.all` inside transactions, queries execute sequentially on each `client` so a single failed query does not poison parallel queries on the same Postgres connection.

**Explicit SQL parameter casts.** Reused `$n` placeholders in Postgres queries (such as `CASE` checks paired with column inserts/updates) are explicitly cast (`$n::varchar`, `$n::uuid`, `$n::date`) to avoid Postgres `42P08` ambiguous parameter type errors.

**Raw SQL with `pg` and Zod instead of an ORM.** Matches the clean modular repository/service structure without heavyweight ORM overhead while keeping complex lock, CTE, and rollup queries transparent.

## Notes

- Database credentials live locally in `.env` and are gitignored.
- Developer setup and API reference documentation created for this repo was moved to `dev-docs/pvc-plastics/setup/01-backend-setup-and-api.md`.
- Synthetic smoke test records inserted during live verification against Neon were deleted afterward so only seed data remains.

## Test plan

**Automated tests (build passing; custom E2E API smoke suite passed before cleanup):**
- [x] `npm run build`: `tsc` compiled with 0 errors and copied SQL migrations to `dist/database/migrations`.
- [x] `npm run migrate`: Executed `001_schema.sql` and `002_production_extruder.sql` cleanly against Neon PostgreSQL.
- [x] `npm run seed`: Seeded UOMs, locations, items, sequences, and extruder baseline lookups/recipes/opening stock.
- [x] Temporary end-to-end API smoke tests (executed against running server + Neon DB): verified full Sales flow, Purchase flow, and Extruder create -> submit -> approve -> reverse -> insufficient-stock `409` guard with exit code 0 before deleting temporary scripts and synthetic rows.

**Manual checks (local):**
- [x] Verified `/api/health`, `/api/dashboard/summary`, `/api/v1/sales/*`, `/api/v1/purchase/*`, and `/api/v1/production/*` responses while testing locally with the Vite frontend.
