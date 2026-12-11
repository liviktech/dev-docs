# 2026-12-10 - question-form-passage-ui-fixes (admin)

## Summary

The Add and Edit question pages showed two scrollbars with white space under the form, the Passage field was a dropdown with a "New passage" pop-up, some inputs (the Explanation textarea, checkboxes, radio buttons) had a tinted background instead of white, the "Average session duration" chart on User Analytics clipped its left axis numbers, and the domain filter on the Audit Trail page cut off its text. This PR fixes all five in the admin panel only.

The passage is now a plain textarea on the question form and on the import row editor. The old passage dropdown, the "New passage" button and the passage pop-up are removed.

## What changed

| File | Change |
|---|---|
| `src/layouts/dashboard-layout.tsx` | The page area is now `relative` and, on desktop, the outer shell no longer scrolls (`md:h-svh md:overflow-hidden`). This removes the second scrollbar and the white space under the form. |
| `src/components/ui/textarea.tsx` | Background changed from transparent to white (`bg-background`). Removed the dark tint. |
| `src/components/ui/checkbox.tsx` | Added a white background. |
| `src/components/ui/radio-group.tsx` | Added a white background to the radio item. |
| `src/components/analytics/analytics-chart-parts.tsx` | The value axis width now depends on the value format (number 44, decimal 44, percent 48, duration 68), so labels like "26m 40s" fit. |
| `src/features/audit/pages/audit-page.tsx` | The Domain filter is now `w-72!` so it beats the `w-44` that `FilterBar` forces on every dropdown. |
| `src/features/content/components/question-form.tsx` | Replaced the Passage dropdown, "New passage" button and pop-up with a "Passage (optional)" textarea and a live preview. |
| `src/features/content/components/passage-dialog.tsx` (deleted) | The pop-up for creating a passage. No longer used. |
| `src/features/content/schemas/content.schemas.ts` | The form now has a `passage` text field. Removed `passageId`, `filePassage`, `NO_PASSAGE`, `FILE_PASSAGE`, the passage form schema and the passage list schema. |
| `src/features/content/lib/question-mapping.ts` | `toQuestionBody` sends `passageText` (the trimmed text, or null when empty). `toFormValues` fills the textarea from the saved passage. |
| `src/features/content/pages/question-form-page.tsx` | Add and Edit pages just save the question. No separate passage call. |
| `src/features/content/api/content.api.ts` | `QuestionBody` has `passageText` instead of `passageId`. Removed `fetchPassages` and `createPassage` (nothing calls them any more). |
| `src/features/content/api/content.queries.ts` | Removed `usePassages`, `useCreatePassage` and the passage query keys. |
| `src/features/content/lib/row-draft.ts` | The import row editor uses the passage text directly. Removed the chosen passage id. |
| `src/features/content/lib/bulk-file.ts` | Removed the passage id from edited import rows and from the rows sent to the API. |
| `src/features/content/lib/similar-rows.ts` | Reads the passage text straight from the row. |

## Why

These were five UI problems reported on the admin panel. The scrollbar, background, axis and dropdown fixes are small. The real work was the passage change, because it touches the form, the import editor, the API helpers and the schemas.

## How

**Double scrollbar**: The hidden inputs that Radix checkboxes and radios render are absolutely positioned. With no positioned parent they escaped the scrolling page area and stretched the whole document, which gave a second scrollbar and empty space. The page area is now the positioned parent, and the outer shell is clipped on desktop.

**Passage textarea**: The form holds the passage as text and sends it with the question as `passageText`. The backend reuses a passage with the same text or saves a new one, and removes passages that nothing uses any more.

**White inputs**: The change is in the shared UI components, so every page gets it. Inputs and selects already had a white background. Disabled inputs keep their muted grey on purpose.

**Axis width**: Each axis format has its own width, so every duration chart gets the wider axis, not just the session duration one.

**Audit filter**: `FilterBar` sets `w-44` on all its children with a selector that is stronger than a normal width class, so the earlier `w-72` had no effect. The `!` makes the wider width win. Other pages keep `w-44`.

## Decisions made

**Passages are still separate records in the backend.** A question still points to a passage by id. I did not store the text on the question itself because that needs a database migration and changes to the student app. The backend now takes `passageText` on question create and edit, reuses a passage with exactly the same text, and otherwise saves a new one.

**Old passages are removed, not edited in place.** When a question's passage text changes, the backend links the question to a reused or new passage, and deletes the old one only if no question revision (retired ones included) still points to it. Editing in place was not chosen because other questions may share the passage and old revisions must keep the text students saw.

**The backend change is in its own PR.** See `PR-backend.md`. It adds `passageText` to question create and edit, the cleanup of unused passages, and tests. `passageId` still works there.

**Import row editor cannot pick an existing passage any more.** It now takes passage text only, like the question form.

## Notes

- Checked locally: `npx tsc -b` has no errors, and `npx vitest run` passes (26 files, 160 tests).
- `npx oxlint` reported only warnings that were there before (only-export-components, set-state-in-effect, jsx-key) and no errors. It was run before the last small edit to the audit page, and `tsc` was run after it.
- The line endings of all changed files were kept as they were in the working copy.
- This admin change depends on the backend PR (`PR-backend.md`). Merge and deploy them together.
- This admin change depends on the backend change. Against a backend without `passageText`, the request is rejected because the body no longer matches.

## Test plan

**Automated tests (all passing):**
- [x] Full unit test run (`npx vitest run`): 26 files, 160 tests passed. No test files were changed in this PR.
- [x] Type check (`npx tsc -b`): no errors.
- [x] Lint (`npx oxlint`): no errors, only old warnings.

**Manual checks (local):**
- [ ] Add and Edit question pages show one scrollbar and no white space under the form - not checked in a browser. The cause was found by reading the code.
- [ ] Passage textarea saves and edits a question with a passage - not checked in the admin UI. The backend side is covered by integration tests in the backend repo (same text reused, changed text replaces the old passage, shared passage kept).
- [ ] Explanation textarea, checkboxes and radio buttons are white on every page - not checked in a browser.
- [ ] User Analytics "Average session duration" axis shows every label - not checked in a browser.
- [ ] Audit Trail Domain dropdown shows the full option text - not checked in a browser. The first attempt did not work because of the `w-44` override, the second one has only been type checked.
