# 2026-12-08 - profile-name-update (backend)

**Companion PR**: `learning-app` (mobile) - `<mobile PR link>` (adds the name editor that calls the new endpoint). Merge and deploy this backend PR first, otherwise saving a name in the app fails.

## Summary

A signed-in user had no way to change their name. This PR adds `PATCH /api/v1/auth/me`, makes the current user lookup read profile fields from `user_profiles`, and gives a clearer message when an exam date is in the past. Unit tests and the type check pass. The new endpoint was not called against a running server.

## What changed

| File | Change |
|---|---|
| `src/modules/auth/auth.controller.ts` | New `PATCH /auth/me` route, behind the access token guard. Returns the updated user, or 401 if the session is gone |
| `src/modules/auth/auth.service.ts` | New `updateName`, which saves the name and returns the active session user |
| `src/modules/auth/repositories/users.repository.ts` | New `updateDisplayName`, which inserts or updates the `user_profiles` row |
| `src/modules/auth/repositories/sessions.repository.ts` | Name, phone, target test and test experience now come from `user_profiles` instead of the old `users` columns |
| `src/modules/auth/schemas/auth-request.schemas.ts` | New request schema, only `fullName` is allowed |
| `src/modules/auth/dto/auth.dto.ts` | New request type taken from the schema |
| `src/modules/student/student-onboarding.service.ts` | A past exam date now says "Exam date cannot be in the past". A date too far ahead keeps the old message |
| `test/unit/auth-request.schemas.spec.ts` | Tests for the new schema |
| `architecture.md` | Adds the new route to the endpoint table |

## Why

The mobile app now lets students edit their name. Migration `0018` moved profile fields to `user_profiles` and marked the `users` columns as deprecated, but the session user query still read the old columns, so a new name would not have shown up.

## How

**Same name rules as signup**: the request reuses `fullNameSchema`, so the name is trimmed, cannot be empty and is at most 100 characters. Any other field (for example `role`) is rejected.

**Only your own name**: the user id comes from the access token, never from the request body.

**Missing profile row**: the save is an upsert, so a user without a `user_profiles` row gets one.

## Next steps

- Add an integration test for `PATCH /auth/me` followed by `GET /auth/me`.
- `GET /auth/account/export` is no longer used by the mobile app. Check the other clients before deciding whether to keep it.

## Test plan

**Automated tests (259 passing in 27 files):**
- [x] `test/unit/auth-request.schemas.spec.ts`: the name is trimmed, blank names and unknown fields are rejected
- [x] Type check (`tsc --noEmit`): no errors
- [ ] `npm run lint`: could not run, the type aware lint program (`tsgolint.exe`) fails to start on this machine. Plain `oxlint` reports one warning in `test/integration/analytics.int-spec.ts`, which this PR does not touch
- [ ] Integration tests: not run

**Manual checks (local):**
- [ ] Call `PATCH /api/v1/auth/me` against a running server - not done
- [ ] Save a past exam date during onboarding and read the message - not done
