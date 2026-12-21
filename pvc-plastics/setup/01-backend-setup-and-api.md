# PVC Plastics ERP: Backend Developer Documentation

Express 5 + TypeScript + PostgreSQL (Neon) API backing **Commercial (Sales and Purchase)** and **Knits-modeled Extruder Manufacturing** for PVC Plastics (`pvc-plastic-backend`).

---

## 1. Tech Stack

- **Runtime / Language**: Node.js + TypeScript (`src/` compiled to `dist/`)
- **Framework**: Express 5 (`express`) with `cors`
- **Database**: PostgreSQL / Neon via `pg` connection pool
- **Validation**: Zod (`zod`)
- **Dev and Build**: `tsx` (`tsx watch` / script runner), `tsc`

---

## 2. Project Setup and Scripts

### Environment Variables (`.env`)

Configured in `pvc-plastic-backend/src/config/env.ts`:

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `PORT` | No | `3001` | HTTP listen port |
| `DATABASE_URL` | **Yes** | Not set | PostgreSQL / Neon connection URI |
| `DATABASE_POOL_MAX` | No | `10` | Maximum connections in `pg.Pool` |
| `CORS_ORIGIN` | No | `http://localhost:5173,http://localhost:5174,http://127.0.0.1:5173` | Comma-separated allowed frontend origins |
| `NODE_ENV` | No | `development` | Node environment mode |

### Commands (`package.json`)

```bash
# Install dependencies
npm install

# Run all SQL migrations sequentially (src/database/migrations/*.sql)
npm run migrate

# Seed sequences, UOMs, inventory locations, master items, and extruder defaults
npm run seed

# Start development watch server
npm run dev

# Compile TypeScript & copy SQL migrations to dist/
npm run build

# Run compiled production server
npm start
```

---

## 3. Directory Architecture

```text
src/
├── app.ts                          # Express app setup, CORS, /api/health, /api/dashboard/summary, /api/v1 mounts
├── server.ts                       # Process boot & graceful startup
├── config/
│   ├── env.ts                      # Validated env config
│   └── database.ts                 # pg.Pool setup (OID 1082 DATE returned as 'YYYY-MM-DD')
├── database/
│   ├── migrate.ts                  # Sorted SQL migration runner
│   ├── seed.ts                     # Core commercial + inventory seed entrypoint
│   ├── seedProduction.ts           # PVC Extruder master lookups, recipe baseline, opening stock
│   └── migrations/
│       ├── 001_schema.sql          # core, master, inventory, crm, purchase, sales schemas
│       └── 002_production_extruder.sql # production schema (extruder, recipes, material stock, audit)
├── shared/
│   ├── errors/app-error.ts         # AppError, BadRequestError, ValidationError, NotFoundError, ConflictError
│   ├── middlewares/
│   │   ├── error.middleware.ts     # asyncHandler & centralized JSON error formatter
│   │   └── validate.middleware.ts  # validateBody / validateQuery (Zod)
│   └── utils/
│       ├── db.ts                   # withTransaction(), isUniqueViolation()
│       ├── http-response.ts        # sendSuccess(), sendCreated()
│       ├── sequence.ts             # generateDocumentNumber() via core.next_document_number()
│       ├── party.helper.ts         # Shared customer/supplier CRUD helpers
│       └── document-charges.ts     # Line/tax/charge/round-off calculations
└── modules/
    ├── master/                     # /api/v1/master
    ├── purchase/                   # /api/v1/purchase
    ├── sales/                      # /api/v1/sales
    └── production/                 # /api/v1/production
```

---

## 4. Database Schemas

### `001_schema.sql` (Commercial, CRM and Inventory Lots)

- **`core`**: `document_sequence`, `next_document_number(sequence_code)`, `company_profile`, `company_bank_account`
- **`master`**: `uom`, `item` (`FINISHED_GOOD`, `RAW_MATERIAL`, `CONSUMABLE`, etc.), `charge`, `terms`
- **`inventory`**: `location` (`RM-QUAR`, `RM-MAIN`, `FG-MAIN`, `REJ-BIN`), `inventory_lot`, `inventory_balance`, `inventory_movement`
- **`crm`**: `customer`, `customer_address`, `customer_bank_account`
- **`purchase`**: `supplier`, `supplier_address`, `supplier_bank_account`, `rfq`, `rfq_line`, `supplier_quotation`, `purchase_order`, `goods_receipt`, `purchase_bill`, `purchase_payment`, `purchase_return`
- **`sales`**: `quotation`, `sales_order`, `sales_order_allocation`, `delivery_order`, `sales_invoice`, `sales_receipt`

### `002_production_extruder.sql` (Extruder and PVC Plastics Manufacturing)

