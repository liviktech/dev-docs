# 2026-11-30 - user-analytics-redesign (admin)

## Summary

Restored the User Analytics multi-tab workspace that was removed in commit `57b62b1` and redesigned its Overview, Registrations, App Usage, and Exams & Scores tabs while keeping the existing filter bar (`range`, `userType`, `platform`, `exam`, `comparison`) intact across every tab.

Registration shares, monthly usage percentage, and exam score normalization use real backend metrics without placeholder values. Metrics that the current backend schema and endpoints do not yet provide (calendar-month Jan-Dec usage breakdown, `SAT` / `ACT` / `Both` student preference counts, and 1600/36 scaled SAT/ACT scores) display clear capability cards explaining what is missing rather than fabricating numbers.

All automated checks (`tsc`, `oxlint` errors, `vite build`, and `vitest` unit/component tests) pass locally. End-to-end rendering against a restarted local backend server is not yet tested in the browser.

## What changed

| File | Change |
|---|---|
| `src/routes/routes.tsx` | Restored nested `/user-analytics` route tree with sub-routes for `registrations`, `usage`, `exams`, `features`, and `parents`. |
| `src/features/analytics/pages/user-analytics-layout.tsx` (new) | Restored the tabbed User Analytics shell (`Overview`, `Registrations`, `App Usage`, `Exams & Scores`, `Features`, `Parents`) with `AnalyticsFilterBar` above `Outlet`. |
| `src/features/analytics/components/analytics-filter-bar.tsx` (new) | Restored shared filter controls (`range`, `userType`, `platform`, `exam`, `comparison`) and custom date picker. |
| `src/features/analytics/hooks/use-analytics-filters.ts` (new) | Restored URL-synced analytics filter state hook. |
| `src/components/analytics/analytics-kpi-card.tsx` | Added optional `detail` subtitle line for percentages and supporting breakdowns inside KPI cards. |
| `src/components/analytics/analytics-composed-chart.tsx`, `analytics-stacked-bar-chart.tsx`, `analytics-heatmap.tsx`, `analytics-date-filter.tsx` (new) | Restored Recharts wrapper components and date filter used across the analytics tabs. |
| `src/features/analytics/lib/calculations.ts`, `calculations.test.ts` (new) | Pure calculation helpers (`sharePercent`, `buildUsageRateSeries`, `weightedMockScorePct`) and unit tests. |
| `src/features/analytics/lib/filters.ts`, `api/analytics.api.ts`, `api/analytics.queries.ts`, `schemas/analytics.schemas.ts` | Added `comparison` filter support plus fetchers, React Query hooks, and Zod schemas for `/growth`, `/engagement`, `/usage`, `/features`, `/academic`, and `/parents`. |
| `src/features/analytics/components/overview-panel.tsx` | Added role share percentages (students % and parents % of total users) and monthly usage % detail on Overview KPI cards. |
| `src/features/analytics/pages/registrations-section.tsx` (new) | Built the Registrations tab combining student/parent share KPIs, student-vs-parent doughnut distribution, monthly registration growth chart, and embedded registration table with filters. |
| `src/features/analytics/pages/app-usage-section.tsx` (new) | Built the App Usage tab with MAU, DAU, monthly usage % formula card and line trend, new vs returning users, and hourly/weekday heatmap. |
| `src/features/analytics/pages/academic-section.tsx` (new) | Redesigned Exams & Scores tab with weighted mock avg %, normalized SAT vs ACT score comparison bar chart, monthly accuracy/score trends, and backend capability notices for missing SAT/ACT preference and 1600/36 scaled score fields. |
| `src/features/analytics/pages/overview-section.tsx`, `features-section.tsx`, `parents-section.tsx` (new) | Restored Overview, Features, and Parents tab pages. |
| `src/features/analytics/pages/growth-section.tsx`, `engagement-section.tsx`, `usage-section.tsx` (new) | Restored legacy files from commit `7010c2c` during recovery; currently unreferenced by `routes.tsx`. |
| `src/features/analytics/pages/user-analytics-page.tsx` | Added `embedded` mode for mounting inside `RegistrationsSection` and preserved existing query params when updating registration filters. |
| `src/features/analytics/pages/user-analytics.test.tsx` (new) | Component tests covering tab navigation, Registrations KPIs/charts, App Usage retry/error handling, Exams & Scores normalized percentages, and empty states. |

## Why

