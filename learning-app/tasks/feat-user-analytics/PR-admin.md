# 2026-12-08 - user-analytics-tabs (admin)

## Summary

The User Analytics page previously only showed monthly parent and child registration counts using year and month dropdowns (`/admin/analytics/registrations`). It did not show custom `from` to `to` user growth comparisons, daily/weekly/monthly hours spent, peak login and activity hours, or most-used feature charts. This PR replaces that single-chart view with a 3-tab User Analytics page backed by the `overview`, `growth`, `engagement`, `usage`, and `features` endpoints, sharing one URL-synced filter bar.

## What changed

| File | Change |
|---|---|
| `src/features/analytics/schemas/analytics.schemas.ts` | Added Zod schemas and TypeScript types for `growthSchema`, `engagementSchema`, `usageSchema`, and `featuresSchema` |
| `src/features/analytics/api/analytics.api.ts` | Added `fetchGrowth`, `fetchEngagement`, `fetchUsage`, and `fetchFeatures` request functions |
| `src/features/analytics/api/analytics.queries.ts` | Added React Query keys and `useGrowth`, `useEngagement`, `useUsage`, and `useFeatures` hooks |
| `src/features/analytics/components/analytics-filter-bar.tsx` (new) | Shared filter bar with preset ranges, custom `From` and `To` date inputs, comparison selector, user type, and platform filters |
| `src/features/analytics/components/growth-tab-panel.tsx` (new) | Tab 1 panel with growth KPIs, daily `Selected period` vs `Previous period` / `Previous year` comparison line chart, registrations by user type, and cumulative users chart |
| `src/features/analytics/components/engagement-tab-panel.tsx` (new) | Tab 2 panel with total time spent and avg hours/user KPIs, `Daily`/`Weekly`/`Monthly` hours spent bar chart, avg session duration trend, 24-hour peak activity chart, day-of-week chart, and DAU/WAU/MAU trend |
| `src/features/analytics/components/features-tab-panel.tsx` (new) | Tab 3 panel with top feature KPIs, most-used features and adoption % horizontal bar charts, feature trend line chart, and feature breakdown table |
| `src/features/analytics/pages/user-analytics-page.tsx` | Rebuilt page around `AnalyticsFilterBar`, `AnalyticsReportNote`, `SectionTabs`, and the three tab panels with URL-synced `tab` and filter params |

## Why

The admin panel needed visual charts and graphs on User Analytics for three questions: user growth comparison over a custom `from` to `to` window, average hours spent (daily, weekly, monthly) plus peak login/activity hours, and which features are used most. Most of the backend endpoints already existed, so the work was wiring them into the admin client and organizing them into three tabs.

## How

**Shared URL-synced filters**: `UserAnalyticsPage` reads and writes `tab` (`growth`, `engagement`, `features`) and `AnalyticsFilters` (`parseFilters` / `filtersToParams`) in the URL search params so every tab shares the same date range, comparison, user type, and platform selection. When `range` is `custom`, `AnalyticsFilterBar` renders `From` and `To` date inputs clamped so `from <= to <= today`.

**Tab 1 (User Growth)**: `GrowthTabPanel` plots `overview.userGrowth` (`newUsers` vs dashed `previousNewUsers`) for day-by-day comparison over the chosen window, alongside `growth.registrations` and stacked `growth.cumulative` with a `Daily` / `Weekly` / `Monthly` / `Auto grouping` selector.

**Tab 2 (Engagement & Peak Times)**: `EngagementTabPanel` lets the admin switch `engagement.timeSpent` and `engagement.sessionDuration` between `Daily`, `Weekly`, and `Monthly` granularity, while `useUsage` renders the 24-hour activity distribution (`usage.hourly`), day-of-week chart (`usage.dayOfWeek`), and peak hour/day summary.

**Tab 3 (Feature Usage)**: `FeaturesTabPanel` sorts `features.features` by `totalEvents` descending, highlights the top feature by events and unique users, charts events vs unique users and adoption %, plots the top 5 active features over time (`features.trend`), and lists funnel counts (`started`, `completed`, `completionPct`) in a table.

## Decisions made

**Three tabs using `SectionTabs` instead of one long scrolling page.** Grouping into `User Growth`, `Engagement & Peak Times`, and `Feature Usage` matches the existing `SectionTabs` pattern in the admin app, keeps each tab focused, and avoids fetching all five analytics endpoints on initial load.

**Mapped chart rows in `FeaturesTabPanel` without `hasData`.** `BaseChartProps` requires `ChartRow` values to be `string | number | null | undefined`, while `featuresSchema` includes a boolean `hasData` flag. Mapping a `chartFeatures` projection keeps the chart props strictly typed without changing shared chart types.

## Test plan

**Automated tests (all 25 test files passing, 149 tests):**
- [x] `npm run typecheck` (`tsc -b`): passed with 0 errors
- [x] `npm run lint` (`oxlint`): passed with 0 errors (9 pre-existing warnings in unrelated files)
- [x] `npm test` (`vitest run`): 25 files, 149 tests passed (including `src/features/analytics/lib/analytics-lib.test.ts` and `src/features/analytics/components/recent-lists.test.tsx`)

**Manual checks (local):**
- [ ] Open `/analytics` (User Analytics) in a browser against a running backend, test `Custom range` (`From` / `To`) comparison, switch `Daily`/`Weekly`/`Monthly` on Engagement & Peak Times, and verify Feature Usage charts render live data (not run live against a backend here; verified via TypeScript, lint, and unit test suite)
