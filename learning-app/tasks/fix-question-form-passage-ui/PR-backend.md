# 2026-12-10 - question-passage-text (backend)

## Summary

A question could only point to a passage by id, so the admin had to create the passage with a separate call and then link it. Every edit that changed the text left the old passage behind, and the same text typed on several questions made several copies. This PR lets question create and edit take the passage text directly. The backend reuses a passage with the same text or saves a new one, and removes passages that nothing uses any more.

**No database migration and no change to how students see passages** - passages are still separate records that questions link to by id. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/modules/questions/schemas/question-request.schemas.ts` | Create and edit accept `passageText`. It is trimmed and an empty text becomes no passage. `passageId` is still accepted. |
| `src/modules/questions/questions.service.ts` | Create and edit pass `passageText` into the question input. `check` rejects `passageId` and `passageText` together. Edit now resolves the passage inside its transaction, the same way create does. Edit, delete and bulk delete remove the passages the question used to link to when nothing uses them any more (new `dropUnusedPassages`). |
| `src/modules/passages/repositories/passages.repository.ts` | New `findIdsUsedBy` (passages any revision of given questions links to) and `deleteUnused` (deletes the passages among those ids that no question revision links to). |
| `test/unit/question-upload.spec.ts` | Schema test for `passageText`. Delete tests now mock the passage repository and check that the cleanup runs. |
| `test/integration/question-upload.int-spec.ts` | New "passage text" group with four cases (see test plan). |
| `architecture.md` | One line in the admin question upload section describing the passage text flow and the cleanup. |

## Why

The admin question form now has a plain passage textarea instead of a passage dropdown. The old flow needed the admin to create a passage first, which left unused and duplicate passages. Doing it in the backend keeps one place that decides when to reuse, create or delete a passage.

The bulk import already reused passages by exact text, so most of the work was applying the same rule to single create and edit, plus the cleanup.

## How

**Reuse by text**: Create and edit call the existing `ensurePublished` for the passage text. It looks for a published passage of the same exam with exactly that text and creates one only if none exists. It runs under an advisory lock, so two saves with the same new text cannot create it twice.

**Cleanup**: Before an edit or delete, the service reads which passages the question's revisions link to. After the main transaction, `deleteUnused` deletes those that no question revision links to, retired revisions included. A passage that another question or an old revision still uses is kept, so students and past attempts keep the text they saw.

**Kept the same on purpose**: The `passageId` field still works for existing callers, the bulk import is untouched, and the `/admin/passages` endpoints are unchanged.

## Decisions made

**Old passages are deleted, not edited in place.** When a question's passage text changes, the question links to a reused or new passage and the old one is deleted only if nothing points to it. Editing in place was not chosen because other questions may share the passage and old revisions must keep the text students saw.

**The cleanup runs after the main transaction and ignores a foreign key error.** A save never fails because of cleanup. If another save links the passage at the same moment, the passage is simply kept. An unused passage left behind is harmless.

**The text is not stored on the question.** That would need a migration and changes to the student app and the mock exams, and would lose passages shared by several questions.

## Notes

- Passages that were already unused before this change are not removed. Only passages a question was linked to at the time of an edit or delete are cleaned up.
- The integration spec registers an admin before every test and hits the 5 per minute signup limit. For the run below the limits were raised with the `THROTTLE_*` environment variables. This was already the case before this PR.
- Lint (`npm run lint`) could not run here because the `tsgolint` binary fails to start on this machine, so lint was not checked.
- The admin panel needs this change. See `PR-admin.md`.

## Test plan

**Automated tests (all passing):**
- [x] `test/unit/question-upload.spec.ts`: `passageText` is trimmed and an empty text becomes null. Delete and bulk delete call the passage cleanup. Whole unit suite: 27 files, 271 tests passed.
- [x] `test/integration/question-upload.int-spec.ts` "saves the text as a passage and reuses the same text": two questions with the same text share one passage and one passage row exists.
- [x] `test/integration/question-upload.int-spec.ts` "rejects passageId and passageText together": returns 400.
- [x] `test/integration/question-upload.int-spec.ts` "removes the old passage when a draft changes its text": only the new text remains.
- [x] `test/integration/question-upload.int-spec.ts` "keeps a passage that another question still uses": deleting one of two questions keeps the shared passage. Whole spec: 45 passed.
- [x] Type check (`npm run typecheck`): no errors.
- [ ] Lint (`npm run lint`): not run, the lint tool does not start on this machine.
- [ ] Other integration specs: not run, only `question-upload.int-spec.ts` was run.

**Manual checks (local):**
- [ ] Editing a published question's passage text through the admin panel - not checked, the admin was not run against this backend. The edit path for a draft is covered by the integration test above, the published path (new revision, old one retired, old passage kept) is not covered by a test.
