# 2026-12-10 - blueprint-composer-and-question-delete (backend)

## Summary

Previously, mock exams using blueprint sections could not be published (`409 BLUEPRINT_COMPOSER_NOT_AVAILABLE`), and admins had no API endpoints to permanently delete questions (single or bulk) or fetch distinct question `source` values for filtering.

This PR adds the per-attempt blueprint exam composer, unblocks publishing satisfiable blueprint exams, and adds `DELETE /admin/questions/:id`, `POST /admin/questions/bulk-delete`, and `GET /admin/questions/sources` (plus `source` list filtering). `nest build`, `tsc --noEmit`, and all `269` unit tests pass locally; `oxlint --type-aware` could not run in this Windows sandbox due to `tsgolint.exe` `spawnSync UNKNOWN`, and integration tests were not executed against Postgres here.

## What changed

| File | Change |
|---|---|
| `src/modules/mock-exams/blueprint-composer.logic.ts` (new) | Added `composeBlueprintModule` to pick `targetCount` distinct published questions per rule quota in cooldown order, with fallback across remaining eligible candidates in the module. |
| `src/modules/mock-exams/mock-exams.service.ts`, `repositories/mock-exams.repository.ts`, `interfaces/mock-exam.interfaces.ts` | Updated mock exam start flow to compose blueprint sections via `composeBlueprintModule` (tracking `usedQuestionIds` across manual and blueprint sections) and return `409` (`BLUEPRINT_INVALID`) if `targetCount` distinct questions cannot be filled. |
| `src/modules/exams/exams.service.ts`, `exams.controller.ts`, `repositories/exams.repository.ts` | Unblocked publishing blueprint exams when `blueprint.satisfiable` is true (keeping `422 BLUEPRINT_INVALID` when unsatisfiable), removed `409 BLUEPRINT_COMPOSER_NOT_AVAILABLE` messaging, and computed `questionCount` using `targetQuestionCount` for blueprint modules. |
| `src/modules/questions/questions.controller.ts`, `questions.service.ts`, `repositories/questions.repository.ts`, `dto/question.dto.ts`, `interfaces/question.interfaces.ts`, `schemas/question-request.schemas.ts`, `schemas/question-response.schemas.ts` | Added `DELETE /admin/questions/:id`, `POST /admin/questions/bulk-delete` (`1` to `100` unique UUIDs returning `{ deletedIds, failed }`), `GET /admin/questions/sources`, `source` filter parameter, and `source` field on question list rows. |
| `test/unit/mock-exams.spec.ts`, `test/unit/question-upload.spec.ts` | Added unit tests for `composeBlueprintModule`, satisfiable/unsatisfiable blueprint publishing, `bulkDeleteQuestionsRequestSchema`, single question delete, and bulk delete. |
| `test/integration/mock-exams.int-spec.ts`, `test/integration/question-upload.int-spec.ts` | Added integration test cases for blueprint exam publishing/composition and single/bulk question deletion. |

## Why

Admins needed blueprint-based mock exams to be publishable and playable by students instead of hitting a composer-unavailable error, and needed safe server-side deletion and source filtering to match the updated admin question bank UI.

## How

**Blueprint composition per attempt**: When starting a mock exam that has blueprint modules, `MockExamsService` seeds `usedQuestionIds` with all manually pinned questions in the exam, loads eligible published candidates grouped by rule and ordered by `cooldownGroup` (`unseen`, `past cooldown`, `cooling down`), fills each rule's derived quota (`deriveRuleCounts`), and falls back across remaining unused eligible candidates in the same module if any rule comes up short.

**Safe question deletion**: Single and bulk delete verify whether each question is referenced by a mock exam or student attempt. Unused questions (draft, published, or archived) are permanently deleted and logged in audit events, while referenced questions are rejected (`409` on single delete, or listed under `failed` in bulk delete).

**Source filter API**: Added `GET /admin/questions/sources` scoped by optional `exam` (`sat` or `act`) and added `source` filtering to `GET /admin/questions`.

## Decisions made

**Seed `usedQuestionIds` with manual sections before composing blueprint sections.** Tracking manual question IDs first guarantees a mixed exam (manual + blueprint sections) never repeats the same question across sections.

**Return partial results (`{ deletedIds, failed }`) on bulk delete.** Instead of failing the entire batch when one selected question is used in a mock exam or attempt, unreferenced questions are deleted and referenced/missing IDs are returned with reasons.

## Notes

- Changes are committed on `feat/parent-login` (`5496956` ahead of `origin/dev`).

## Test plan

**Automated tests (269 unit tests passing across 27 files):**
- [x] `test/unit/mock-exams.spec.ts`: `"picks weighted quotas in cooldown order without repeating questions"`, `"falls back across remaining module candidates when one rule is short"`, `"returns null when fewer than target distinct eligible questions exist"`, `"publishes a satisfiable blueprint exam and reports target questionCount"`, and `"rejects publishing with 422 BLUEPRINT_INVALID when bank has too few questions"` pass.
- [x] `test/unit/question-upload.spec.ts`: `"accepts unique UUIDs up to MAX_BULK_DELETE_IDS"`, `"rejects empty, duplicate, non-uuid, oversized, or unknown-key payloads"`, `"deletes an unused question and records an audit event"`, `"rejects single delete with 404 when missing and 409 when referenced"`, and `"bulk-deletes unused questions and skips referenced or missing ones"` pass.
- [x] `npm --prefix learning-app-backend run build`: `nest build` exits `0`.
- [x] `npm --prefix learning-app-backend run typecheck`: `tsc --noEmit -p tsconfig.json` exits `0`.
- [x] `npm --prefix learning-app-backend test`: `27` unit test files, `269` tests passed.
- [ ] `npm --prefix learning-app-backend run lint`: could not execute in this Windows sandbox (`spawnSync ... tsgolint.exe UNKNOWN`).
- [ ] `test/integration/mock-exams.int-spec.ts` and `test/integration/question-upload.int-spec.ts`: not executed in this session (requires test Postgres database).

**Manual checks (local):**
- [ ] Start a blueprint mock exam and trigger single/bulk question delete via Swagger or admin UI against a running local DB - not run in this session.
