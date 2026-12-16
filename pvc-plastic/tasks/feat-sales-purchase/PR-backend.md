# 2026-12-15 - sales-proforma-gst-einvoice (backend)

## Summary
The sales module gains a **Proforma Invoice** flow (party + admin approval, then Sales Order conversion), **e-Invoice (IRN) and e-Way Bill** support, a mobile-number **forgot-password (OTP)** flow, and richer company details. The unused **Pick List** module is removed, and a Delivery Challan now requires an approved sales invoice. Party (customer/supplier) queries are now scoped by `tenant_id`, and the e-Way Bill is raised from the dispatch (delivery order) rather than the sales invoice. `npx tsc --noEmit` passes. Migrations `014`-`017` have **not** been run against a database in this change set, and no automated tests were added.

## What changed

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/database/migrations/014_sales_proforma_invoice.sql` (new) | `sales.proforma_invoice` and its line table, with party/admin approval stages. Idempotent. |
| `src/database/migrations/015_company_details_and_password_reset.sql` (new) | Adds brand name, CIN, MSME, ISO, UPI id/name to `core.company_profile`; adds `core.password_reset` (OTP and reset token stored hashed). |
| `src/database/migrations/016_proforma_advance.sql` (new) | `advance_amount` on proforma invoices (request only; receipts stay on the sales order). |
| `src/database/migrations/017_gst_einvoice_eway_bill.sql` (new) | `sales.gst_einvoice`, `sales.gst_ewaybill`, `sales.gst_api_log`. One live IRN and one live e-Way Bill per invoice (partial unique indexes). |
| `src/database/migrations/003_auth_rbac_and_eyegen_commercial.sql` | Re-run safe: the purchase-bill-order backfill carries `tenant_id` and skips existing links; the `GP` sequence insert is removed (seeded by 006/009). |
| `src/modules/sales/proforma/*` (new) | Proforma CRUD, party approval, admin approval, decline, cancel, plus `PROFORMA` document sequence. |
| `src/modules/sales/sales-order/*` | New `POST /sales-orders/from-proforma/:proformaId` (`createSalesOrderFromProforma`) for a fully approved proforma; shared `assertSellableItems`; company profile read is tenant-scoped. |
| `src/modules/sales/delivery-order/delivery-order.service.ts` | A delivery order can only be created when every linked sales order has an approved (`ISSUED`) invoice (`INVOICE_NOT_APPROVED`). Detail now returns `invoices` (approved invoices of the linked sales orders) for the e-Way Bill. |
| `src/modules/sales/sales-invoice/*`, `quotation.service.ts` | Pick list link removed from invoices; line items checked with `assertSellableItems`. |
| `src/modules/sales/pick-list/*` (deleted) | Pick List routes and service removed, with `PICK_LIST` sequence, `SALES.PICK.*` permissions and the `sales.pick_lists` feature. |
| `src/shared/utils/sellable-items.ts` (new) | Shared check that all line items are active. |
| `src/shared/utils/party.helper.ts`, `customer.routes.ts`, `supplier.routes.ts` | Party list, detail, activate, tags and snapshots now take and filter by `tenantId`. |
| `src/modules/gst/*` (new) | e-Invoice and e-Way Bill: `gst.snapshot.ts` (pure validation and GST figures), service, repository, schema, controller, routes. Mounted at `/api/v1/sales/gst/invoices/:invoiceId` (status, logs, `einvoice`, `einvoice/cancel`, `ewaybill`, `ewaybill/vehicle`, `ewaybill/cancel`). Failed portal calls are stored and audit-logged. |
| `src/shared/gst/*` (new) | Provider contract, MOCK and Sandbox providers, factory (`GST_PROVIDER`), GST codes and state-code helpers, audit-log writer (credentials masked). |
| `src/config/env.ts` | `GST_PROVIDER` (default `MOCK`), `GSP_API_URL`, `SANDBOX_API_KEY/SECRET`, `NIC_EWB_*`, `NIC_EINVOICE_*`. |
| `src/shared/constants/permissions.ts`, `feature-registry.ts` | Adds `SALES.PROFORMA.*` and `SALES.GST.EINVOICE_GENERATE/CANCEL`, `EWAYBILL_GENERATE/CANCEL`; removes `SALES.PICK.*`. |
| `src/modules/auth/auth.routes.ts`, `password-reset.service.ts` (new) | `POST /auth/forgot-password`, `/verify-otp`, `/reset-password` (10-digit mobile, 6-digit OTP, OTP emailed via nodemailer). |
| `src/modules/settings/company.routes.ts` (new), `settings.routes.ts` | `/settings/company` for company details; `PROFORMA` sequence label added, `PICK_LIST` removed. |
| `src/modules/master/master.routes.ts` | Company profile now returns brand, CIN, MSME, ISO, UPI fields and is tenant-scoped. |
| `src/database/seed.ts` | `PROFORMA` sequence, no `PICK_LIST`; Accounts Officer gets the e-Invoice/e-Way Bill generate rights. |
| `package.json` | Adds `nodemailer` and `@types/nodemailer`. |

## Why
Sales needs a quote-to-order path with customer sign-off (proforma), statutory GST documents for issued invoices, and a safe way to recover a forgotten password. Goods should only leave on an approved invoice, and the e-Way Bill belongs to the physical movement, so it is raised at dispatch.

## How
- **e-Invoice / e-Way Bill:** the invoice, company profile and customer are turned into one validated snapshot, so both documents agree on parties, HSN and tax. Order is duplicate check, validation, provider call, database write. A missing GSTIN, HSN or pincode returns a plain 400 naming what to fix. Cancellation is offered within 24 hours only; an IRN cannot be cancelled while a live e-Way Bill exists.
- **e-Way Bill at dispatch:** the API stays keyed by invoice id; the UI shows it on a dispatched delivery order, one per linked invoice, pre-filled from the gatepass.
- **Tenant safety:** all new queries filter by `tenant_id`; GST routes sit behind the sales module and tenant checks.

## Decisions made
- **MOCK provider by default**: nothing reaches the government unless `GST_PROVIDER=SANDBOX` with keys and NIC logins.
- **Shared portal logins** (env), not per company as in the toughened glass app.
- **Not included**: IRN for credit/debit notes, printable e-invoice/e-way bill sheets and QR, link to delivery-order vehicle data beyond UI pre-fill.

## Notes
- Run `npm run migrate` (014-017 are new; migrations re-run on every start and are idempotent).
- Existing roles need the new `SALES.GST.*` rights granted from Role Rights; only the seeded Accounts Officer gets them automatically.

## Test plan
**Automated checks:**
- [x] `npx tsc --noEmit` (`pvc-plastic-backend`) — **Passed**
- [ ] `npm run migrate` — **Not run** for 014-017 in this change set
- [ ] Unit/integration tests not yet added (GST snapshot, proforma flow, OTP reset).

**Manual:**
- [ ] Issue an invoice, generate and cancel an e-Invoice with `GST_PROVIDER=MOCK`.
- [ ] Dispatch a delivery order, generate an e-Way Bill, update the vehicle, cancel it.
- [ ] Try to create a delivery order for a sales order with no approved invoice (expect 409).
- [ ] Forgot password: request OTP, verify, reset.

---

# Earlier in this branch

## 2026-12-15 - inventory-item-flow (backend)

## Summary
The PVC backend had no structured item master or stock modules behind it: there was no category, brand, or HSN master, no UOM bag/unit weight support, and stock could not be tracked by lot, location, or movement. This PR adds a new Items module (`items`, `categories`, `brands`, `hsn-master`, `uoms` with optional `weightKg`) and a new Inventory module (`inventory-balance`, `inventory-lot` with opening stock, `inventory-movement`, `inventory-location`, `location-type`), plus migrations 012 and 013, permissions, and feature registry entries. Opening stock and item lookups were also relaxed so any active, non-discontinued item works directly in inventory without requiring prior approval or Mfg/Exp dates. Both `npm run migrate` (against Neon PostgreSQL) and `npm run build` pass.

**Stock reservations are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/database/migrations/012_inventory_and_item_flow.sql` (new) | Adds inventory tables (location type, lots, balances, movements), master tables (category, brand, HSN master and rate history, item images, sales/purchase/inventory/quality/finance views, alternate suppliers, UOM conversions, revision links), new item columns (SKU type, status, opening stock fields), constraints, indexes, and new permission rows. Leaves `inventory_reservation` table safe for future use (see Decisions made). |
| `src/database/migrations/013_uom_weight.sql` (new) | Adds optional `weight_kg NUMERIC(12,3)` to `master.uom` with `chk_uom_weight_kg_non_negative` (`weight_kg IS NULL OR weight_kg >= 0`). |
| `src/modules/items/items.routes.ts` (new) | Mounts the items sub-routers under `/api/v1/items`. |
| `src/modules/items/item/*` (new) | Item list, detail, create, edit, import, `/items/lookup`, and workflow helpers (`item-workflow.ts`). `/items/lookup` returns all active non-discontinued items (`COALESCE(status, 'APPROVED') <> 'DISCONTINUED'`) without blocking newly created items behind an approval gate. |
| `src/modules/items/uoms/*`, `brands/*`, `categories/*`, `hsn-master/*` (new) | CRUD with activate and deactivate toggles. `uom.schema.ts` and `uom.service.ts` support optional `weightKg` per unit/bag. HSN keeps rate history; categories & HSN routes remain available at API level even though removed from active sidebar features. |
| `src/modules/inventory/inventory.routes.ts` (new) | Mounts the inventory sub-routers under `/api/v1/inventory`. |
| `src/modules/inventory/inventory-balance/*` (new) | Stock list, item-wise and lot-wise views across active locations (`listInventoryBalances`, `listInventoryBalancesByItem`). Reserved quantity reflects sales order allocations + reservations safely. |
| `src/modules/inventory/inventory-lot/*` (new) | Lot list, opening stock entry (`POST /lots/opening`), and lot tracking edits. `createOpeningInventoryLot` allows any active, non-discontinued item (removed `status !== 'APPROVED'` block), and `assertTrackingValues` no longer requires `Mfg Date` or `Exp Date` on opening stock. |
| `src/modules/inventory/inventory-movement/*` (new) | Movement list and detail (`IN`, `OUT`, adjustments, transfers). |
| `src/modules/inventory/inventory-location/*`, `location-type/*` (new) | Warehouse locations and location types with create, edit, and activate toggles. |
| `src/app.ts` | Registers the two new routers behind authentication, tenant context, and `requireModuleEnabled('inventory')` and `('items')`. |
| `src/shared/constants/permissions.ts` | Adds item, category, brand, HSN, UOM, stock, movement, and location permissions and their seed list. |
| `src/shared/constants/feature-registry.ts` | Adds the Items and Inventory modules and features (omitting `items.categories` and `items.hsn` from active UI features). |
| `src/modules/settings/settings.routes.ts` | Adds six document sequences for item codes (`FG`, `OEM`, `TRD`, `RM`, `CON`, `AST`) under "Item Master". |
| `src/modules/master/master.routes.ts` | `GET /master/uoms` now returns `weightKg`. `GET /master/items` returns all active non-discontinued items (`COALESCE(i.status, 'APPROVED') <> 'DISCONTINUED'`). |
| `src/modules/sales/sales-order/sales-order.service.ts` | FG stock lookup accepts both `FG_WAREHOUSE` and `FG` locations. |
| `src/database/seed.ts`, `src/database/seedProduction.ts` | Seeding scopes to tenant and keeps demo items and opening inventory empty by default while keeping default UOMs, location types, and locations. |

## Why
Users need to define packaging/bag weights on UOMs, create Raw Material / Finished Good items cleanly, and record opening stock immediately without extra approval or manufacturing/expiry date bottlenecks, while preserving full lot-level and location-level inventory traceability.

## How
**Immediate inventory usability (no approval block)**: While workflow endpoints (`submit`, `approve`, etc.) still exist in `item-workflow.ts`, `lookupApprovedItems` (`/items/lookup`), `GET /master/items`, and `createOpeningInventoryLot` (`POST /inventory/lots/opening`) accept all active non-discontinued items, and `assertTrackingValues` only validates `batch_tracked` if set, without requiring `Mfg Date` or `Exp Date`.

**UOM weights**: `master.uom.weight_kg` lets units like `BAG` store a standard weight per unit in kg (e.g. `25`), exposed via both `/items/uoms` and `/master/uoms`.

**Stock by lot**: Every stock balance belongs to an item, a lot, and a location. Opening stock creates the lot, balance, and movement transactionally so the movement ledger explains every balance.

**Tenant safety**: All new queries filter by `tenant_id`, and routers sit behind tenant and module checks in `src/app.ts`.

## Decisions made
- **Reservations UI/endpoints removed**: Standalone stock reservations were omitted for now while leaving `inventory.inventory_reservation` in migration `012` for future use and preserving sales order allocations.
- **No approval or Mfg/Exp gate on inventory**: Per user feedback, newly created items are immediately selectable for opening stock and stock views without waiting for multi-stage approval or entering Mfg/Exp dates.
- **Clean initial item/stock state**: Seeded demo items and stock lots were removed/cleaned from the database so users add their own catalog and opening stock.

## Notes
- Run migrations `012_inventory_and_item_flow.sql` and `013_uom_weight.sql` before starting the backend (already applied cleanly on the connected Neon DB).

## Test plan
**Automated checks:**
- [x] `npm run migrate` (`pvc-plastic-backend`) — **Passed (exit 0; migrations through `013_uom_weight.sql` completed)**
- [x] `npm run build` (`tsc` + migration copy to `dist/database/migrations`) — **Passed (exit 0)**
- [ ] Unit/integration tests not yet added for new modules.
