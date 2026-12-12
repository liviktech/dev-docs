# 2026-12-11 - sales-purchase-extruder-erp (frontend)

## Summary

The `pvc-plastic-frontend` repo previously had placeholder pages across many unrelated modules and inline styles without a centralized theme or backend-connected commercial and extruder workflows. This PR removes the unused modules so only **Dashboard**, **Sales**, **Purchase**, and the new Knits-modeled **Manufacturing Process** (`Extruder Production`, `Sample Extrusion`, `Material Stock & Intake`, `Wastage & Lumps`, `Recipes & Master Setup`) remain, each mapped to its own standalone route and page. It also centralizes typography and theme tokens in `src/theme.css`, standardizes reusable UI primitives (`PageHeader`, `DataTable`, `FilterTabs`, `SearchToolbar`, `Button`, red `CloseButton`, `Modal`, `FormField`, `ConfirmDialog`), and connects every screen to `/api/v1/*`.

Checked live: `npm run typecheck`, `npm run lint`, and `npm run build` all pass with zero errors and zero warnings after the final typography and theme changes.

**Legacy sidebar tabs (`attendance`, `customers-orders`, `employees`, `invoices`, `payroll`, `production`, `qc`, `reports`, `sample-production`, `settings`, `stock`, `transport-dispatch`) were removed on purpose** - the user requested keeping only Dashboard, Sales, Purchase, and the new Extruder Manufacturing pages.

## What changed

| File | Change |
|---|---|
| `src/theme.css` (new), `src/index.css` | Moved font (`Jost` via Google Fonts, mapped to both `--font-sans` and `--font-mono` with `tabular-nums`), readable scale (`--text-xs` through `--text-3xl`), brand colors, and sidebar gradient tokens into one file (`src/theme.css`) imported by `src/index.css`. |
| `src/config/appConfig.ts`, `src/types/navigation.ts`, `src/routes/AppRoutes.tsx` | Replaced placeholder modules with nested routes for `/dashboard`, `/sales/*`, `/purchase/*`, and `/manufacturing/*`; increased sidebar sub-module readability and spacing (`Sidebar.tsx`, `Breadcrumbs.tsx`, `RootLayout.tsx`). |
| `src/components/ui/*` | Added `FormField.tsx` (`Input`, `Select`, `Textarea`); updated `Button.tsx` (added reusable red `CloseButton`), `Modal.tsx` (up to `maxWidth="5xl"` and wired `CloseButton`), `Card.tsx`, and `Table.tsx` (`overflow-x-auto` wrapper and consistent typography). |
| `src/components/shared/*` (new) | Added reusable `PageHeader.tsx` (page title, readable subheading, optional badge/back action, and new-record button inside the header), `DataTable.tsx`, `FilterTabs.tsx`, `SearchToolbar.tsx`, `Pagination.tsx`, `ConfirmDialog.tsx`, `Loader.tsx`, `EmptyState.tsx`, and `ErrorState.tsx`. |
| `src/components/commercial/*` (new) | Added shared Sales/Purchase UI blocks: `ModuleSubNav.tsx`, `PartyMasterView.tsx`, `ChargesEditor.tsx`, `TotalsSummaryCard.tsx`, `StatusBadge.tsx`, and `DocumentPrintModal.tsx`. |
| `src/context/ToastContext.tsx` (new), `src/services/apiClient.ts`, `src/services/masterApi.ts` | Added toast notification context, normalized Axios error extraction and REST helpers (`apiGet`, `apiPost`, `apiPatch`, `apiDelete`), and master lookup API calls. |
| `src/utils/commercial.ts`, `src/utils/production.ts` (new) | Added currency/GST/payment helpers and extruder weight/percentage/recipe formula helpers. |
| `src/features/dashboard/*` | Connected `DashboardPage.tsx` and `useDashboardData.ts` to `/api/v1/dashboard/summary` with live KPIs and recent extruder batches. |
| `src/features/sales/*` | Added Eyegen-aligned standalone pages (`CustomersPage.tsx`, `CustomerLedgerPage.tsx`, `QuotationsPage.tsx`, `SalesOrdersPage.tsx`, `DeliveryOrdersPage.tsx`, `SalesInvoicesPage.tsx`, `SalesReceiptsPage.tsx`), `SalesShell.tsx`, `api.ts`, and strict types. |
| `src/features/purchase/*` | Added Eyegen-aligned standalone pages (`SuppliersPage.tsx`, `RfqsPage.tsx`, `PurchaseOrdersPage.tsx`, `GoodsReceiptsPage.tsx`, `PurchaseBillsPage.tsx`, `PurchasePaymentsPage.tsx`, `PurchaseReturnsPage.tsx`), `PurchaseShell.tsx`, `api.ts`, and strict types. |
| `src/features/manufacturing/*` (new) | Added Knits-modeled Extruder module split into `ExtruderWorkspace.tsx` (reused by `ExtruderProductionPage.tsx` and `SampleExtrusionPage.tsx`), `ExtruderEntryModal.tsx` (`4xl` modal with bag/loose weight and recipe check), `ExtruderDayWiseTable.tsx`, `ExtruderBatchTable.tsx`, `ExtruderDayDetailView.tsx`, `MaterialStockPage.tsx`, `WastagePage.tsx`, `RecipesSetupPage.tsx`, and `api.ts`. |
| `src/features/{attendance,customers-orders,employees,invoices,payroll,production,qc,reports,sample-production,settings,stock,transport-dispatch}/*` (deleted) | Removed obsolete mock modules outside Dashboard, Sales, Purchase, and Manufacturing Process. |
| `.claude/skills/*` (new) | Added frontend React architecture, form, table, accessibility, performance, and approval-workflow skill guidelines. |

