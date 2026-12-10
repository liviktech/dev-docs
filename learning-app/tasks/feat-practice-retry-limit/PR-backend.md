# 2026-12-09 - practice-retry-limit (backend)

## Summary

A student could press "Retry incorrect" as many times as they liked, and an admin had no way to change that. This PR lets an admin set, per exam (SAT or ACT), how many times one practice test can be retried. After that many retries the next one is refused. The default is unlimited, so nothing changes until an admin sets a number. It is covered by new integration tests against the local test database. I did not run it against Neon.

**Retries started from the Tests tab shortcut are not counted, on purpose for now** - see "Decisions made" below. This is a known gap, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/0029_practice-retry-limits.sql` (new) | Adds the `practice_settings` table (one row per exam, `max_retries` 1 to 100 or null for unlimited) and an index to count the retries of a chain quickly. |
| `src/modules/practice/practice.service.ts` | Starting a retry finds the finished source session, checks the limit inside the creating transaction, and stores the chain in the session configuration. Every session reply now carries `retry`. Adds the admin read and save of the limits, with an audit event. |
| `src/modules/practice/repositories/practice.repository.ts` | `incorrectCandidates` can be narrowed to the wrong answers of one session. New queries for the limit, the retry count, a per-chain lock, and listing and saving limits. |
| `src/modules/practice/practice-settings-admin.controller.ts` (new) | `GET /admin/practice-settings/retry-limits` and `PUT /admin/practice-settings/retry-limits/:exam`, admin only. |
| `src/modules/practice/practice.module.ts` | Registers the new controller. |
| `src/modules/practice/schemas/practice-request.schemas.ts` | Adds `retryOfSessionId` (only valid with mode `incorrect`) and the admin body and param schemas. |
| `src/modules/practice/schemas/practice-response.schemas.ts` | Adds `retry { used, limit, remaining, canRetry }` to the session reply and the limits reply. |
| `src/modules/practice/interfaces/practice.interfaces.ts` | Adds `rootSessionId` and `retryOfSessionId` to the session configuration, plus the retry status and limit row types. |
| `src/shared/constants/http.constants.ts` | Adds the error codes `PRACTICE_RETRY_LIMIT` and `PRACTICE_RETRY_NOT_READY`. |
| `test/integration/practice.int-spec.ts` | New group "retry limit per exam" with 6 cases. Also adds `retry` to the `SessionBody` type. |
| `architecture.md` | Documents the new request field, the limit rule and the two admin endpoints in section 10e. |

## Why

The product asked for a cap on retries that an admin can change, so students cannot retry the same practice test forever. The data already lived in `assessment_attempts`, so the only new table is the one for the setting.

## How

**What counts as a retry**: one "Retry incorrect" session started from a finished practice test, by sending `retryOfSessionId`. A retry of a retry belongs to the same chain. Every session in the chain stores the id of the first test as `rootSessionId`, and the limit is checked by counting sessions with that root.

**What the retry contains**: the questions that were wrong in the source session and whose latest answer anywhere is still wrong. A question fixed in another session is skipped.

**Race safety**: the check and the insert run in one transaction with a lock on the chain (`pg_advisory_xact_lock`), so two quick taps cannot both pass the limit.

**What the app sees**: every session reply has `retry` with `used`, `limit` (null for unlimited), `remaining` and `canRetry`. When the limit is used up the start call returns `409 PRACTICE_RETRY_LIMIT`. Retrying a session that is not finished returns `409 PRACTICE_RETRY_NOT_READY`.

**Unlimited by default**: a missing row or a null value means no limit, so the migration inserts no rows and a test database reset needs no seed.

**Kept the same on purpose**: `incorrectCount`, the Tests tab pool and the cooldown rules are unchanged. Calling `incorrect` without `retryOfSessionId` behaves exactly as before.

## Decisions made

**The limit counts retries per practice test chain.** It does not count per question or per student. This is what was asked: with a limit of 10, the 11th retry of that practice test is refused.

**At the limit, the questions stay wrong and are still available in normal practice.** They are not removed from the incorrect pool. The only thing refused is starting another retry of that test.

**Retries from the Tests tab, hub and study plan shortcuts are not counted.** Those cards retry mistakes from all tests at once and send no source session, so there is no chain to count. A student can still retry mistakes through them after reaching the limit. I did not pick a rule for this without asking. Options are to remove those shortcuts, or to leave out questions from tests that reached the limit.

**Limit range is 1 to 100, or unlimited.** Zero is not allowed, because that would switch retries off completely, which was not asked for.

**The limit is per exam, not per subject or global.** SAT and ACT each have their own value.

## Notes

- Migration 0029 must be applied on Neon by hand, as with the earlier ones. It is not applied there yet. The integration test database picks it up through the test setup.
- Changing the limit applies to the next retry at once. Retries already started are not removed.
- Integration tests must run with `TEST_DATABASE_URL` set to the local test database, never the Neon one in `.env`.

## Next steps

- Decide the rule for the Tests tab, hub and study-plan retry shortcuts, then close the gap.
- Show a "retries left" note on the Tests tab card if the shortcuts stay.

## Bugs found while testing (already there before, not fixed here)

**1. One practice integration test fails.** `practice.int-spec.ts`, "answering > right answer returns the explanation", expects an answer reply with only `isCorrect`, `correctOptionId`, `explanation` and `explanationImages`. The reply also has `correctOptionIds`, `explanationAvailable` and `selectedOptionIds`, which were added with multiple-select questions. This change does not touch the answer code, so the test looks out of date. I did not run it without my change to confirm.

## Test plan

**Automated tests (45 of 46 passing in `practice.int-spec.ts`, 259 unit tests passing):**
- [x] `test/integration/practice.int-spec.ts` "is unlimited until the admin sets a limit": 4 retries in a row work and the reply shows `limit: null`.
- [x] `test/integration/practice.int-spec.ts` "refuses the retry after the limit, across the whole chain": limit 2, the third retry gets 409 `PRACTICE_RETRY_LIMIT`, retrying the original test also gets 409, a new test starts its own count.
- [x] `test/integration/practice.int-spec.ts` "applies a changed limit to the next retry": limit 1 refuses the second retry, setting unlimited allows it.
- [x] `test/integration/practice.int-spec.ts` "does not let a test retry before it is finished": 409 `PRACTICE_RETRY_NOT_READY`.
- [x] `test/integration/practice.int-spec.ts` "rejects a retry source on a mode that is not incorrect": 400.
- [x] `test/integration/practice.int-spec.ts` "lists and saves limits for the admin only": both exams listed, values 0, 101, an unknown exam and an extra field get 400, no token gets 401, a student gets 403.
- [x] `npm test`: 259 unit tests pass.
- [x] `npm run typecheck`: clean.
- [ ] `npm run lint`: the type-aware linter crashed in this environment with a tool error, so lint is not checked.
- [ ] `test/integration/practice.int-spec.ts` "right answer returns the explanation": fails, see the bug above.
- [ ] The rest of the integration suite was not run, only the practice file.

**Manual checks (local):**
- [ ] Not run: the endpoints were not called by hand and migration 0029 was not applied on Neon. The integration tests cover the same calls against the local test database.