Commit `57b62b1` removed the multi-tab User Analytics shell, leaving only a flat registrations view. Beyond restoring those screens so administrators can inspect growth, engagement, exam outcomes, features, and parent activity in one place, the dashboard needed explicit registration role shares, MAU-to-registered usage rates, and separated SAT/ACT score comparisons grounded strictly in verified backend data.

## How

**Shared filter preservation**: Kept `AnalyticsFilterBar` mounted in `UserAnalyticsLayout` so changing tabs preserves active URL search params (`range`, `userType`, `platform`, `exam`, `comparison`), and updated `useRegistrationFilters` in `user-analytics-page.tsx` to merge rather than overwrite existing search params when rendered inside the `Registrations` tab.

**Registrations and Usage calculations**: `sharePercent(part, total)` safely guards against zero/null denominators (returning `null` instead of `NaN`) for student share, parent share, and headline `MAU / Total Users * 100`. `buildUsageRateSeries` aligns `/engagement` rolling `mau` points with `/growth` cumulative user totals by date to plot daily rolling usage rates over the active range.

**SAT/ACT normalization without misleading comparisons**: Raw SAT (out of 1600) and ACT (out of 36) scales are never merged on the frontend. With only percent accuracy/score trends returned by `/academic`, `weightedMockScorePct` weights mock averages by attempt count, and the chart compares normalized SAT vs ACT score percentages directly while surfacing explicit notices where `target_test` preference counts (`SAT` / `ACT` / `Both`) and 1600/36 scaled scores await backend support.

## Decisions made

**Show honest capability gaps instead of mock or inferred numbers.** Rather than synthesizing Jan-Dec calendar usage arrays, `SAT`/`ACT`/`Both` preference splits, or converted 1600/36 scaled scores in the UI, cards explain the exact missing backend fields/endpoints so administrators are never misled by fake data.

**Reuse restored Recharts wrappers and schemas.** Kept `AnalyticsComposedChart`, `AnalyticsStackedBarChart`, `AnalyticsHeatmap`, `AnalyticsDateFilter`, and existing Zod + React Query conventions from pre-`57b62b1` history (`7010c2c`) instead of introducing new charting libraries.

## Notes

- Three files restored from `7010c2c` (`src/features/analytics/pages/growth-section.tsx`, `engagement-section.tsx`, and `usage-section.tsx`) are not wired into `src/routes/routes.tsx` because `registrations-section.tsx` and `app-usage-section.tsx` replaced them; they can be deleted cleanly if not needed for reference.
- `oxlint` reports two pre-existing `react(only-export-components)` warnings in `user-analytics-layout.tsx` and `recent-lists.tsx` with zero errors.
- Backend requirements identified for future completion of Phase 2 analytics requirements:
  1. Distinct calendar-month (Jan-Dec) active-user usage endpoint filtered by month/year.
  2. Student exam preference distribution endpoint (`SAT`, `ACT`, `Both`) from `user_profiles.target_test` / `user_exam_preferences` without double-counting students targeting both exams.
  3. Scaled score (`1600` / `36`), highest score, distinct student attempt count, and latest-attempt vs all-attempts toggle in `/admin/analytics/academic`.

## Next steps

- Restart the local backend server and verify all six tabs (`/overview`, `/registrations`, `/usage`, `/exams`, `/features`, `/parents`) load without 404 or schema errors.
- Decide whether to remove the unused `growth-section.tsx`, `engagement-section.tsx`, and `usage-section.tsx` files before merging.
- Implement the three remaining backend analytics endpoints/fields noted above if full Jan-Dec usage comparison, exam preference distribution, and scaled 1600/36 score cards are in scope for this release.

## Test plan

**Automated checks (all pass locally):**
- [x] `.\node_modules\.bin\tsc.cmd -b`: 0 TypeScript errors.
- [x] `.\node_modules\.bin\oxlint.cmd src/features/analytics src/components/analytics/analytics-kpi-card.tsx src/routes/routes.tsx`: 0 errors (2 pre-existing `react(only-export-components)` warnings in `user-analytics-layout.tsx` and `recent-lists.tsx`).
- [x] `.\node_modules\.bin\vite.cmd build`: production bundle built with no errors.
- [x] `.\node_modules\.bin\vitest.cmd run`: 22 test files passed, 133 tests passed (including 3 tests in `calculations.test.ts` and 5 tests in `user-analytics.test.tsx`).

**Manual checks (local):**
- [ ] Verify all six analytics tabs render live data against the restarted backend without 404 errors - not checked yet.
- [ ] Verify filter bar changes (`range`, `userType`, `platform`, `exam`, `comparison`), loading/error states, and responsive desktop/mobile layouts in browser - not checked yet.