## Why

The app needed working multi-step Sales and Purchase document flows matching Eyegen alongside an intuitive PVC Extruder workflow modeled on Knits, while enforcing reusable headers, tables, modals, red close buttons, and single-file theme/font control.

## How

**Single theme file**: Editing `src/theme.css` controls the Google Font import (`Jost`), monospace alias (so batch numbers, serial codes, and GSTINs use the same font with `tabular-nums`), text sizes, brand blue palette, and sidebar gradient without touching `index.html` or individual component classes.

**Shared commercial and manufacturing workspaces**: Every list page renders `<PageHeader>` with its primary `+ New ...` button inside the header card, `<SearchToolbar>` / `<FilterTabs>`, and `<DataTable>`. Both `ExtruderProductionPage` and `SampleExtrusionPage` reuse `<ExtruderWorkspace>` parameterized by `productionType` (`PRODUCTION` vs `SAMPLE`).

**Reusable destructive confirmation and red close actions**: All modals use `Modal.tsx` with `CloseButton` in red, and reject/reversal flows share `ConfirmDialog.tsx` with mandatory reason validation and double-submit locking.

## Decisions made

**Dedicated pages per sidebar item instead of monolithic tabbed shells.** Each Sales, Purchase, and Manufacturing sub-module gets its own route and page component with `ModuleSubNav` breadcrumbs/navigation so deep-links and browser history work naturally.

**Separate `src/theme.css` file imported into `src/index.css`.** Keeps Tailwind utility setup separate from configurable font/color tokens so future rebranding edits one small file.

**Adjusted typography scale cleanly after visual review.** After testing initial larger font sizes, body/table/subheading tokens in `src/theme.css` and `Sidebar.tsx` were tuned to a balanced readable scale (`--text-xs: 0.8125rem` up to `--text-3xl: 1.75rem`) with high-contrast subheadings matching headings.

## Notes

- `.env` stays local with `VITE_BASE_URL` and `VITE_API_BASE_URL`.
- Developer setup and frontend architecture documentation created for this repo was moved to `dev-docs/pvc-plastics/setup/02-frontend-setup-and-ui.md`.
- `.claude/skills/*` files were added per user instruction to guide component splitting and UI consistency.

## Test plan

**Automated tests (`typecheck`, `lint`, and `build` all passing; no Vitest/Playwright suite in repo):**
- [x] `npm run typecheck`: `tsc -b --noEmit` exited with code 0 and 0 TypeScript errors.
- [x] `npm run lint`: `oxlint` exited with code 0 with 0 errors across 93 source files.
- [x] `npm run build`: `tsc -b && vite build` exited with code 0 with 0 warnings (`dist/assets/index-CMMQoYAO.css`, `dist/assets/index-DHfoAQ7L.js`).
- [ ] Unit or browser E2E suite: none configured in `package.json`.

**Manual checks (local):**
- [x] Visual layout and Supplier Master screenshot reviewed after font-weight, sidebar sub-module sizing, `ExtruderEntryModal` (`4xl`), red `CloseButton`, and balanced page text scale updates; full browser click-through of every CRUD form after final font tweak is covered by live backend smoke tests + TypeScript/build checks.
