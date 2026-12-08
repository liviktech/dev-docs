# 2026-12-08 - user-analytics-hours (backend)

## Summary

The engagement analytics endpoint (`GET /v1/admin/analytics/engagement`) previously only returned average duration per session (`avgSessionSeconds` and `sessionDuration[].avgSeconds`) using an automatic bucket size. It did not expose total active time, average hours spent per active user, or an explicit `groupBy` (`day`, `week`, `month`) parameter. This PR adds those fields and the `groupBy` query option on top of the existing `user_activity_daily.total_active_seconds` aggregates, with no database schema changes or migrations. Existing fields in the engagement response keep their exact names and behavior.

## What changed

| File | Change |
|---|---|
| `src/modules/analytics/schemas/analytics-request.schemas.ts` | Added `engagementQuerySchema` extending `reportFields` with optional `groupBy` (`day`, `week`, `month`) |
| `src/modules/analytics/dto/analytics.dto.ts` | Exported `EngagementQueryDto` from `engagementQuerySchema` |
| `src/modules/analytics/analytics-admin.controller.ts` | Updated `engagement` route to validate query params with `engagementQuerySchema` and `EngagementQueryDto` |
| `src/modules/analytics/schemas/analytics-response.schemas.ts` | Added `groupBy`, `kpis.totalActiveSeconds`, `kpis.avgHoursPerUser`, and `timeSpent` array to `engagementSchema` |
| `src/modules/analytics/services/analytics-reports.service.ts` | Updated `engagement` and `buildEngagement` to use `query.groupBy ?? autoBucket(f.window)`, include `bucket` in the report cache key, and compute `totalActiveSeconds`, `avgHoursPerUser`, and `timeSpent` |
| `test/unit/analytics-lib.spec.ts` | Added unit test cases for `engagementQuerySchema` (`groupBy` valid and invalid values) |

## Why

The admin panel User Analytics page needed to show how many hours users spend on the app on average on a daily, weekly, and monthly basis. The database and `AnalyticsReportsRepository.sessionsByBucket` already summed `total_active_seconds`, so only the request schema, response schema, and report service mapping needed to expose those numbers.

## How

**Explicit grouping**: `engagementQuerySchema` accepts an optional `groupBy` (`day`, `week`, or `month`). When omitted, `buildEngagement` falls back to `autoBucket(f.window)` so existing callers get the same grouping as before.

**Cache key isolation**: `AnalyticsReportsService.engagement` passes `bucket` into `this.cached('engagement', f, bucket, ...)` so daily, weekly, and monthly responses for the same date window do not overwrite each other in memory.

**Hours spent metrics**: `Snapshot` computes `avgHoursPerUser` using `ratio(base.activeSeconds / 3600, base.activeUsers, 2)`. Each row in `timeSpent` includes `bucket`, `totalHours` (`round(totalSeconds / 3600, 2)`), `avgHoursPerUser`, and `activeUsers`. All existing KPIs and `sessionDuration` fields remain untouched.

## Decisions made

**Extended `/admin/analytics/engagement` instead of adding a new endpoint.** Adding `timeSpent`, `groupBy`, and the two KPIs to `engagement` keeps all session and time-spent metrics in one call and reuses the existing `sessionsByBucket` and `activityByBucket` queries. A separate endpoint was not needed.

## Notes

- No database migrations were added or needed because `user_activity_daily.total_active_seconds` already exists and is populated by the analytics aggregation job.
- `npm run lint` (`oxlint --type-aware`) could not run in the local Windows sandbox because `tsgolint.exe` failed to spawn (`errno: -4094 UNKNOWN`).

## Test plan

**Automated tests (all 27 unit test files passing, 259 tests):**
- [x] `test/unit/analytics-lib.spec.ts`: `analytics request schemas > rejects unknown parameters and values` passes, including new assertions for `engagementQuerySchema` (`month` accepted, `hour` rejected)
- [x] `npm run typecheck` (`tsc --noEmit -p tsconfig.json`): passed with 0 errors
- [x] `npm test` (`vitest run`): 27 files, 259 tests passed
- [ ] `npm run lint` (`oxlint --type-aware --deny-warnings src/ test/`): could not run in local Windows sandbox (`tsgolint.exe` spawn error `-4094`)

**Manual checks (local):**
- [ ] Call `GET /v1/admin/analytics/engagement?range=30d&groupBy=day` (and `week`, `month`) against a running local database with session heartbeat data to verify `timeSpent` and `kpis.avgHoursPerUser` values in a live environment (not run locally; verified via TypeScript types and unit tests only)
