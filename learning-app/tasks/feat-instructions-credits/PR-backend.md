# 2026-12-08 - instructions-and-credits (backend)

## Summary

There was no way to write instructions once and show them on chosen exams, subjects or topics, and students earned nothing for studying. This PR adds both: an instructions library with assignments, and credit rules that give students points for their activity, with APIs for the admin panel, mobile and web. Existing exam and practice flows were not changed. This is covered by tests, not by a manual try.

**Using the new APIs in the mobile and web apps is not included on purpose** - this task only covers the admin panel and the APIs.

**Spending credits (plan discounts) and manual adjustments are not included on purpose** - plan discounts were asked for as a later step. The credit history table can hold negative entries when this is built.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/0027_instructions.sql` (new) | Adds `instructions` and `instruction_assignments`. |
| `src/database/migrations/0028_credits.sql` (new) | Adds `credit_rules` and `credit_ledger`. |
| `src/modules/instructions/` (new) | Admin create, list, read, edit and archive, plus the two student read endpoints. |
| `src/modules/credits/` (new) | Admin rules and student balances, the student credits endpoint, the award queries and the timer that runs them. |
| `src/app.module.ts` | Registers the two new modules. |
| `src/shared/constants/http.constants.ts` | Adds the error codes `INSTRUCTION_ASSIGNMENT_INVALID` and `CREDIT_RULE_TYPE_FIXED`. |
| `architecture.md` | New section 10n that describes both features and their endpoints. |
| `test/integration/instructions.int-spec.ts` (new), `test/integration/credits.int-spec.ts` (new) | Integration tests for the two modules. |

## Why

Admins need to control what students read before an exam or a practice set. They also need to set up what earns credits and see which student got how many, and from which rule.

## How

**Instructions**: each instruction is assigned to one or more places. A place is a test (SAT or ACT), optionally one mock exam, and optionally one subject or topic. The link is to the exam and not to a version, so publishing the exam again keeps it.

**Instruction endpoints**: `GET/POST /admin/instructions`, `GET/PATCH/DELETE /admin/instructions/:instructionId` (delete archives), `GET /student/mock-exams/:examId/instructions` and `GET /student/practice/instructions?subjectId=&topicId=`.

**Credit rules**: there are five types (practice completed, mock exam completed, score reached, time spent, daily streak). Each has points, its own settings and an optional daily limit.

**How credits are given**: they are worked out from finished attempts and sessions that are already saved. This runs on a timer and again whenever credits are read, so it also works on serverless hosting. A unique key per award and a database lock stop the same activity being paid twice.

**Credit endpoints**: `GET/POST /admin/credits/rules`, `PATCH /admin/credits/rules/:ruleId`, `GET /admin/credits/students`, `GET /admin/credits/students/:userId` and `GET /student/credits`.

## Decisions made

**The old instructions text on each exam stays where it is.** The student exam endpoint adds it at the end of the general instructions, so nothing had to be copied or entered again.

**Students read exam instructions before they start the exam.** Starting an exam starts the clock.

**Credits only count from when a rule starts.** Old activity is not paid. Changing a rule first pays what is owed under the old settings, then the new settings apply from that moment.

**Rules are switched off, never deleted, and the type cannot change.** This keeps the history readable. Each history entry also keeps a copy of the rule as it was.

**Credits are not added inside the submit calls.** Keeping them separate means a problem in credits cannot break submitting an exam or a practice set.

## Bugs found while testing (already there before, not fixed here)

**1. Some integration tests fail without these changes.** A full run before this work had 12 failures out of 369, in analytics, email OTP, feature sheet, parent, practice and student onboarding tests.

## Notes

- The admin students list works out credits for everyone each time it loads, so it will get slower as data grows.
- Days (for daily limits and streaks) use `ANALYTICS_TIMEZONE`, which defaults to `Asia/Kolkata`.
- Changes to credit rules are recorded in the audit log. Changes to instructions are not.
- Integration tests read the rate limits from `.env`. Raise the `THROTTLE_*_LIMIT` values for a test run, or many tests fail with rate limit errors.
- Deploy this before the admin PR, which needs the new endpoints.

## Next steps

- Show instructions and credits in the mobile and web apps.
- Add credit spending (plan discounts) when plans are ready.

## Test plan

**Automated tests (259 unit tests and the 8 new integration tests passing):**
- [x] `test/integration/instructions.int-spec.ts`: a student sees the exam and subject instructions, edit and archive work, and a node of the other test, bad input and student access are refused (3 of 3)
- [x] `test/integration/credits.int-spec.ts`: awards once with minimums and daily limit, ignores activity from before the rule, pays streak and time spent, keeps earned credits when a rule changes, refuses bad rules and non admins (5 of 5)
- [x] `npm test`: 259 unit tests pass
- [ ] Full integration run: 364 passed, 13 failed of 377. The failures include the old ones listed above, plus mock exam tests that then passed in three runs on their own (27 of 27), so they look intermittent
- [x] `npx tsc --noEmit`: passes
- [x] `npx oxlint src test`: one warning, in `analytics.int-spec.ts`, which this PR does not touch
- [ ] `npm run lint` (type aware): the `tsgolint` program does not start on this machine
- [x] `prettier --check` on the new files: passes

**Manual checks (local):**
- [x] Ran migrations 0027 and 0028 down and up again on the test database without errors
- [ ] Calling the new endpoints by hand - not done, the integration tests call them instead
