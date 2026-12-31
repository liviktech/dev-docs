# 2026-12-28 - prepvyn-rename-dark-mode (mobile)

## Summary

This PR brings the app rename (Prepify to Prepvyn, from the `prepvyn` branch) into `feat/login-flow`, on top of the Horizon Rise redesign described in `../2026-12-23-horizon-rise-redesign-polish/PR-mobile.md`. The redesign commit is not merged yet, so it ships in this PR too. The rename and the redesign conflicted in six files, and the redesigned screens still said "Prepify" in a few places. The Android app ID was also still `com.liviktech.prepify`, and Firebase still pointed at the old Prepify project. Several screens were also unreadable in dark theme: light text on white cards in Edit profile, dark text on the dark login and sign up header, a white Google button with near-white text, dark onboarding field labels, and white date and country pickers. This PR resolves the conflicts, finishes the rename in the app and its config, moves the app to the new `prepvyn` Firebase project, and makes those screens follow the light and dark theme. Typecheck, lint and all 232 tests pass. The dark theme fixes were made from device screenshots but have not been looked at on a device since.

**Saved storage keys such as `prepify.accessToken` keep the old name on purpose** - see "Decisions made" below. This was a choice, not a miss.

**The backend email and notification text and the web app are not renamed in this PR on purpose** - see "Next steps" below. They live in other repos.

## What changed

| File | Change |
|---|---|
| `src/app/(tabs)/hub.tsx`, `src/components/hub/getting-started-hub.tsx` (deleted) | Merge conflict: the redesign deleted these and the rename edited them. Kept them deleted. Nothing imports them. |
| `src/app/(tabs)/profile.tsx`, `src/app/stats.tsx`, `src/components/app-tabs.tsx` | Merge conflict: kept the redesigned version. The rename had only changed a string or comment in these files, and the redesigned versions no longer contain that text. |
| `src/app/index.tsx` | Merge conflict: kept the redesigned splash screen and changed its wordmark and accessibility label from "Prepify" to "Prepvyn". |
| `src/app/settings.tsx` | "Choose how Prepify looks" is now "Choose how Prepvyn looks". |
| 20 other files from the `prepvyn` branch (`app.json`, `eas.json`, auth and onboarding screens, `add-child.tsx`, `exam-session-guard.tsx`, parent components, `api-client.ts`, `push-registration.ts`, `notification-intent.ts`, `use-logout.ts`, two tests) | Merged as is. User facing text says Prepvyn. `app.json` gets the new name, slug, iOS bundle ID and EAS project ID. `eas.json` gets build environments and App Store Connect IDs. |
| `app.json` | Android `package` is now `com.liviktech.prepvyn` (iOS was already renamed). The link `scheme` is now `prepvyn`. |
| `google-services.json`, `GoogleService-Info.plist` | Replaced with the files from the new Firebase project `prepvyn`. Both are for `com.liviktech.prepvyn` and include the web, iOS and Android Google client IDs. |
| `src/components/profile/onboarding-details.tsx` | Edit profile sections now use `GlassCard` and Horizon theme colours instead of a hard-coded white card. The "Edit" pill is now the round pencil `GlassIconButton` used on the Profile tab, with the same "Edit <section>" accessibility label. Tags use the soft violet chip style. |
| `src/components/profile/name-editor.tsx` | Same card and pencil button as the sections above. The name field uses `AuthField` with the new `themed` option. |
| `src/components/auth/auth-field.tsx` | New optional `themed` prop that makes the box, text, placeholder and focus colours follow the Horizon theme. The label above the box now follows the theme in dark mode on every screen, because it sits on the themed sheet. Without `themed`, the box itself looks the same as before. |
| `src/components/auth/auth-shell.tsx` | The "Prepvyn" wordmark, title and subtitle use theme colours. They were hard-coded dark navy, so they disappeared on the dark login and sign up screens. |
| `src/components/auth/social-login.tsx` | The Google button follows the theme. Colours come from Google's sign-in branding guidelines and live in one exported `GoogleButtonColors` object (light: white fill, dark text; dark: `#131314` fill, grey outline, light text). |
| `src/components/onboarding/picker-field.tsx` | New `PickerColors` and `usePickerColors()` hold the picker sheet colours for both themes. The sheet, handle, title, Cancel link and backdrop use them. The field label follows the theme in dark mode. |
| `src/components/onboarding/date-field.tsx`, `src/components/onboarding/select-field.tsx` | Date wheel cells, the country search box and list rows use `usePickerColors()`. In dark mode the selected row is a soft violet highlight instead of yellow. |
| `src/components/onboarding/option-group.tsx` | Group headings follow the theme in dark mode. |
| `src/components/onboarding/choice-card.tsx` | On a selected card the icon sits on a white tile, and in dark mode the icon was near-white too. It now uses the card's deep violet in dark mode. |
| `src/app/(onboarding)/welcome.tsx` | The status bar follows the theme. It was forced to dark icons, so the clock and battery were invisible in dark mode. |

