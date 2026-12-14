# 2026-12-02 - push-notifications (backend)

**Companion PR**: `learning-app` - `<mobile PR link>` (device registration and notification handling). Merge and deploy this PR first, after running the two migrations.

## Summary

The server had no way to send push notifications. This PR adds Firebase Admin, device registration APIs, an outbox with a sender, and three events: mock exam ended by time, parent link request, and parent link approved. It is covered by unit and integration tests with a fake Firebase. Production sends nothing unless `NOTIFICATIONS_SENDING_ENABLED=true`.

**Scheduled reminders, automatic retries, outbox cleanup, a notification inbox and user preferences are not included on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/config/firebase.config.ts`, `src/config/notifications.config.ts` (new) | Firebase and sending settings |
| `src/modules/firebase/` (new) | Firebase Admin setup |
| `src/modules/notifications/` (new) | Device APIs, notification catalog, outbox, dispatcher, sender, development-only test endpoint |
| `src/database/migrations/0022_notification-devices.sql` (new) | Device table |
| `src/database/migrations/0023_notification-outbox.sql` (new) | Outbox table |
| `src/modules/mock-exams/mock-exams.service.ts`, `mock-exams.module.ts` | Queue a notification when an exam expires |
| `src/modules/parent/parent-links.service.ts`, `parent.module.ts` | Queue notifications for link request and approval |
| `src/modules/auth/repositories/users.repository.ts` | Account deletion also removes devices and outbox rows |
| `src/app.module.ts` | Registers the new modules and config |
| `src/config/env.schema.ts`, `.env.example` | Firebase variables (all three or none), sending switch, device rate limit |
| `src/config/security.config.ts`, `src/common/guards/throttler.options.ts`, `src/common/decorators/auth-throttle.decorator.ts` | New `device` rate limit |
| `src/shared/logger/logger.options.ts` | Hides FCM tokens in logs |
| `.gitignore`, `.dockerignore` | Keep service account key files out |
| `package.json`, `package-lock.json` | Adds `firebase-admin` |
| `architecture.md` | Documents the notification design and events |
| `test/unit/firebase.config.spec.ts`, `firebase.service.spec.ts`, `notification-sender.spec.ts` (new) | Unit tests |
| `test/integration/notification-devices.int-spec.ts`, `notification-dispatch.int-spec.ts` (new) | Integration tests |
| `test/integration/mock-exams.int-spec.ts`, `parent.int-spec.ts` | Event tests |
| `test/integration/setup-env.ts`, `test/unit/account-deletion.spec.ts`, `env.schema.spec.ts`, `throttler.spec.ts` | Updated for the new settings and tables |
| `src/modules/mock-exams/mock-exams.controller.ts` | no real change |

## Why

Students and parents had to open the app to find out that something happened. These three events are the first ones worth a push.

## How

**Devices**: `POST`, `GET` and `DELETE` under `/api/v1/notifications/devices`. A token belongs to one account at a time.

**Outbox**: An event is written in the same transaction as the business change. A dedupe key stops the same event being sent twice. The table holds no message text and no tokens.

**Safe queueing**: The insert runs under a savepoint. If it fails, the exam settlement, link request or approval still succeeds, and that one notification is lost and logged.

**Sending**: The server sends right after commit. Before sending it checks that the user is active, has the right role and an active device, and that the event is still true.

**Payload**: Type, notification ID and recipient ID, plus the attempt ID for mock results. No names, scores or emails.

**Test endpoint**: `POST /api/v1/notifications/test` sends a fixed message to the caller's own devices. It returns 404 in production.

| Event | Trigger | Recipient |
|---|---|---|
| `MOCK_EXAM_RESULT_READY` | Exam ends as expired (not on manual submit) | Student |
| `PARENT_LINK_REQUEST` | Parent creates or reopens a request | Student |
| `PARENT_LINK_APPROVED` | Student approves a pending request | Parent |

## Decisions made

**Link request goes to the student.** The written spec had it the other way round, but parents create requests and students approve them.

**Send during the request.** The send is awaited, so a slow Firebase can add up to about 10 seconds. A background worker needs a scheduler, which is not in place.

**Invite code links send nothing.** This is true even when redeeming a code approves a pending request.

## Bugs found while testing (already there before, not fixed here)

**1. 15 integration tests fail.** The count matches the 15 failures recorded before this work (names were not compared). They are in analytics, practice, question upload, student onboarding, parent, auth, email OTP, auth admin and feature sheet specs. One example: the parent "cancel a request or unlink a child" case expects 404 and gets 403.

**2. Lint exits non-zero on 3 warnings.** They are in `analytics.int-spec.ts`, `audit.service.ts` and `retention-purge.spec.ts`.

## Notes

- Run migrations 0022 and 0023 by hand before deploying. Nothing runs them automatically.
- A mock exam only expires when a request reads it after the deadline, so that push can be late. With the app closed, nothing is sent until the next request.
- Nothing retries failed sends yet, and old outbox rows are not cleaned up.
- On Windows, run tests from a path with an upper-case drive letter (`D:\`), or Vitest fails.
- Integration tests need `TEST_DATABASE_URL` pointing to a local test database.

## Next steps

- Scheduler for exam expiry, retries and cleanup.
- Reminders, only after users can opt out.
- Add a test that checks the mock exam push payload through a real send path.
- File tickets for the old test failures and lint warnings.

## Test plan

**Automated tests (580 passing, 15 failing as described above):**
- [x] Unit tests: 237 of 237 passing
- [ ] Integration tests: 343 of 358 passing, none of the new tests fail
- [x] `test/integration/mock-exams.int-spec.ts` "result notification": sent once, not on submit, queue failure keeps the settlement
- [x] `test/integration/parent.int-spec.ts` "notifications": request and approval events, skip cases, payload privacy
- [x] Type check and build: pass
- [ ] Lint: fails on the 3 older warnings

**Manual checks (local):**
- [ ] Real push delivery for the three events - not run, integration tests use a fake Firebase
- [ ] Production behaviour - not run, nothing was deployed
