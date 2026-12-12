# 2026-11-27 - profile-picture-analytics (backend)

## Summary

Two things in commit `bd533e3`. Users can now upload, view, replace and remove a profile picture, stored privately in S3. User Analytics now has one report, parent and child registrations per month, and the six older section reports are removed. This also fixes account deletion, which failed every time because of a wrong column name.

**9 analytics integration tests fail because of this PR.** They still call the removed endpoints. `test/integration/analytics.int-spec.ts` needs updating before merge.

Nothing was checked against real AWS. The picture tests fake the S3 calls.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/0020_profile-avatar-key.sql` (new) | Adds `user_profiles.avatar_key`, which must start with `profile-images/<that user's id>/`. |
| `src/modules/auth/avatar.controller.ts` (new) | `POST /auth/me/avatar/presign`, `PUT /auth/me/avatar`, `DELETE /auth/me/avatar`. Signed in users only, rate limited. |
| `src/modules/auth/services/avatar.service.ts` (new) | Presigned upload, checks on confirm, signed view links, replace, remove. |
| `src/modules/auth/auth.service.ts`, `auth.controller.ts`, `auth.module.ts` | `GET /auth/me` returns `avatar: { url, key }` or `null`. Account deletion removes the picture. Data export includes a signed `avatarUrl`. |
| `src/modules/auth/repositories/users.repository.ts` | Reads and saves the picture key. Fixes the account deletion query. |
| `src/modules/auth/dto/auth.dto.ts`, `schemas/auth-request.schemas.ts`, `schemas/auth-response.schemas.ts` | Request and response shapes for the picture. |
| `src/common/decorators/auth-throttle.decorator.ts`, `common/guards/throttler.options.ts`, `config/env.schema.ts`, `config/security.config.ts` | New `upload` rate limit, set by `THROTTLE_UPLOAD_LIMIT` (default 20). |
| `src/modules/analytics/analytics-admin.controller.ts` | Adds `GET /admin/analytics/registrations`. Removes `growth`, `engagement`, `usage`, `features`, `academic` and `parents`. |
| `src/modules/analytics/lib/registration-growth.ts` (new) | Fills the twelve months and works out the change from the month before. |
| `src/modules/analytics/repositories/analytics-events.repository.ts` | Two grouped queries: sign ups per month and role, and the first sign up year. |
| `src/modules/analytics/repositories/analytics-academic.repository.ts` (deleted) | Only used by the removed academic report. |
| `src/modules/analytics/services/analytics-reports.service.ts`, `repositories/analytics-reports.repository.ts`, `schemas/`, `dto/`, `analytics.constants.ts`, `analytics.module.ts` | Registration report added, code for the removed reports deleted. |
| `.env.example`, `architecture.md` | New setting, S3 notes for profile pictures, both features described. |
| `test/integration/avatar.int-spec.ts` (new), `test/unit/registration-growth.spec.ts` (new) | Tests for the new features. |
| `test/unit/analytics-lib.spec.ts`, `test/unit/throttler.spec.ts`, `test/integration/setup-env.ts` | Small updates for the removed code and the new rate limit. |

## Why

Students and parents needed their own profile picture in the app. The admin User Analytics module was cut down to the one question it has to answer: how many parents and children signed up each month, and how that compares with the month before.

## How

**Direct upload**: the API gives a short lived presigned POST with a size limit and a fixed content type. The app uploads straight to S3, then confirms the key.

**Ownership**: the API builds the key as `profile-images/<userId>/<random id>`. Confirm only accepts a key under the caller's own folder, and the database has the same rule.

**Checks on confirm**: the API reads the start of the stored file to check it really is a JPEG, PNG or WebP that matches its extension, and checks the size. A bad file is rejected and the current picture stays.

**Replace and remove**: the database is updated first, then the old S3 object is deleted.

**Viewing**: only the key is stored. Links are presigned, last 1 hour, and stay the same within each half hour window so they can be cached.

**Registrations report**: takes `year` and an optional `month`. Months follow the reporting timezone. Growth is `null` when the previous month had no sign ups.

## Decisions made

**Existing S3 setup reused.** Pictures use the same bucket, region, credentials and upload limits as question images, under a separate `profile-images/` prefix. No second S3 integration.

**Presigned view links, not CloudFront.** The pictures must stay private, so they are not served through `CDN_BASE_URL`.

**Old reports deleted, not hidden.** The admin panel no longer uses them. Any other caller of those six endpoints will now get 404.

## Bugs found while testing (already there before)

**1. Account deletion returned 500 (fixed here).** The query used a column `student_id` on `parent_child_links` that does not exist. It now uses `child_id` and also sets the revoke fields the table requires. The unit test did not catch it because it fakes the database.

**2. 15 integration tests already fail (not fixed here).** The same 15 fail on the commit before this one (`91ab9d2`), across analytics, auth, email OTP, feature sheet, parent, practice, question upload and student onboarding.

## Notes

- Before deploying: run `npm run migrate:up`.
- The S3 credentials need `s3:PutObject`, `s3:GetObject` and `s3:DeleteObject` on `profile-images/*`.
- Check that the bucket policy and CloudFront do not serve `profile-images/*` publicly.
- A CORS rule on the bucket is only needed for uploads from a web browser.
- An upload that is never confirmed leaves an unused file in S3.
- Release together with the admin panel change (`feat/ui-changes`), and before the mobile change.
- `architecture.md` now has two sections numbered `10l`. One should be renumbered.
- The branch also holds commit `91ab9d2` (mock exam time taken), which is not covered by this document.

## Next steps

- Update the 9 analytics integration tests for the new report.
- Remove the two unused names that lint reports: `Bucket` in `analytics-reports.repository.ts` and `roleSplit` in `analytics-response.schemas.ts`.
- Add an S3 rule or job that clears unconfirmed uploads.

## Test plan

**Automated tests (unit all passing, integration 278 passing and 24 failing):**
- [x] `npm run typecheck`: passes
- [x] `npm run build`: passes
- [x] `npm test`: 214 passed in 22 files
- [x] `test/integration/avatar.int-spec.ts`: all 8 pass (S3 faked)
- [x] `test/unit/registration-growth.spec.ts`: passes as part of `npm test`
- [ ] `npm run test:integration`: 24 failed, 278 passed. 15 were already failing, 9 are new and all in `analytics.int-spec.ts`
- [ ] `npm run lint`: fails on 5 warnings, 2 of them new in this PR
- [ ] `npm run format:check`: reports 8 files, the same count as before this PR

**Manual checks (local):**
- [x] Migration `0020` up, down and up on the local test database
- [ ] Real upload, view, replace and remove against S3 - not run
- [ ] Registrations report from the admin panel - not run
