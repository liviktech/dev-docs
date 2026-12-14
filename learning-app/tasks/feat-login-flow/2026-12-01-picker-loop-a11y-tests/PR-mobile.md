# 2026-12-01 - picker-loop-a11y-tests (mobile)

## Summary

After the onboarding date picker got looping Month and Day columns and the country sheet got a Done button (previous commit `8c29546`), two Jest tests broke. The looping columns render each month and day 7 times, so screen readers and tests found 7 "May" buttons. The tests also still expected a country to be saved on tap. This PR (commit `208dcca`) hides the repeated copies from accessibility and updates the two tests to tap Done. All 21 Jest suites (114 tests) pass and typecheck is clean.

**The looping wheel, the sheet layout fixes and the country Done button themselves are not included on purpose.** They are in the previous commit `8c29546` and belong to its PR doc. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/components/onboarding/date-field.tsx` | Added `aria-hidden` on every row outside the middle copy of a looping column, so each month and day is announced (and found by tests) only once. No visual or scroll change. |
| `__tests__/components/auth-and-onboarding-components.test.tsx` | Country test now checks nothing is saved when a row is tapped, then taps Done and checks `Canada` is saved. |
| `__tests__/screens/onboarding/onboarding-screens.test.tsx` | Academic screen test taps Done after picking United States. |

## Why

Both tests failed with "Found multiple elements with role: button, name: May". Once that was fixed they failed again because tapping a country no longer saves it. Screen reader users would also have heard every month repeated, so the fix belongs in the component, not only in the tests.

## How

**Hiding loop copies**: a looping column renders its list 7 times and keeps the user in the middle copy. Rows outside the middle copy (`Math.floor(row / n) !== mid`) get `aria-hidden`. React Native Testing Library skips hidden elements by default, so `getByRole('button', { name: 'May' })` finds one match. Non-looping columns (Year) have only one copy, so nothing is hidden there.

**Tests follow the new flow**: tap a country to highlight it, then tap Done to save.

## Bugs found while testing (already there before, not fixed here)

**1. Jest worker does not exit cleanly.** The full run prints "A worker process has failed to exit gracefully". The output shows a TanStack Query timer firing after a test has finished, so some test is not cleaning up. It was there before this commit and all tests still pass.

## Next steps

- Track down the Jest open handle with `--detectOpenHandles`.

## Test plan

**Automated tests (114 passing, 21 suites):**
- [x] `__tests__/components/auth-and-onboarding-components.test.tsx`: opens DateField and picks May 14 2009, then filters countries, checks the country is not saved on tap and is saved on Done.
- [x] `__tests__/screens/onboarding/onboarding-screens.test.tsx`: Academic screen picks date of birth and country (with Done), grade and year, and saves.
- [x] `npx tsc --noEmit`: no errors.

**Manual checks (local):**
- [ ] VoiceOver and TalkBack reading each month once - not checked on a device. Covered by the tests, which use the same accessibility tree.
