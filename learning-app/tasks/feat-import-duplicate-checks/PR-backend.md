# 2026-12-07 - import-duplicate-checks (backend)

## Summary

The same question could be saved more than once, and one question could have two options with the same value. This PR refuses both, warns about questions that are worded almost the same during a bulk import, and adds an optional `source` field (for example "2024 SAT") to questions. Normal create, edit, import, practice and mock exam flows had to keep working; they are covered by tests, and the import flow was tried once in a browser before the source and similar wording work was added.

**Showing `source` in the mobile and web apps is not included on purpose** - the API sends it, but no student screen uses it yet. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/0024_question-content-hash.sql` (new) | Adds `question_revisions.content_hash` and its index. |
| `src/database/migrations/0025_question-source.sql` (new) | Adds `questions.source`. |
| `src/database/migrations/0026_question-stem-trigram.sql` (new) | Turns on the `pg_trgm` extension and indexes the question text. |
| `src/shared/assessment/content-identity.ts` (new) | Decides when two options or two questions are the same, and builds the content hash. |
| `src/shared/assessment/similarity.ts` (new) | Decides when two questions are probably the same one worded differently. |
| `src/modules/questions/questions.service.ts` | Refuses repeated options and duplicate questions on create, edit and restore. Saves `source`. One audit call is only reformatted. |
| `src/modules/questions/bulk-questions.service.ts` | Marks duplicates against saved questions and earlier rows by content hash, and adds a similar question to ready rows in a dry run. |
| `src/modules/questions/repositories/questions.repository.ts` | Queries for content hashes, advisory lock, similar stems and `source`. The old exact match query is removed. |
| `src/modules/questions/schemas/question-request.schemas.ts` | Accepts `source`, `stemImageHashes` and `optionImageHashes`. |
| `src/modules/questions/schemas/question-response.schemas.ts` | Returns `source`, and `contentHash`, `existingQuestionId` and `similar` on each bulk row. |
| `src/modules/questions/interfaces/question.interfaces.ts` | Types for the fields above. |
| `src/modules/media/media.service.ts`, `repositories/media.repository.ts`, `schemas/media-request.schemas.ts` | The upload presign takes an optional `fileHash` and saves it, so the same image uploaded twice counts as one. |
| `src/modules/passages/repositories/passages.repository.ts`, `interfaces/passage.interfaces.ts` | The published passage lookup also returns its text, which is part of the duplicate check. |
| `src/modules/practice/` (repository, service, interfaces, response schema) | Practice questions include `source`. |
| `src/modules/mock-exams/` (repository, service, interfaces, response schema) | Exam attempts and reviews include `source`. |
| `architecture.md` | Describes the source field and the duplicate rules. |
| `test/unit/content-identity.spec.ts` (new), `test/unit/similarity.spec.ts` (new) | Unit tests for the two new rule files. |
| `test/integration/question-upload.int-spec.ts`, `practice.int-spec.ts`, `mock-exams.int-spec.ts` | Tests for duplicates, similar wording and `source`. |
| `test/unit/practice.spec.ts` | Test data now has `source`. |

## Why

Admins upload questions in bulk and the same content could easily go in twice, so students could see it twice. Admins also wanted to record where a question appeared.

## How

**What counts as the same question**: same exam, text, passage, images and set of options. Case and extra spaces are ignored, and a plain number is compared by value (`06`, `6.0` and `6` are equal). Option order, the correct answer, the explanation and `source` do not count.

**Safe when two people save at once**: the save takes a database lock on the content hash, then checks again, so only one copy gets in.

**Similar wording only warns**: the text must be similar (`pg_trgm`), the numbers identical, any passage nearly the same and at least half of the options shared. Nothing is blocked by this, and no AI or outside service is used.

**Images**: they are compared by the SHA-256 of the file. A dry run takes the hashes of images that are not uploaded yet.

## Decisions made

**Duplicates are checked in code, not with a unique index.** All revisions of one question share a hash and old rows have none, so a unique index would not fit.

**Similar questions are a warning, not a block.** A text match can be wrong, so the admin decides.

**`source` is stored once per question, not per revision.** Students see the latest value, including on past attempts. Editing a published question still creates a new revision, as before.

## Bugs found while testing (already there before, not fixed here)

**1. Some integration tests fail without these changes.** An earlier full run had 11 failures in analytics, login, parent, practice and onboarding tests, in tests that also failed without this work. One of them is "right answer returns the explanation" in the practice tests.

## Notes

- Questions saved before migration 0024 have no content hash, so they are never reported as duplicates. Archive the old questions or save them again if they must be compared.
- Integration tests read the rate limits from `.env`. Raise the `THROTTLE_*_LIMIT` values for a test run, or some tests fail with rate limit errors.
- The old backend rejects the new request fields, so deploy this together with the admin PR (backend first).
- Saved questions that differ only by an image can still get the similar wording warning, because only text is compared there.
- A full rewrite in different words is not caught.

## Next steps

- Show `source` in the mobile and web apps when wanted.

## Test plan

**Automated tests (258 unit tests passing):**
- [x] `test/unit/content-identity.spec.ts`: reports repeated options, keeps options with different images apart, ignores option order, case and spacing
- [x] `test/unit/similarity.spec.ts`: matches a reworded question, keeps different numbers and stock stems apart
- [x] `npm test`: 27 files, 258 tests pass
- [x] `test/integration/question-upload.int-spec.ts`: 39 of 39 passed in an earlier run on a temporary database (duplicates, two saves at once, restore, similar wording, source)
- [ ] `test/integration/practice.int-spec.ts` and `mock-exams.int-spec.ts`: not run again for this document. In an earlier run the only failure was the old one listed above
- [x] `npx tsc --noEmit -p tsconfig.json`: passes
- [x] `npx oxlint src test`: one warning, in `analytics.int-spec.ts`, which this PR does not touch
- [ ] `npm run lint` (type aware): the `tsgolint` program does not start on this machine
- [x] `prettier --check` on the changed files: passes

**Manual checks (local):**
- [x] Imported a test file through the admin app against a temporary database, fixed a repeated option and imported the ready rows (before `source` and similar wording were added)
- [ ] Run the migrations on the shared database - waiting for a go-ahead
- [ ] Image upload with real file storage - not tried, to avoid writing to the real bucket
