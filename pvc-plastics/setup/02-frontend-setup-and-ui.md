# PVC Plastics ERP: Frontend Developer Documentation

React 19 + TypeScript + Vite 8 + Tailwind CSS v4 frontend for **NS Polymers ERP** covering **Dashboard**, **Sales**, **Purchase**, and **Extruder and PVC Plastics Manufacturing** (`pvc-plastic-frontend`).

---

## 1. Tech Stack

- **UI Library**: React 19 (`react`, `react-dom`)
- **Routing**: React Router DOM 7 (`react-router-dom`)
- **HTTP Client**: Axios (`axios`)
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`)
- **Icons**: `lucide-react`
- **Tooling**: TypeScript 6, Vite 8, `oxlint`

---

## 2. Project Setup and Scripts

### Environment Variables (`.env`)

Configured in `pvc-plastic-frontend/src/services/apiClient.ts`:

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_BASE_URL` | `http://localhost:3001/api/v1` | Primary REST API base URL |
| `VITE_BASE_URL` | `http://localhost:3001/api/` | Fallback base URL used if `VITE_API_BASE_URL` is unset |

### Commands (`package.json`)

```bash
# Install dependencies
npm install

# Start Vite development server
npm run dev

# Run strict TypeScript typecheck
npm run typecheck

# Run oxlint across src/
npm run lint

# Typecheck + production Vite bundle (dist/)
npm run build

# Preview production build
npm run preview
```

---

## 3. Single-File Theme and Font Configuration

All app typography, font scale, brand colors, and sidebar gradients are configured in **one file**, `src/theme.css` (imported first by `src/index.css`):

- **App Font**: Google Font `@import url(...)` + `--font-sans` + `--font-mono` (currently mapped to `'Jost'` so body copy, headings, buttons, tables, and serial/batch numbers share one font family with `tabular-nums`).
- **Typography Scale (`@theme`)**: `--text-xs` (`0.8125rem`), `--text-sm` (`0.9375rem`), `--text-base` (`1rem`), `--text-lg` (`1.125rem`), `--text-xl` (`1.25rem`), `--text-2xl` (`1.5rem`), `--text-3xl` (`1.75rem`).
- **Color Tokens**: `--color-brand-primary`, `--color-brand-primary-hover`, `--color-brand-primary-dark`, `--color-brand-navy`, `--color-app-bg`, `--color-sidebar-bg-*`.

> To swap the font or re-theme the entire UI, edit `src/theme.css` only. Do not place secondary Google Font `<link>` tags in `index.html`.

---

## 4. Navigation, Sidebar and Page Structure

Every sidebar entry maps to a **dedicated standalone page** configured in `src/config/appConfig.ts` and `src/routes/AppRoutes.tsx` inside `src/layouts/RootLayout.tsx`:

- **Overview**: `/dashboard` (`DashboardPage`)
- **Sales**:
  - `/sales/customers` (`CustomersPage`) and `/sales/customers/:customerId/ledger` (`CustomerLedgerPage`)
  - `/sales/quotations` (`QuotationsPage`)
  - `/sales/sales-orders` (`SalesOrdersPage`)
  - `/sales/delivery-orders` (`DeliveryOrdersPage`)
  - `/sales/invoices` (`SalesInvoicesPage`)
  - `/sales/receipts` (`SalesReceiptsPage`)
- **Purchase**:
  - `/purchase/suppliers` (`SuppliersPage`)
  - `/purchase/rfqs` (`RfqsPage`)
  - `/purchase/purchase-orders` (`PurchaseOrdersPage`)
  - `/purchase/goods-receipts` (`GoodsReceiptsPage`)
  - `/purchase/bills` (`PurchaseBillsPage`)
  - `/purchase/payments` (`PurchasePaymentsPage`)
  - `/purchase/returns` (`PurchaseReturnsPage`)
