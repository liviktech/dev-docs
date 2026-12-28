# 2026-12-18 - dashboard-table-statcard-redesign (frontend)

## Summary

Tables, KPI stat cards, and the main dashboard across the PVC Plastics frontend had an older flat layout with multi-color stat card accents, always-visible vertical borders on sticky columns even when tables did not scroll horizontally, and a basic dashboard with no charts. This PR redesigns `StatCard`, `DataTable`, `Table`, and the Dashboard using the app's existing green light theme and Monokai dark theme without introducing extra colors, adds mini sparklines, bar charts, and progress bars to the stat cards on the Dashboard, Work Order, and QC pages, and hides sticky first/last column borders unless the table overflows horizontally. Frontend `tsc -b --noEmit`, `oxlint`, and `vite build` all pass; live browser rendering was not clicked through in this session.

**Unrelated working-tree edits in `WorkOrderTab.tsx` and `src/features/production/types.ts` (clickable proforma link and `CodeList` badge variant) were already present before this task** - they are listed in the table below for visibility.

## What changed

| File | Change |
|---|---|
| `src/theme.css` | Added `--color-chart-primary`, `--color-chart-secondary`, `--color-chart-track`, and `--color-chart-grid` in both light and `.dark` themes using existing palette values only. |
| `src/components/common/StatCard.tsx` | Unified all `accentColor` variants onto the theme palette, updated card layout (`rounded-2xl`, subtle gradient wash), and added optional `sparkline`, `bars`, and `progress` bar props. |
| `src/components/ui/Table.tsx` | Updated `TableHeader` with a soft theme-tinted gradient over an opaque `bg-app-surface` backdrop, `TableBody` with alternating row tint and left-edge hover highlight, and `TableContainer` with React `ref` forwarding. |
| `src/components/shared/DataTable.tsx` | Added a 3px top brand gradient bar, themed empty-state icon, gradient `SerialBadge` / `SerialLinkButton` pills, and a `ResizeObserver` check so `PIN_LEFT` and `PIN_RIGHT` borders/shadows render only when `scrollWidth > clientWidth + 1`. Also added an `embedded` mode. |
| `src/components/shared/Pagination.tsx`, `src/components/shared/FilterBar.tsx`, `src/components/shared/FilterTabs.tsx`, `src/components/shared/SlimPageHeader.tsx`, `src/components/ui/Card.tsx`, `src/components/ui/Badge.tsx` | Updated borders, `rounded-2xl` corners, soft green-tinted gradient headers/bars, and mapped `Badge` `info` variant to `brand-accent` tokens. |
| `src/features/dashboard/hooks/useDashboardData.ts`, `src/features/dashboard/utils.ts` (new) | Extended `/dashboard/summary?days=7|30|90` state and added Indian compact/full currency formatting (`formatInrCompact`, `formatInrFull`) and period trend helpers. |
| `src/features/dashboard/components/SalesOverviewCard.tsx` (new) | Interactive SVG smooth area chart with `7D` / `30D` / `90D` toggle and hover/peak callout pill. |
| `src/features/dashboard/components/PurchaseVsSalesCard.tsx` (new) | Theme-colored SVG donut chart comparing Sales vs Purchase totals and percentages. |
| `src/features/dashboard/components/TopProductsCard.tsx` (new) | Ranked list of top products with quantity labels and theme-colored horizontal progress bars. |
| `src/features/dashboard/components/StockTrendCard.tsx` (new) | Stacked vertical bar chart comparing Raw Material vs Finished Goods stock movement with hover tooltip. |
| `src/features/dashboard/components/RecentActivitiesCard.tsx` (new) | Feed of the latest 5 Sales, Purchase, Production, and Stock events with links to their modules. |
| `src/features/dashboard/pages/DashboardPage.tsx` | Replaced the old dashboard layout with a greeting header, period selector (`7`/`30`/`90` days), 4 stat cards with sparklines/bars/progress bars, the 5 chart/feed cards, and an embedded Recent Work Orders table. |
| `src/features/production/chartHelpers.ts` (new), `src/features/production/pages/ProductionPage.tsx`, `src/features/production/pages/ProductionQcPage.tsx` | Derived 7-day count sparklines, batch quantity bar series, and status share progress bars from Work Order and QC records for all 4 KPI stat cards on each page. |
| `src/features/employees/EmployeeDirectoryTab.tsx`, `AttendanceTab.tsx`, `PayrollTable.tsx` | Aligned custom `<table>` wrappers, headers, and row styles to the shared bright green gradient table design. |
| `src/features/accounts/pages/TrialBalancePage.tsx`, `BalanceSheetPage.tsx`, `ProfitLossPage.tsx`, `LedgerMappingPage.tsx`, `src/features/super-admin/SuperAdminTenantsPage.tsx` | Aligned custom accounting and tenant table cards and headers to the shared green gradient table design. |
| `src/features/production/components/WorkOrderTab.tsx`, `src/features/production/types.ts` | Pre-existing uncommitted edits: added `ProformaModal` click link on proforma numbers, `variant="badge"` on batch codes, and `proformaId` on `QcRow`. |

## Why

The application's stat cards, tables, and dashboard needed a brighter, cohesive visual refresh matching the sample dashboard layout while strictly keeping the existing deep-green (light) and Monokai-orange (dark) theme palette without extra rainbow colors. In addition, wide-table sticky borders were showing on narrow tables that fit the screen, creating visual clutter.

## How

**Theme-only chart and card tokens**: All new gradients, sparklines, bars, donut rings, and table headers read from CSS variables in `src/theme.css` (`--color-brand-primary`, `--color-brand-accent-soft`, `--color-chart-primary`, `--color-chart-secondary`) so light and dark modes stay consistent without extra hex colors.

**Scroll-aware sticky borders**: `DataTable` attaches a `ResizeObserver` and window resize listener to `TableContainer` (`scrollWidth > clientWidth + 1`) so first and last column borders and shadows only appear when horizontal scrolling is needed.

**Data-driven KPI mini charts**: `StatCard` renders an SVG area sparkline (`sparkline`), vertical bar chart (`bars`), or horizontal ratio bar (`progress`) from real Dashboard, Work Order, and QC data while remaining backward-compatible for all other pages that only pass text and counts.

## Decisions made

**Light tinted gradient headers over dark solid headers.** Used a bright soft green gradient (`from-brand-accent-soft/95` to `brand-accent-soft/85`) with a 3px top accent bar on tables instead of a solid dark `#084133` header so wide tables stay bright and readable.

**Kept print templates untouched.** Excluded `DocumentPrintModal`, `ProformaPrintModal`, `QuotationPrintModal`, `SalesOrderSheet`, and `PurchaseDocumentSheet` so A4 print and PDF layouts remain unchanged on white paper.

## Test plan

**Automated tests:**
- [x] `npm run typecheck` (`tsc -b --noEmit`): passed with exit code `0`
- [x] `npm run lint` (`oxlint`): passed with `0` errors across 304 files (105 pre-existing hook warnings)
- [x] `npm run build` (`tsc -b && vite build`): passed with exit code `0`

**Manual checks (local):**
- [ ] Open Dashboard, Work Orders, QC, Purchase RFQs, and Accounts tables in a browser to verify light/dark theme contrast, chart tooltips, and non-scrollable sticky border behavior - not run against a live browser in this session