- **Lookups (`production.*`)**: `brand` (PVC Resins), `chemical`, `color` (`color_key`: `WHITE`, `BLUE`, `GREEN`, `GREY`, `OTHER`), `size` (pipe OD / compound grade), `extruder_line`, `wastage_type` (`LUMPS`, `SCRAP_WASTE`)
- **Formulation (`production.color_consumption_standard`)**: Basis weight per bag (default `25 kg`), per-color pigment dosing (`white_kg_basis`, `blue_kg_basis`, `green_kg_basis`, `grey_kg_basis`, `default_color_kg_basis`), chemical dose, yield/wastage thresholds, effective date
- **Raw Material Pool (`production.material_stock`, `production.material_intake`)**: Tracks live available `balance_kg` (`opening_kg + intake_kg - consumed_kg`) across `RESIN`, `CHEMICAL`, and `COLOR`
- **Extruder Workflow (`production.production_record`, `production.extruder_detail`, `production.wastage_record`, `production.audit_log`)**:
  - `production_type`: `'PRODUCTION' | 'SAMPLE'`
  - `status`: `'DRAFT' | 'PENDING_APPROVAL' | 'APPROVED' | 'REJECTED'`
  - `record_type`: `'NORMAL' | 'ADJUSTMENT' | 'REVERSAL'`

---

## 5. API Route Map

### System and Dashboard
- `GET /api/health` : Database health check (`SELECT 1`)
- `GET /api/dashboard/summary` and `GET /api/v1/dashboard/summary` : Live counts for Sales Orders, total inventory + raw material stock, approved extruded output, pending approvals, pending dispatches, and recent extruder batches

### Master (`/api/v1/master`)
- `GET /uoms`, `GET /items`, `POST /items`, `GET /charges`, `GET /terms`, `GET /locations`, `GET /company-profile`, `GET /stock-lots`

### Sales (`/api/v1/sales`)
- `/customers`: Customer master CRUD, activate/deactivate, `GET /:id/ledger`
- `/quotations`: Draft -> Send -> Accept/Reject/Cancel -> Convert to SO
- `/sales-orders`: Direct or quote-based SO, FEFO allocation options, Confirm and Allocate, Cancel
- `/delivery-orders`: Dispatch allocated FG lots and record inventory `DISPATCH` movement
- `/sales-invoices`: Issue GST tax invoices, track paid/balance amounts
- `/sales-receipts`: Record collections, verify bank receipts, update invoice and SO paid amounts

### Purchase (`/api/v1/purchase`)
- `/suppliers`: Supplier master CRUD and activation
- `/quotation-requests` and `/supplier-quotations`: Create RFQ, invite suppliers, record/compare quotes, accept quote -> Create PO
- `/purchase-orders`: Approve PO, linked billing/payments, short-close, cancel
- `/goods-receipts`: Receive to `RM-QUAR`, create lots, release to `RM-MAIN` (`QC_RELEASE`) or reject bay (`QC_REJECT`)
- `/bills`, `/purchase-payments`, `/returns`: Vendor GST bills, payments, returns from rejected GRN stock

### Manufacturing / Extruder (`/api/v1/production`)
- `GET /lookups`, `POST /lookups/:resource`, `PATCH /lookups/:resource/:id` (`brands | chemicals | colors | sizes | extruder-lines`)
- `GET /recipes/latest`, `GET /recipes`, `POST /recipes`, `PATCH /recipes/:id`
- `GET /materials/stock`, `GET /materials/intake`, `POST /materials/intake`
- `GET /extruder/summary` : Aggregated KPIs and day-wise rollups
- `GET /extruder`, `POST /extruder`, `GET /extruder/:id`, `PATCH /extruder/:id`, `DELETE /extruder/:id`
- State machine transitions:
  - `POST /extruder/:id/submit` : `DRAFT`/`REJECTED` -> `PENDING_APPROVAL`
  - `POST /extruder/:id/approve` : **Idempotent atomic transaction** that locks and deducts `RESIN`, `CHEMICAL`, and `COLOR` stock (`409 INSUFFICIENT_STOCK` if negative) and locks the batch (`is_approved = TRUE`)
  - `POST /extruder/:id/reject` : Requires `rejectionReason` (min 3 chars)
  - `POST /extruder/:id/reverse` : Creates an offsetting `REVERSAL` entry restoring consumed materials back to stock (approved batches cannot be edited or deleted directly)
- `GET /wastage` : Lumps and extrusion scrap ledger with totals
- `GET /audit-logs` : Extruder action and recipe/intake audit trail

---

## 6. Critical Coding Conventions

1. **Sequential Queries on `PoolClient`**: Never use `Promise.all` with multiple `client.query(...)` calls on a single transaction `PoolClient`; execute queries sequentially inside `withTransaction()`.
2. **PostgreSQL Type Casts (`42P08`)**: Whenever a SQL parameter placeholder (`$n`) is reused inside both column assignment and a `CASE` / predicate expression, explicitly cast it (for example `$8::varchar`, `$1::uuid`, `$3::date`).
3. **Concurrency Safety**: All stock balance updates (`production.material_stock` and `inventory.inventory_balance`) acquire `pg_advisory_xact_lock` inside a transaction before reading/updating balances.
4. **Error Handling**: Throw typed `AppError` subclasses (`NotFoundError`, `ConflictError`, `BadRequestError`, `ValidationError`); `errorHandler` maps them to standard HTTP `4xx`/`5xx` JSON envelopes without leaking SQL or stack traces.