## Why

The product was renamed to Prepvyn, and the rename landed on the `prepvyn` branch while the Horizon Rise redesign was still on `feat/login-flow`, so the two had to be merged before either can ship. A new bundle ID and package need their own Firebase apps, so Google sign-in and push notifications had to be set up again. Dark theme was added with the redesign, but the auth, onboarding and Edit profile screens still had colours written for light mode only. The merge itself was quick. Most of the work was the Firebase and EAS setup and finding every hard-coded colour that breaks in dark mode.

## How

**Conflict resolution**: The rename commit only changed text, so in every conflicted file the redesigned version was kept and "Prepify" was replaced in the new UI by hand. Files the redesign had deleted stayed deleted.

**Theme following components**: Shared components read `useHorizonTheme()` and pick colours from the Horizon palette, or from a small light and dark colour object where the light look had to stay exactly as it was (`GoogleButtonColors`, `PickerColors`). Each object sits at the top of its file, so either theme can be changed in one place.

**AuthField kept light by default**: `AuthField` is shared with the login and sign up screens, which keep a light input box. Only the label changes there in dark mode. Edit profile passes `themed` to get a fully themed field.

**Firebase**: The app now uses the new Firebase project `prepvyn`. The Google client IDs come from the new config files and reach the app through `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID` and `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID` (local `.env` and the EAS development and preview environments). `app.config.js` builds the iOS Google URL scheme from the iOS client ID, so it changed without any code change.

## Decisions made

**Kept the `prepify.*` storage keys.** Keys like `prepify.accessToken`, `prepify.theme_mode` and `prepify.pushDeviceId` are never shown to users. Renaming them would sign everyone out and reset their saved theme. The rename commit made the same choice, and so do the test fixture URLs (`api.prepify.test`).

**Renamed the link scheme to `prepvyn`.** Nothing in the app or backend builds `prepify://` links, so changing it breaks nothing.

**Moved to a new Firebase project instead of adding apps to the old one.** The Prepvyn apps were first added inside the old `prepify-app-4c6ed` project, then a separate `prepvyn` project was made so the new app has its own project. The old project stays for Prepify installs that are still around.

**Used Google's official button colours.** The Google button follows Google's light and dark branding colours instead of the app's violet surfaces, so it still looks like the standard Google button.

**Left light mode as it was.** Light mode keeps the existing look, including the yellow highlight in the date and country pickers. That yellow is left over from the old Prepify look and can be changed in `PickerColors`.

## Bugs found while testing (already there before, not fixed here)

**1. Parent screens force a dark status bar.** `src/app/parent/_layout.tsx` and `src/components/parent/parent-screen.tsx` always use `StatusBar style="dark"`, so the clock and battery are hard to see in dark theme. This came before this change and affects parents using dark theme.

