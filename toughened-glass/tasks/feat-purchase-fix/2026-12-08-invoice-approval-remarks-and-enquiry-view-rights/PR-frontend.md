# 2026-12-08 - dashboard-redesign-party-guard-and-invoice-remarks (frontend)

## Summary

This PR covers today's frontend updates across the Dashboard, Party module route guard, and Final Invoice detail modal. The dashboard is redesigned from 6 full-width stacked sections into a 3-row by 2-column (50/50) grid with inline `Breakdown | Pipeline | Trend` tabs (defaulting to `Pipeline`), an `All` full-analytics popup showing the active date range as a read-only pill, and smooth bar-fill and tab-switch animations. It also fixes Master Data route guards so users with Party rights are not redirected back to `/`, and updates Final Invoice details to display Payment Remarks and Approval Remarks side by side.

## What changed

| File | Change |
|---|---|
| `src/features/dashboard/dashboard-page.tsx` | Changed the sections container to a responsive 2-column grid (`lg:grid-cols-2`) so sections sit 50/50 in 3 rows on desktop. |
| `src/features/dashboard/components/dashboard-section.tsx` | Added full-height card alignment, hover shadow transition, and an `All` expand button in the section header bar. |
| `src/features/dashboard/components/dashboard-tabbed-section.tsx` (new) | Shared 50%-width section shell with a segmented tab bar, snappy tab-switch panel, and a Full Analytics modal showing all charts side by side plus a read-only selected date range pill. |
| `src/features/dashboard/components/breakdown-chart.tsx` | Added `.dashboard-bar-fill` and width transition on horizontal pipeline bars. |
| `src/features/dashboard/components/sales-rep-filter.tsx` | Narrowed the select width (`w-36 sm:w-40`) to fit inside 50%-width section headers. |
| `src/features/dashboard/components/order-booking-filters.tsx` | Narrowed the select width (`w-36 sm:w-40`) to fit inside 50%-width section headers. |
| `src/features/dashboard/sections/enquiry-section.tsx` | Switched to `DashboardTabbedSection` with `Breakdown`, `Pipeline` (default), and `Trend` tabs and `dateRange` passed to the modal. |
| `src/features/dashboard/sections/order-booking-section.tsx` | Switched to `DashboardTabbedSection` with `Breakdown`, `Pipeline` (default), and `Trend` tabs and `dateRange` passed to the modal. |
| `src/features/dashboard/sections/pi-section.tsx` | Switched to `DashboardTabbedSection` with `Breakdown`, `Pipeline` (default), and `Trend` tabs and `dateRange` passed to the modal. |
| `src/features/dashboard/sections/work-order-section.tsx` | Switched to `DashboardTabbedSection` with `Pipeline` (default) and `Trend` tabs and `dateRange` passed to the modal. |
| `src/features/dashboard/sections/final-invoice-section.tsx` | Switched to `DashboardTabbedSection` with `Breakdown`, `Pipeline` (default), and `Trend` tabs and `dateRange` passed to the modal. |
| `src/features/dashboard/sections/dispatch-section.tsx` | Switched to `DashboardTabbedSection` with `Pipeline` (default) and `Trend` tabs and `dateRange` passed to the modal. |
| `src/index.css` | Added `@keyframes dashboard-bar-grow` and `@keyframes dashboard-tab-switch` (with `prefers-reduced-motion: reduce` support). |
| `src/features/auth/auth-context.tsx` | Exported `masterScreenOf` so route guards can reuse the same Master Data screen check. |
| `src/features/auth/guards.ts` | Updated `createPermissionGuard` to check `master_data_<screen>_<action>` rights for Master Data screens (such as Party) instead of falling through to a redirect. |
| `src/features/final-invoices/types.ts` | Added `approvalRemarks` to `FinalInvoiceRecord` and `approval_remarks` to `ApiFinalInvoiceItem`. |
| `src/features/final-invoices/api.ts` | Mapped `item.approval_remarks` to `approvalRemarks` in `mapApiToFinalInvoiceRecord`. |
| `src/features/final-invoices/components/final-invoice-detail-modal.tsx` | Replaced the single `Remarks` block with side-by-side `Payment Remarks` and `Approval Remarks` cards (spanning full width when only one is present). |
| `src/features/order-booking/order-booking-pdf.ts` | No real change (empty comment `/*  */` added). |

## Why

The previous dashboard stacked 6 full-width sections vertically, making the page long to scan. Moving to a 3x2 grid with tabs keeps all 6 modules compact while preserving full multi-chart comparison inside the `All` popup. Separately, users with Party rights could see the Party menu item (via `canModule`) but were redirected to `/` on navigation because `createPermissionGuard` did not apply the same `master_data_<screen>_<action>` lookup. On Final Invoices, approval remarks previously overwrote payment remarks, so the modal now displays both fields together.

## How

**Tabbed 50/50 dashboard sections**: Each section builds a `views` list and passes it to `DashboardTabbedSection`, keeping all existing React Query hooks, URL filters, permission checks, and drill-down routes untouched. Keeping `DashboardCard` mounted outside the `key={current.id}` inner wrapper avoids re-triggering the page-level `.content-reveal-item` stagger delay when switching tabs.

**Read-only date range in modal**: `DashboardTabbedSection` accepts `dateRange` (`{ from, to }`) and renders `describeRange(dateRange)` inside a white pill with a cyan calendar icon in the modal header.

**Master Data route guard**: `createPermissionGuard` calls `masterScreenOf(moduleCode)` and checks `user.access.rights` for `master_data_<screen>_<action>` (expanding `control` to `add` or `edit`), matching `canModule` in `auth-context.tsx`.

**Final Invoice remarks layout**: `FinalInvoiceDetailModal` renders `Payment Remarks` (`rec.remarks`) and `Approval Remarks` (`rec.approvalRemarks`) in a 2-column grid (`md:grid-cols-2`), with `md:[&>*:only-child]:col-span-2` so a single present remark spans full width.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit`: Passed with 0 errors after all dashboard edits.
- [x] `npx eslint src/features/dashboard/components/dashboard-tabbed-section.tsx`: Passed with 0 errors and 0 warnings.
- [x] `npx eslint src/features/dashboard/components/breakdown-chart.tsx`: Passed with 0 errors (2 pre-existing `toFixed` warnings on lines 61 and 62).

**Manual checks (local):**
- [ ] Verify the 3x2 dashboard layout, tab switching (`Breakdown | Pipeline | Trend`), bar grow animation, and `All` modal with read-only date range pill in the browser.
- [ ] Verify a user with Party view rights can open the Party screen from the menu without being redirected to `/`.
- [ ] Verify Final Invoice view modal displays both Payment Remarks and Approval Remarks side by side.
