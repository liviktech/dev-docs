# 2026-12-02 - push-notifications (mobile)

**Companion PR**: `learning-app-backend` - `<backend PR link>` (device APIs and push sending). Merge and deploy the backend first. If the app goes out first, device registration fails quietly and no notifications arrive.

## Summary

The app could not receive push notifications from our server. This PR registers the phone with Firebase Cloud Messaging for signed-in users, removes that registration at logout, and handles incoming notifications: an in-app banner while the app is open, and opening the right screen when a notification is tapped. Everything is covered by mocked tests. Android device registration was checked on a real phone. Receiving and tapping notifications has not been checked on any device, and iOS is not checked at all.

**Reminders, a notification inbox and notification settings are not included on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/services/push-registration.ts` (new) | Asks for permission once, registers the token with the API, registers again on token change or app foreground, unregisters at logout |
| `src/services/push-registration.web.ts` (new) | Empty web version |
| `src/hooks/use-push-registration.ts` (new) | Keeps registration running while a signed-in area is on screen |
| `src/services/push-messages.ts` (new) | Listens for foreground messages and notification taps |
| `src/services/push-messages.web.ts` (new) | Empty web version |
| `src/services/notification-intent.ts` (new) | Validates the notification data and maps each type to a fixed screen |
| `src/components/notification-handler.tsx` (new) | Shows the banner, holds taps until it is safe to open them, checks the signed-in account |
| `src/app/_layout.tsx` | Mounts the notification handler |
| `src/app/(tabs)/_layout.tsx`, `src/app/parent/_layout.tsx` | Start push registration for students and parents |
| `src/services/auth-service.ts` | Releases the registration on logout and account deletion |
| `src/services/api-client.ts` | Adds a single-try DELETE with a given token, used during logout |
| `app.json` | Messaging plugin, Android notification permission, iOS push entitlement and background mode. Also adds a stray blank line at the top |
| `package.json`, `yarn.lock` | Adds `@react-native-firebase/messaging` |
| `__tests__/services/push-registration.test.ts` (new) | Registration and logout tests |
| `__tests__/components/notification-handler.test.tsx` (new) | Banner, tap and account safety tests |
| `__tests__/setup/jest.setup.ts` | Mocks Firebase Messaging |
| `google-services.json` | no real change |

## Why

Students need to hear about a mock exam that ran out of time and about a parent's link request, and parents need to hear when a request is approved. The server can only do that if the app registers the phone and knows what to do with the message.

## How

**Registration**: The phone registers while the student or parent area is open. A random install ID lets a new token replace the old one. Every failure is swallowed so push can never break the app.

**Logout**: The app unregisters on the server and deletes the FCM token before the session is cleared. It waits at most 4 seconds, so logout still works offline.

**Foreground**: An in-app banner shows for 8 seconds. It is held back during a mock exam or practice session.

**Taps**: A tap waits for the splash screen, sign-in and any running exam to finish. Signed-out users are asked to sign in first. The tap is kept in memory for 10 minutes.

**Account safety**: Before opening anything, the app asks the server who is signed in and compares both user ID and role. A mismatch is dropped.

**Routes**: Mock result opens `/mock-exams/result/[attemptId]`, link request opens `/parent-requests`, link approval opens `/parent/dashboard`. The notification never supplies a route.

## Decisions made

**Link request goes to the student.** The written spec had it the other way round, but in the app parents send requests and students approve them.

**Own banner for foreground messages.** No new library was added for it.

**No custom Android channel.** Notifications use Firebase's fallback channel. A named channel needs native setup.

## Notes

- This needs a new native build, because Firebase Messaging and the Android permission are native changes.
- `aps-environment` is set to `development`. Confirm the value in the signed build before any TestFlight or store release.
- No background message handler is registered, so the library may log a warning.

## Next steps

- Device test on Android, then iOS (needs a real iPhone and an APNs key in Firebase).
- Add a named Android channel.
- Remove the blank line at the top of `app.json`.
- Reminders, inbox and notification settings.

## Test plan

**Automated tests (161 passing, 23 suites):**
- [x] `__tests__/components/notification-handler.test.tsx`: 24 cases for banner, taps, signed-out and wrong account handling, passing
- [x] `__tests__/services/push-registration.test.ts`: registration and logout cases, passing
- [x] TypeScript check and Expo lint: clean
- [x] Android and iOS `expo export`: both JavaScript bundles build (these are not native builds)

**Manual checks (local):**
- [x] Android device registration passed on a real phone
- [ ] Foreground, background and closed-app notifications on Android - not run yet, covered only by mocked tests
- [ ] Wrong account and signed-out taps on a device - not run yet, covered only by mocked tests
- [ ] iOS - not run, no iOS native build was made