**2. The secondary `PrimaryButton` is light-only.** `variant="secondary"` uses fixed light colours (`AuthColors`), so buttons like "Cancel" on Edit profile and "Back" on several screens stay white in dark theme. They are readable but look out of place. Not changed here because the button is shared by many screens.

## Notes

- Before building Android locally, run `npx expo prebuild --clean --platform android`. The generated `android/` folder still has the old package and name, and it is gitignored, so it is not in this diff. Uninstall the old app first.
- The EAS development and preview environments have the new client IDs (checked against the config files). The production environment has no variables yet, so a `production` build would have no API URL or Google client IDs.
- `ascAppId` for preview was changed to `6852842791` in the rename commit. Production still has the placeholder `1234567890`.
- The new Firebase Android app only has the debug key SHA-1 so far. Google sign-in works in local debug builds but not in EAS Android builds until the EAS key's SHA-1 and SHA-256 are added and `google-services.json` is downloaded again.
- `npx expo-doctor` passes 19 of 20 checks. The one failure is 12 Expo packages a patch or minor version behind (for example `expo` 58.1.1 instead of 58.1.5).
- The grey gear button in Android screenshots is the Expo dev client tools button, not app UI.

## Next steps

- Backend (`learning-app-backend`), environment only, no code: set `GOOGLE_WEB_CLIENT_ID` to the new web client (already done in the local `.env`), and set `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL` and `FIREBASE_PRIVATE_KEY` from a new `prepvyn` service account key, locally and on the server. Until then push notifications to the new app fail.
- Upload the APNs key to the new Firebase iOS app, then test push notifications on iOS and Android.
- Add the EAS Android key fingerprints to the new Firebase project and download `google-services.json` again.
- Add the production EAS variables and the real production `ascAppId` before the first production build.
- Rename "Prepify" in the backend email templates (`email-templates.ts`), the push notification text (`notification-catalog.ts`) and the web app (`learning-web-app`).
- Fix the parent screen status bar and make the secondary `PrimaryButton` follow the theme (bugs above).
- Run `npx expo install --fix` to bring the Expo packages up to date.

## Test plan

**Automated tests (37 suites, 232 tests, all passing):**
- [x] `__tests__/screens/auth/auth-screens.test.tsx`: login, sign up and verify email flows still pass with the themed header, field label and Google button, including the "Welcome to Prepvyn!" message.
- [x] `__tests__/screens/onboarding/onboarding-screens.test.tsx`: onboarding steps, including the date and country pickers, still pass with the themed sheet.
- [x] `__tests__/components/auth-and-onboarding-components.test.tsx`: auth and onboarding components still render and respond to taps.
- [x] `__tests__/components/exam-session-ui.test.tsx`: the exit dialog asks "Exit Prepvyn?".
- [x] `npx tsc --noEmit`: 0 errors.
- [x] `npx expo lint`: 0 errors, 0 warnings.
- [ ] No new tests for the dark theme colours. The tests do not render both themes or check colours.

**Manual checks (local):**
- [x] Resolved conflicts: no conflict markers left, and nothing imports the deleted hub files.
- [x] `npx expo config` gives name `Prepvyn`, slug `prepvyn-app`, scheme `prepvyn`, iOS bundle ID and Android package `com.liviktech.prepvyn`, and the new iOS Google URL scheme.
- [x] Both Firebase files are for project `prepvyn` and `com.liviktech.prepvyn` and contain the web, iOS and Android client IDs. The EAS development and preview variables match them.
- [ ] Dark theme fixes on a device - the problems were found from Android screenshots, but the fixed screens have not been screenshotted since.
- [ ] Google sign-in against the new Firebase project - needs a fresh build, not run yet.
- [ ] Push notifications - not tested. They need the backend service account and the APNs key from "Next steps".
- [ ] iOS build - not run yet, it is the next step after this PR.
