# 2026-12-30 - report-grouping-columns-hsn (frontend)

## Summary

This PR updates the eye-gen frontend for four reporting changes: a redesigned Sales Register with `No Grouping`, `Customer`, and `Invoice Number` (default) views plus print and grouped exports, a Product-wise view on Stock By Item / Lot / Location, a `Columns` picker and plain-text record cells across report tables, and a new HSN Summary (GSTR-1 Table 12) page under Reports > GST.

## What changed

| File | Change |
|---|---|
| `src/features/reports/report-columns.ts`, `use-report-columns.ts`, `report-column-picker.tsx`, `report-column-adapter.tsx`, `report-screen-text.tsx` (new) | Shared column-picker system (`ReportColumn`, `useReportColumns`, `ReportColumnPicker`, `reportColumns`, and `screenText`) so every report can show, hide, and reorder columns and export the same visible layout |
| `src/features/reports/hsn-summary-page.tsx`, `hsn-summary-columns.tsx`, `src/routes/reports/gst/hsn-summary.tsx` (new) | Adds the HSN Summary (GSTR-1 Table 12) page with date range, B2B/B2C filter, search, column picker, warnings strip, totals row, and CSV, Excel, and PDF export |
| `src/features/reports/sales-register-rows.ts`, `sales-register-report-columns.tsx`, `sales-register-export.ts`, `sales-register-export-files.ts`, `sales-register-screen-export.ts`, `sales-register-export-menu.tsx`, `sales-register-text.ts` (new) | Adds row flattening, locked/optional columns, standard and custom exports, and print/export menu for the grouped Sales Register |
| `src/features/reports/stock-position-rows.ts`, `stock-product-report-columns.tsx` (new) | Adds product-wise collapsible row flattening and product-level column definitions for Stock By Item / Lot / Location |
| `src/features/reports/sales-register-page.tsx`, `sales-register-columns.tsx`, `sales-register-summary.tsx` | Redesigned Sales Register with `Group By` (`No Grouping`, `Customer`, `Invoice Number`), expandable rows, Expand All / Collapse All, and Export menu (CSV, Excel, PDF, Print) |
| `src/features/reports/stock-position-page.tsx`, `stock-position-columns.tsx` | Adds `LOT-wise` (default) and `Product-wise` toggle, collapsible product rows, Expand All / Collapse All, single Export menu, and removes `Mfg Date` from both views and exports |
| `src/features/reports/api.ts`, `queries.ts`, `types.ts` | Adds API calls, React Query hooks, and types for `/reports/column-settings/:reportKey`, `/reports/gst/hsn-summary`, and grouped Sales Register and Stock Position queries |
| `src/features/reports/report-export-buttons.tsx`, `src/lib/export-table.ts` | Adds optional Export dropdown styling, Excel/PDF number formatting with units, group row shading, and column span support |
| `src/components/ui/data-table.tsx` | Adds optional `getCellSpan` prop for summary/merged cells |
| `src/components/layout/nav-items.ts`, `src/features/auth/route-permissions.ts`, `src/routeTree.gen.ts` | Registers `/reports/gst/hsn-summary` in the GST navigation group and route permissions (`SALES.INVOICE.VIEW`) |
| `src/features/reports/*-columns.tsx`, `*-page.tsx`, `division-profit-page.tsx`, `payables-columns.tsx`, `payables-pages.tsx`, `payables-report-view.tsx`, `inventory-report-shared.tsx` | Adds the `Columns` picker to report tables, removes record navigation links in favor of plain text, and syncs exports with the chosen columns; `daily-dashboard-page.tsx` and the division drill-down drawer keep their existing layout |

## Why

Users needed to read Sales Register by invoice or customer, view stock by product as well as by lot, customize which columns appear in reports and exports without clicking out to record pages, and view an HSN-wise GST sales summary.

## How

**Unified column definitions (`ReportColumn`)**: `reportColumns` adapts existing table and export column definitions into a single `ReportColumn` list and adds optional fields from exports and `details` (`item`, `customer`, `supplier`). `useReportColumns` loads and saves the user's chosen IDs via `/reports/column-settings/:reportKey` and falls back to default columns when none are saved.

**Matching screen and export output**: `screenText` extracts plain text from rendered cells when an export value is not directly formatted, and `export-table.ts` applies consistent `en-IN` number formats, units, group-row shading, and `colSpan` across CSV, Excel, and PDF.

**Sales Register grouping and exports**: The page defaults to `Invoice Number` grouping and uses `DataTable` `getCellSpan` for summary cells. Until a user customizes Sales Register columns, the Export menu uses the standard grouped Sales Register files; once customized, it exports the user's chosen columns.

**Stock Position product-wise view**: `stock-position-rows.ts` flattens product headings and their child lot rows for display and export, with `Available` at product level showing released, unexpired stock.

## Decisions made

**Record links removed from report tables.** Record names and numbers in report tables are rendered as plain text rather than links to other pages, keeping reports focused on reading and exporting.

**Sales Register keeps standard export files until columns are customized.** Custom column layouts override the standard export so downloaded files always match what the user chose to see on screen.

## Test plan

**Automated tests:**
- [x] Frontend build and TypeScript check (`npm run build`, running `tsc -b && vite build`): passes with exit code 0.
- [x] ESLint on changed report files (`eslint src/features/reports src/lib/export-table.ts`): passes with 0 errors and 0 warnings. (`npm run lint` across the whole repo fails with 77 pre-existing problems in untouched files.)

**Manual checks (local):**
- [x] Sales Register CSV, Excel, PDF, and print output were checked in all three groupings in a headless browser run against dev database invoices with sign-in stubbed.
- [x] Report column rendering across reports was checked against dev database rows with a stand-in DOM, and HSN Summary totals were matched against Sales Register on dev database invoices.
- [ ] Foreign-currency invoices in Sales Register and approved credit/debit notes in HSN Summary - not run against live foreign-currency invoices or approved notes in dev; credit/debit note handling was checked with sample lines.
