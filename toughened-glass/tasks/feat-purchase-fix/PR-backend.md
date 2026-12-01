# 2026-11-30 - qc-purchase-ui-fixes (backend)

## Summary

This PR fixes Quality Check approval failing with a 500 error across companies, updates Purchase Order queries so the Products column shows product names instead of glass types and Request Date uses the source Indent Request date, and allows cross-origin loading of authenticated attachment images. Existing lots and purchase orders continue to work without breaking single-tenant or multi-tenant data.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/213_inventory_lot_code_per_company.sql` (new) | Drops the global `uq_inventory_lot_code` index and recreates it on `inventory.inventory_lot (company_id, lot_code)` where `lot_code IS NOT NULL`. |
| `src/modules/inventory/inventory.repository.ts` | Wraps the `createLot` insert in a try/catch so PostgreSQL `23505` on `uq_inventory_lot_code` throws a `409 ConflictError` (`INVENTORY_LOT_CODE_EXISTS`) instead of an unhandled 500. |
| `src/modules/procurement/procurement.repository.ts` | Updates `PR_FROM` to join `master.product` and aggregate `COALESCE(pi.product_name_snapshot, pd.name)` for `product_names`, updates `insertPurchaseRequest` to copy `ind.request_date` from `inventory.indent_request`, and updates `PR_SELECT` to select `COALESCE(ind.request_date, doc.request_date)` as `requestDate`. |
| `src/app.ts` | Configures `helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } })` so authenticated attachment endpoints can be embedded as images across origins. |

## Why

1. **Quality Check approval failure**: `next_business_code('LOT', p_company_id => ...)` generates lot numbers per company (so two companies can both get `LOT-20261130-101` on the same day), while `uq_inventory_lot_code` was unique globally without `company_id`. Approving a Quality Check in a second company hit a `23505` duplicate key error and surfaced as a generic 500.
2. **Purchase Order Products and Request Date**: Both the Purchase Order list and the New Purchase selection table read from `PR_SELECT` / `PR_FROM`. `PR_FROM` was aggregating item/glass type names instead of `master.product` names, and `insertPurchaseRequest` omitted `request_date`, causing PostgreSQL to default every Purchase Order to `CURRENT_DATE` instead of the Indent Request's date.
3. **Quality Check photo preview**: When the frontend and backend run on different origins (for example `localhost:5173` and `localhost:5100`), Helmet's default `Cross-Origin-Resource-Policy: same-origin` header blocked `<img>` tags from loading attachment files.

## How

**Scope lot code uniqueness per company**: Migration `213_inventory_lot_code_per_company.sql` replaces `uq_inventory_lot_code` with `(company_id, lot_code) WHERE lot_code IS NOT NULL`. In `createLot`, if a duplicate `lot_code` is ever submitted within the same company, the repository catches `23505` on `uq_inventory_lot_code` and throws `ConflictError`.

**Resolve product names and indent request date on Purchase Orders**: `PR_FROM` now joins `master.product pd` on `pd.company_id = pi.company_id AND pd.code = COALESCE(pi.product_code, it.product_code)` to match `INDENT_FROM`. `insertPurchaseRequest` uses `INSERT ... SELECT ... FROM inventory.indent_request` to copy `ind.request_date`, and `PR_SELECT` reads `COALESCE(ind.request_date, doc.request_date)` so existing Purchase Orders also display their Indent Request date.

**Allow cross-origin image embedding**: `app.use(helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } }))` allows the frontend origin to render authenticated attachment responses while `cors` and `requireAuth` still enforce origin and session checks.

## Decisions made

**Use `COALESCE(ind.request_date, doc.request_date)` in `PR_SELECT` alongside copying on insert.** Instead of writing a backfill migration for existing `inventory.purchase_request` rows, `PR_SELECT` falls back to `ind.request_date` while `insertPurchaseRequest` writes the indent date on new records so sorting/filtering on `doc.request_date` stays accurate going forward.

## Test plan

**Automated tests (46 passing):**
- [x] `npm test` (`src/**/*.test.ts`): 46 tests across 6 suites passed.
- [x] `npx tsc -p tsconfig.json --noEmit`: exited with code 0.

**Manual checks (local):**
- [x] Ran `npm run migrate` against the dev database and confirmed `213_inventory_lot_code_per_company.sql` applied cleanly.
- [x] Verified Quality Check approval (`QC-20261130-101`) in a rolled-back dry run and live in the browser.
- [x] Verified `PR_SELECT` / `PR_FROM` against live `inventory.purchase_request` records and confirmed product names and indent request dates match in the browser.
