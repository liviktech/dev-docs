# 2026-11-30 - restore-analytics-endpoints (backend)

## Summary

Restored the six deleted admin analytics GET endpoints (`/growth`, `/engagement`, `/usage`, `/features`, `/academic`, and `/parents`) along with their request/response Zod schemas, DTOs, repositories, service methods, and Vercel/Nest build outputs so the Admin Portal User Analytics tabs stop failing with `Cannot GET /api/v1/admin/analytics/...` 404 errors.

No database migrations or table schema changes are required for these restored endpoints because they read exclusively from existing `users`, `user_profiles`, `analytics_user_daily`, `analytics_daily`, `analytics_feature_daily`, `assessment_attempts`, `assessment_attempt_items`, `assessment_attempt_item_options`, and `parent_student_links` tables.

Type checking, Nest build, Vercel bundle build, `oxlint`, and all 214 unit tests pass locally. Integration tests (`test/integration/analytics.int-spec.ts`) were not run.

## What changed

| File | Change |
|---|---|
| `src/modules/analytics/analytics-admin.controller.ts` | Restored `@Get('growth')`, `@Get('engagement')`, `@Get('usage')`, `@Get('features')`, `@Get('academic')`, and `@Get('parents')` handlers under `admin/analytics` v1 alongside existing `overview`, `registrations`, `recent-activity`, `recent-registrations`, and `backfill`. |
| `src/modules/analytics/services/analytics-reports.service.ts` | Merged `growth`, `engagement`, `usage`, `features`, `academicReport`, and `parents` service logic back alongside `registrations`. |
| `src/modules/analytics/repositories/analytics-reports.repository.ts` | Restored daily engagement/growth/usage/feature/parent aggregation queries. |
| `src/modules/analytics/repositories/analytics-academic.repository.ts` (new) | Restored academic/exam SQL queries with `ANSWERED_SQL` updated to check both `i.selected_option_id IS NOT NULL` and `EXISTS (SELECT 1 FROM assessment_attempt_item_options io WHERE io.item_id = i.id)`. |
| `src/modules/analytics/analytics.module.ts` | Registered `AnalyticsAcademicRepository` in module providers. |
| `src/modules/analytics/analytics.constants.ts` | Restored `PARENT_FEATURES` and `PARTS_OF_DAY` constants. |
| `src/modules/analytics/schemas/analytics-request.schemas.ts`, `dto/analytics.dto.ts` | Restored `growthQuerySchema`, `academicQuerySchema`, `GrowthQueryDto`, and `AcademicQueryDto`. |
| `src/modules/analytics/schemas/analytics-response.schemas.ts` | Restored `growthSchema`, `engagementSchema`, `usageSchema`, `featuresSchema`, `academicSchema`, and `parentsSchema` response contracts and renamed the registrations inner growth subschema to `registrationGrowthSchema` to prevent symbol collision. |
| `test/unit/analytics-lib.spec.ts` | Restored `growthQuerySchema` validation test assertions. |

## Why

Earlier cleanup removed the six multi-tab analytics routes from `AnalyticsAdminController` and supporting files, causing every User Analytics sub-tab in the admin portal (`Growth`, `Engagement`, `Usage`, `Features`, `Exams & Scores`, `Parents`) to receive HTTP 404 responses. Restoring these endpoints unblocks the admin dashboard without altering any existing database tables or the newer `registrations` endpoint.

## How

**Controller and service restoration**: Restored the six `@Get(...)` route handlers on `AnalyticsAdminController` using the existing `AnalyticsAdminGuard` (Admin auth guard) and Zod validation pipes (`GrowthQueryDto`, `AcademicQueryDto`, `AnalyticsRangeQueryDto`). All report aggregation methods live in `AnalyticsReportsService` so `overview`, `registrations`, and the six restored tabs share common date-range resolution and rollups.

**Multi-select question compatibility in Academic queries**: Updated `ANSWERED_SQL` in `AnalyticsAcademicRepository` to count an attempt item as answered when either `i.selected_option_id IS NOT NULL` or a row exists in `assessment_attempt_item_options` (`EXISTS (SELECT 1 FROM assessment_attempt_item_options io WHERE io.item_id = i.id)`), ensuring multi-select exam items are not misclassified as unanswered.

**Schema deduplication**: Kept the registrations endpoint's nested `growth` object contract intact while renaming its Zod export from `growthSchema` to `registrationGrowthSchema` in `analytics-response.schemas.ts` so it does not collide with the top-level `/growth` response schema (`growthSchema`).

## Decisions made

**Zero database migrations for this restore.** Audited the queries against the current database schema and confirmed all required tables and columns already exist, deferring new schema columns/queries (such as `scaled_score` or `target_test` preference aggregation) to a separate scoped change.

**Rebuild `dist/` and `api/_app.mjs`.** Re-ran both `nest build` and `scripts/build-vercel.mjs` after restoring the controller routes so any local server or Vercel entrypoint picks up all 11 routes immediately once restarted.

## Notes

- Existing `overview`, `registrations`, `recent-activity`, `recent-registrations`, and `backfill` endpoints remain unchanged.
- Any already-running local Node/Nest backend process must be restarted so the updated routes in `dist/` are served.
- Remaining analytics gaps still outside this restore (require separate backend implementation later): calendar-month (Jan-Dec) distinct active user usage endpoint, student `SAT` / `ACT` / `Both` preference breakdown from `user_profiles`, and 1600/36 scaled score, highest score, distinct student attempt counts, and latest-attempt toggle in `/academic`.

## Next steps

- Restart the running backend process and verify HTTP 200 responses on `/api/v1/admin/analytics/growth`, `/engagement`, `/usage`, `/features`, `/academic`, and `/parents`.
- Run integration tests (`test/integration/analytics.int-spec.ts`) against a test Postgres instance.
- Plan a follow-up backend task for Jan-Dec monthly usage %, SAT/ACT exam preferences, and scaled 1600/36 scores if required by the Admin Analytics roadmap.

## Test plan

**Automated checks (unit & static checks pass locally):**
- [x] `.\node_modules\.bin\tsc.cmd --noEmit`: 0 errors.
- [x] `.\node_modules\.bin\nest.cmd build` and `node scripts/build-vercel.mjs`: succeeded with 0 errors; inspected compiled controller metadata confirming all 11 `admin/analytics` routes.
- [x] `.\node_modules\.bin\oxlint.cmd --type-aware --deny-warnings src/modules/analytics test/unit/analytics-lib.spec.ts`: 0 errors, 0 warnings.
- [x] `.\node_modules\.bin\vitest.cmd run test/unit`: 22 test files passed, 214 tests passed.

**Integration and runtime checks:**
- [ ] Run `test/integration/analytics.int-spec.ts` against Postgres - not run.
- [ ] Hit all six restored endpoints locally with an admin bearer token after restarting the server - not checked yet.