- **Manufacturing Process**:
  - `/manufacturing/extruder` (`ExtruderProductionPage`)
  - `/manufacturing/sample` (`SampleExtrusionPage`)
  - `/manufacturing/materials` (`MaterialStockPage`)
  - `/manufacturing/wastage` (`WastagePage`)
  - `/manufacturing/recipes` (`RecipesSetupPage`)

---

## 5. Reusable UI and Shared Component Architecture

All pages use shared reusable components rather than inline duplicates:

### Core Primitives (`src/components/ui/`)
- `Button.tsx`: `Button` (`primary | secondary | outline | ghost | danger`) and `CloseButton` (red close/cancel action button used in modal headers and footers).
- `Modal.tsx`: Responsive dialog supporting `sm` through `5xl` (`max-w-6xl`), Escape-key dismissal, and `<CloseButton />`.
- `FormField.tsx`: Standardized `Input`, `Select`, and `Textarea`.
- `Table.tsx`: `TableContainer` (`overflow-x-auto`), `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell`.
- `Card.tsx`, `Badge.tsx`.

### Shared Feature Components (`src/components/shared/` and `src/components/commercial/`)
- `PageHeader.tsx`: Uniform header containing page title, high-contrast subheading, optional badge, back button, and primary/new action buttons inside the header.
- `DataTable.tsx`: Column-driven table handling loading (`Loader`), errors (`ErrorState` + Retry), empty states (`EmptyState`), row click, and `Pagination`.
- `FilterTabs.tsx` and `SearchToolbar.tsx`: Segmented tabs and search/dropdown bars.
- `ConfirmDialog.tsx`: Reusable confirmation dialog supporting mandatory reason input (used for Reject and Reversal actions) with duplicate-submit protection.
- `StatusBadge.tsx`, `PartyMasterView.tsx`, `ChargesEditor.tsx`, `TotalsSummaryCard.tsx`, `DocumentPrintModal.tsx`.

---

## 6. Feature Module Layout (`src/features/`)

```text
src/features/
├── dashboard/                      # Executive KPI summary & floor activity
├── sales/                          # Customer master, ledger, quotes, SO, DO, invoices, receipts
├── purchase/                       # Suppliers, RFQs, POs, GRNs, bills, payments, returns
└── manufacturing/                  # Split Knits-modeled Extruder & PVC Plastics modules
    ├── api.ts                      # Typed /production/* client wrappers
    ├── types.ts                    # Strict DTOs & payloads
    ├── components/
    │   ├── ExtruderWorkspace.tsx   # Shared workspace reused by Production & Sample Extrusion
    │   ├── ExtruderSummaryCards.tsx
    │   ├── ExtruderFilters.tsx
    │   ├── ExtruderDayWiseTable.tsx
    │   ├── ExtruderBatchTable.tsx
    │   ├── ExtruderDayDetailView.tsx
    │   ├── ExtruderEntryModal.tsx  # Bag/loose weight & pigment recipe deviation detection
    │   ├── MaterialStockCards.tsx
    │   ├── MaterialIntakeModal.tsx
    │   ├── RecipeConfigModal.tsx
    │   └── LookupItemModal.tsx
    └── pages/
        ├── ExtruderProductionPage.tsx
        ├── SampleExtrusionPage.tsx
        ├── MaterialStockPage.tsx
        ├── WastagePage.tsx
        └── RecipesSetupPage.tsx
```

---

## 7. Shared Utilities and API Conventions

- `src/utils/production.ts`: Centralized formatting (`formatKg`, `formatPct`, `formatDate`, `formatDateTime`) and extrusion formulas (`computeRawMaterialKg`, `computeStandardColorKg`, `computeSuggestedChemicalKg`).
- `src/utils/commercial.ts`: Currency formatting, GST calculations, state lists, payment/receipt mode constants.
- `src/services/apiClient.ts`: Typed `apiGet`, `apiPost`, `apiPatch`, `apiDelete` wrappers and normalized `extractErrorMessage()`.
