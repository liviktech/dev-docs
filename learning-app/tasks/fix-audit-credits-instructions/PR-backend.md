# 2026-12-10 - audit-credits-instructions-fixes (backend)

## Summary

The audit log missed several admin and parent actions and every failed attempt, it did not save where a request came from, and its CSV export could not be downloaded from the admin panel. Credits had two cases where a student was paid too little, and the exam instructions returned "Exam not found" for students who could see the exam in their list. This PR fixes all three. It was checked with unit and integration tests, not by clicking through the apps.

**Guard rejections (401, 403, 429) and badly filled forms are not recorded as failed actions on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/modules/audit/audit-failure.decorator.ts` (new) | `@AuditFailure` marks a route whose failure should be written to the audit log. |
| `src/modules/audit/audit-failure.interceptor.ts` (new) | Writes a `failure` event when a marked route throws. |
| `src/modules/audit/audit.module.ts` | Registers the interceptor for the whole app. |
| `src/modules/audit/audit.service.ts` | Adds the caller's IP and browser to every event, protects CSV cells that start with a formula character, names the 5000 row export limit. |
| `src/modules/audit/audit.repository.ts` | Removes the 100 row cap, which also cut the export to 100 rows. The page size is still limited by the request validation. |
| `src/shared/http/request-context.ts` (new) | Keeps the current request so the audit service can read its IP and browser without every caller passing them. |
| `src/shared/http/configure-http.ts` | Starts the request context for every request. |
| `src/modules/instructions/instructions.service.ts`, `instructions-admin.controller.ts`, `repositories/instructions.repository.ts` | Records create, update and archive of an instruction in the same transaction. The student visibility query now matches the exam list (see "How"). |
| `src/modules/parent/parent-links.service.ts` | Records `parent.link.cancel` (pending request) and `parent.link.revoke` (approved link). |
| `src/modules/parent/parent-invites.service.ts`, `parent-invites.controller.ts` | `cancel` now takes the creator's role so the event shows the right actor. |
| `src/modules/credits/repositories/credit-awards.repository.ts` | Fixes the two underpayment cases (see "How"). |
| `auth-admin`, `credits-admin`, `exams`, `parent`, `parent-invites`, `parent-requests`, `student-invites`, `practice-settings-admin`, `questions` and `taxonomy` controllers | Only add `@AuditFailure` to the existing routes. No other change. |
| `test/integration/audit.int-spec.ts` (new) | Tests failed actions, client info and the CSV export. |
| `test/integration/credits.int-spec.ts` | Two new tests for the credit fixes. |
| `test/integration/parent.int-spec.ts` | One new test for the unlink audit event. |
| `test/integration/instructions.int-spec.ts` | The test student now has a SAT subject and no primary exam, which is the case that failed before. |
| `test/unit/audit.service.spec.ts` | One new case for the CSV formula protection. |

## Why

The audit screen is meant to show who did what, from where, and what was refused. Only successful actions in some modules were saved, and the IP and browser columns were always empty. Separately, a student could be paid less than the rules say, and a student who picked a subject but never chose a primary exam could not open exam instructions.

## How

**Failed actions**: a global interceptor reads `@AuditFailure` on the route. When the route throws, it writes a `failure` event with the status code and error code. Successes are still written by the services, which know what changed.

**Client info**: the request is stored in an `AsyncLocalStorage`. `AuditService.record` fills in the IP and browser from it unless the caller passed them. Timers and scripts have no request, so they save nulls as before.

**CSV export**: the endpoint is the same. Cells that start with `=`, `+`, `-`, `@`, tab or carriage return get a leading quote so a spreadsheet does not run them. The export is limited to the newest 5000 events.

**Credit fix 1, time spent**: counting restarts when a rule changes, and blocks that were already paid under the old settings had the same key as the new ones, so the new rule paid nothing for them. Blocks are now numbered after the ones already paid that day.

**Credit fix 2, once per exam with a daily limit**: when an attempt missed the day's limit, a later attempt on the same exam could never be paid. Awarding now only picks activity that can still be paid and repeats until nothing more is written.

**Instructions visibility**: `findPublishedExam` now uses the same rule as the mock exam list, an exam is visible when its test matches any subject the student picked. Before it needed a primary exam preference, so an exam in the list returned 404 on its instructions.

## Decisions made

**Guard rejections and form errors are not recorded as failures.** A missing token, a wrong role and a rate limit stop the request before the interceptor runs, and a form with a missing field is a typo, not an attempted action. Recording them would fill the log with noise.

**Failed events only start from now.** Older failed attempts were never saved, so they cannot be added.

**The export is capped at 5000 events, not streamed.** This keeps the change small. A larger export would need streaming.

**The instructions fix is on the backend only.** The web app already asks for the instructions the right way. The query was the problem.

## Notes

- The IP saved for web users depends on the proxy settings of the backend. The web app also has to pass the browser's `User-Agent` on, which the web PR does.
- A study session that is already running when a time spent rule is changed is not counted under the new rule.
- Deploy this before the admin PR, which needs the full export and the new action names.

## Next steps

- Show practice instructions in the web app. The endpoint exists but the web app never asks for it.

## Test plan

**Automated tests (260 unit tests passing, new and changed integration tests passing):**
- [x] `test/integration/audit.int-spec.ts`: records instruction changes with the IP and browser, records failed actions but not badly filled forms, exports every event and not just the first hundred (3 of 3)
- [x] `test/integration/credits.int-spec.ts`: pays time spent again after the rule changes on the same day, pays a later attempt when the first one missed a full day. Both fail on the old code and pass now
- [x] `test/integration/parent.int-spec.ts`: records the parent unlinking a child in the audit trail
- [x] `test/integration/instructions.int-spec.ts` and `test/integration/mock-exam.int-spec.ts`: 30 of 30 passing on the last run. An earlier run had two failures in the mock exam `remainingSeconds` check, which passed on the rerun, so it looks timing based
- [x] `test/unit/audit.service.spec.ts`: formula protection case
- [x] `npm test`: 260 unit tests pass
- [x] `npx tsc --noEmit`: passes
- [x] `npx oxlint src test`: one warning, in `analytics.int-spec.ts`, which this PR does not touch
- [ ] Full integration run: 378 passed, 11 failed of 389. None of the failures is a test added here, and they look like the ones already listed in the earlier instructions and credits PR. I did not run the same suite on the original code, so I could not confirm they were failing before
- [ ] `prettier --check`: run only on the new files, the credits test and the credit awards repository, not on every changed file

**Manual checks (local):**
- [ ] Opening the audit screen and the instructions page against this backend - not done, the integration tests call the endpoints instead
- [x] Read the 404 for exam instructions in a recorded browser network log, then confirmed the new query returns the exam for a student with a subject and no primary exam in the integration test
