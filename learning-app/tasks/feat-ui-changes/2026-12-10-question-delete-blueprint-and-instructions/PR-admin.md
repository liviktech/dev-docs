# 2026-12-10 - question-delete-blueprint-and-instructions (admin)

## Summary

Admins could not delete published questions from the question list or detail page, select multiple questions to bulk-delete, filter questions by `source`, or keep their scroll position when returning from a question detail view. In addition, the bulk import page prompted to discard changes after an import finished with removed rows, the Blueprint Rule `Weight (%)` input allowed typing values above `100`, and the instruction modal showed all SAT/ACT subjects even when a specific mock exam was selected.

This PR adds single and bulk question deletion, source filtering, list scroll restoration, post-import unsaved-state cleanup, `0` to `100` weight clamping in Blueprint Rules, and exam-scoped subject filtering in instruction assignments, alongside shared analytics chart components already added on `feat/ui-changes`. Typecheck, lint (`0` errors), and all `159` unit/component tests pass locally; live browser checks against the restarted backend were not run in this session.

## What changed

| File | Change |
|---|---|
| `.env.example` | Added commented production `VITE_API_BASE_URL` reference. |
| `src/components/analytics/analytics-composed-chart.tsx`, `analytics-date-filter.tsx`, `analytics-heatmap.tsx`, `analytics-stacked-bar-chart.tsx` (new), `analytics-kpi-card.tsx` | Shared Recharts analytics wrapper components, date filter, heatmap, and optional KPI detail subtitle on `feat/ui-changes` ahead of `origin/dev`. |
| `src/components/common/data-table.tsx` | Added `scrollContainerRef` prop and `ReactNode` column headers so the table header supports a select-all checkbox and pages can save/restore table scroll offsets. |
| `src/lib/list-memory.ts` | Added `rememberScroll`, `peekScroll`, and `clearScroll` helpers keyed by route and search query string. |
| `src/features/audit/lib/audit-formatters.ts` | Added labels for `content.question.delete` (`Delete Question`) and `content.question.bulk_delete` (`Bulk Delete Questions`). |
| `src/features/content/schemas/content.schemas.ts`, `api/content.api.ts`, `api/content.queries.ts` | Added `deleteQuestion` (`DELETE /admin/questions/:id`), `bulkDeleteQuestions` (`POST /admin/questions/bulk-delete` chunked in batches of `100`), `fetchQuestionSources` (`GET /admin/questions/sources`), `source` query param, and corresponding React Query hooks and schemas. |
| `src/features/content/pages/questions-page.tsx` | Added per-row and page-level selection checkboxes, bulk delete bar with confirmation dialog, row-level delete action for draft/published questions, `source` filter dropdown, and scroll saving/restoration when opening a question. |
| `src/features/content/pages/question-detail-page.tsx` | Added **Delete** button with confirmation dialog that navigates back to `listPath('/questions')` after deletion. |
| `src/features/content/pages/import-page.tsx` | Suppressed the unsaved-changes discard blocker once `stage === 'done' && ready === 0`. |
| `src/features/exams/components/section-editor.tsx` | Clamped Blueprint Rules `Weight (%)` input values to `[0, 100]` in `onChange`, rendered `''` when `weightPercent === 0` so clearing works cleanly, and added `htmlFor` / `id`. |
| `src/features/instructions/components/assignment-row.tsx` | Loaded `useExam(value.examId ?? undefined)` so selecting a specific exam restricts the **Subject or topic** dropdown to subjects present in that exam's `sections` (plus **Whole exam**), while **Every exam** keeps all subjects/topics for the chosen test; changing **Exam** resets `nodeId` to `null`. |
| `src/features/content/pages/content-pages.test.tsx`, `question-detail-page.test.tsx`, `import-page.test.tsx`, `src/features/exams/pages/exams-pages.test.tsx`, `src/features/instructions/pages/instructions-page.test.tsx` | Added tests for single delete, multi-select bulk delete, scroll restoration, post-import navigation without discard modal, blueprint weight cap/clear, and exam-scoped instruction subjects. |

## Why

Admins needed a fast way to clean up draft or published questions directly from the UI (individually or in bulk) without losing their place in long question tables, and needed guardrails in the exam blueprint and instruction modals so invalid weights (`> 100`) and unrelated exam subjects cannot be selected.

## How

**Single and bulk question deletion**: Both `QuestionsPage` and `QuestionDetailPage` call `useDeleteQuestion` / `useBulkDeleteQuestions` with explicit confirmation dialogs. On bulk delete, `bulkDeleteQuestions` chunks selected IDs in batches of `100` (matching the backend cap), drops deleted IDs from selection, reports any skipped/referenced items, and invalidates question and taxonomy caches.

**Scroll position memory**: `QuestionsPage` stores `table`, `main`, and `window` scroll offsets in `sessionStorage` via `rememberScroll` when navigating into a question detail page, and restores them in `useLayoutEffect` via `peekScroll` only when the query string matches.

**Blueprint weight clamping**: HTML `max={100}` alone does not block typing or pasting values like `150`, so `onChange` parses and clamps values between `0` and `100` (`Math.min(100, Math.max(0, parseFloat(raw)))`) and displays `''` when `weightPercent === 0`.

**Instruction subject filtering**: `AssignmentRow` keeps all test subjects available when **Every exam** (`examId === null`) is selected (supporting practice and cross-exam instructions), and filters `useTaxonomy(value.exam)` against `selectedExam.data.sections` when a specific exam is selected.

## Decisions made

**Keep "Every exam" in the instruction modal.** Practice instructions and cross-exam instructions rely on `examId === null`, so filtering subjects only applies when a specific mock exam is chosen rather than removing **Every exam**.

**Reset `nodeId` to `null` when switching exams in an instruction row.** Resetting to **Whole exam** prevents a previously chosen subject from a deleted or previous selection from staying selected under an exam that does not contain that subject.

## Notes

- All admin changes are committed on `feat/ui-changes` (`064f85b` ahead of `origin/dev`).
- `npm --prefix learning-app-admin run lint` reports `0` errors and `12` pre-existing warnings in unrelated existing files.

## Test plan

**Automated tests (159 passing across 26 files):**
- [x] `src/features/content/pages/content-pages.test.tsx`: `"deletes a published question from the row actions menu"`, `"multi-selects questions and bulk-deletes them"`, and `"restores table scroll position when returning from a question detail page"` pass.
- [x] `src/features/content/pages/question-detail-page.test.tsx`: `"deletes a published question after confirmation and navigates back to the list"` passes.
- [x] `src/features/content/pages/import-page.test.tsx`: `"does not ask to discard changes after import finishes with removed rows"` passes.
- [x] `src/features/exams/pages/exams-pages.test.tsx`: `"caps blueprint rule weight at 100 and clears cleanly"` passes.
- [x] `src/features/instructions/pages/instructions-page.test.tsx`: `"filters subjects and topics by the selected exam"` passes.
- [x] `npm --prefix learning-app-admin run typecheck`: `tsc -b` exits `0`.
- [x] `npm --prefix learning-app-admin run lint`: `oxlint` exits `0` (`0` errors, `12` pre-existing warnings).
- [x] `npm --prefix learning-app-admin test`: `26` test files, `159` tests passed.

**Manual checks (local):**
- [ ] Open Question List, Question Detail, Bulk Import, Exam Blueprint section editor, and New Instruction modal against a running backend in browser - not run in this session; covered by Vitest component tests.
