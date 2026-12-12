# 2026-12-07 - import-duplicate-checks (admin)

## Summary

Bulk import could not fix a bad row without editing the file again, and did not catch many duplicates. List filters were lost on Back, the cards and tabs ignored most filters, and unsaved work could be lost without a warning. This PR rebuilds the import preview, adds duplicate warnings and a `source` field, fixes those list and form problems, adds topic filters and puts the exam editor loader on the button that was clicked.

Checked: all 144 tests and the type check pass. The basic import flow (fix a repeated option, import) was tried once in a browser against a temporary database. Most later changes were not tried in a browser.

**"Fast direct import" is removed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/content/pages/import-page.tsx` | The preview always shows first. Rows can be edited, removed and brought back. A ZIP can hold the question file and its images. Warns about missing images, rows left out and unsaved changes. |
| `src/features/content/components/import-results-table.tsx` (new) | The preview table with filters, 20 rows a page and bulk removal of duplicates. |
| `src/features/content/components/import-row-editor.tsx` (new) | Dialog to edit one row with the question form. |
| `src/features/content/components/similar-compare-dialog.tsx` (new) | Shows a possible duplicate side by side, with keep or remove. |
| `src/features/content/lib/import-run.ts` (new) | The check and import run, moved out of the page. |
| `src/features/content/lib/import-lines.ts` (new) | Finds repeated rows across the whole file. |
| `src/features/content/lib/similar-rows.ts` (new) | Finds rows of one file that are worded almost the same. |
| `src/features/content/lib/row-draft.ts` (new) | Turns a file row into form values and back. |
| `src/features/content/lib/content-normalize.ts` (new), `file-hash.ts` (new) | The same text rule as the backend, and the SHA-256 of an image. |
| `src/features/content/lib/bulk-file.ts`, `zip-images.ts` | `source` column, edited rows, image hashes, and CSV or XLSX files inside a ZIP. |
| `src/features/content/components/question-form.tsx` | Source field, repeated option errors, "Save row" mode for import and a warning before leaving. |
| `src/features/content/schemas/content.schemas.ts`, `api/content.api.ts`, `lib/question-mapping.ts` | The new API fields and the repeated option rule. |
| `src/features/content/pages/question-detail-page.tsx`, `question-form-page.tsx` | Shows the source. "Back to list" keeps the list filters, and the edit page now has that button. |
| `src/features/content/pages/questions-page.tsx` | Filters live in the address, new Topic filter, cards and tabs count with the filters. |
| `src/features/exams/pages/exams-page.tsx` | Filters live in the address, cards and tabs count with search and exam. |
| `src/features/content/api/content.queries.ts`, `src/features/exams/api/exams.queries.ts` | The count queries take the page filters. |
| `src/features/audit/pages/audit-page.tsx`, `api/audit.queries.ts` | Cards count with the chosen domain. |
| `src/features/content/pages/subjects-page.tsx`, `src/features/cooldown/pages/cooldown-page.tsx` | Cards and tabs count what the search shows. |
| `src/features/exams/components/question-picker.tsx` | New Topic filter in the "Add questions" dialog. |
| `src/features/exams/pages/exam-editor-page.tsx` | The loader stays on the clicked button, warns before leaving with unsaved changes, and goes back to the filtered list. |
| `src/components/common/filter-bar.tsx` | The search box keeps its own text, so the cursor does not jump while typing. |
| `src/hooks/use-url-filters.ts` (new), `src/lib/list-memory.ts` (new) | Keeps list filters in the address and remembers them for the way back. |
| `src/hooks/use-leave-guard.ts` (new), `src/components/common/leave-guard.tsx` (new) | Asks before leaving a form with unsaved changes. |
| `src/test/render.tsx` | Tests use a data router, as the app does. |
| `*.test.ts(x)` | Tests for the above. `import-page.test.tsx`, `import-lines.test.ts` and `question-picker.test.tsx` are new. |

## Why

Admins load many questions at once. They need to see and fix problems before anything is saved, and to avoid saving the same question twice. The list pages should keep showing what the admin asked for.

## How

**Preview first**: every file is checked with a dry run. Only ready rows are imported, and removed or broken rows are left out after a confirmation.

**Duplicates**: exact copies are marked using the content hash from the backend, also across separate requests. Rows with similar wording get a "Possible duplicate" warning but stay ready unless removed.

**Filters in the address**: Back and refresh show the same list. Changing a filter goes back to page 1.

**One loader per button**: the clicked action is held by the page, because saving an existing exam remounts the editor partway through.

## Decisions made

**Fast direct import is gone.** It saved rows before the admin could see problems, which does not fit with the editable preview.

**Possible duplicates do not block.** A text match can be wrong, so the admin decides, and "remove all duplicates" only removes exact copies.

**The text rules are repeated in the browser.** `content-normalize.ts` and `similar-rows.ts` copy the backend rules. Change both sides together.

## Bugs found while testing (already there before, not fixed here)

**1. The Preview blueprint dialog may close on a saved exam.** Preview saves first, which remounts the editor, and the dialog state lives inside it. This comes from reading the code and has not been tested.

**2. Audit Trail "Export CSV" may fail.** It opens the link with `window.open`, which does not send the login token. This comes from reading the code and has not been tested.

## Notes

- This needs the backend PR and its migrations (0024, 0025, 0026). Deploy the backend first. Without the migrations, saving and the import preview fail.
- A single duplicate question shows an error with no link to the existing one. The import preview does link to it.
- Lint warnings are only in files this PR does not touch.

## Next steps

- Check the two possible bugs above and fix them if they are real.

## Test plan

**Automated tests (144 passing):**
- [x] `src/features/content/pages/import-page.test.tsx`: preview first, remove and undo, filter and paging, bulk removal, similar wording, missing images, ZIP loading, fixing a repeated option
- [x] `src/features/content/lib/import-lines.test.ts`: repeats across requests, repeated ids, same rule as the backend
- [x] `src/features/content/lib/bulk-file.test.ts`: reads the optional source column
- [x] `src/features/content/lib/zip-images.test.ts`: returns question files apart from the images
- [x] `src/features/content/pages/content-pages.test.tsx`: takes the filters from the address and remembers them
- [x] `src/features/exams/pages/exams-pages.test.tsx`: asks before leaving with unsaved changes, keeps the loader on "Save and publish"
- [x] `src/features/exams/components/question-picker.test.tsx`: narrows the list to the chosen topic
- [x] `npx tsc -b`: passes
- [x] `npm run lint`: no warnings in changed files

**Manual checks (local):**
- [x] Imported a test file, fixed a repeated option in the editor and imported the ready rows, against a temporary database (an earlier version of this work)
- [ ] Possible duplicate warning, source field, filters, counts, topic filters and the loader in the browser - not tried, covered by the tests above where listed
- [ ] Image upload in the browser - not tried, to avoid writing to the real file storage
