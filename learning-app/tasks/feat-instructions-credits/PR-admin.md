# 2026-12-08 - instructions-and-credits (admin)

## Summary

The admin panel had no place to manage student instructions or credits. This PR splits the Exams screen into two tabs (Exams and Instructions) and adds a new Credits item in the side menu with Rules and Students. The existing exams list works as before apart from the new tabs. This is covered by tests and the build, the screens were not tried in a browser.

**Manual credit adjustments and spending are not included on purpose** - the backend does not support them yet.

## What changed

| File | Change |
|---|---|
| `src/features/instructions/` (new) | Instructions list, the create and edit dialog with rows for where each one is shown, API calls, types and a test. |
| `src/features/exams/components/exams-section-tabs.tsx` (new) | The Exams and Instructions tabs. |
| `src/features/exams/pages/exams-page.tsx` | Shows the tabs. |
| `src/features/credits/` (new) | Rules page and rule dialog, students list, one student's page, API calls, types and a test. |
| `src/layouts/dashboard-layout.tsx` | Adds "Credits" to the side menu. |
| `src/routes/routes.tsx` | Adds `/exams/instructions`, `/credits`, `/credits/students` and `/credits/students/:userId`. |

## Why

Admins need to write instructions and choose where students see them, set up what earns credits, and see each student's credits with the rule that gave them.

## How

**Instructions**: one instruction can be shown in several places. Each place is a test, and optionally one mock exam, a subject or a topic.

**Credit rules**: the dialog shows only the fields that fit the chosen rule type. Rules can be switched off but not deleted.

**Students**: the list shows each student's balance. Opening a student shows the total per rule and the full history.

## Decisions made

**Instructions sit under Exams as a tab, not as a new menu item.** This is how it was asked for.

**Tabs are separate pages with their own address.** Refresh and the back button keep you on the same tab.

## Notes

- Needs the backend PR to be deployed first.

## Test plan

**Automated tests (149 passing):**
- [x] `src/features/instructions/pages/instructions-page.test.tsx`: lists where each instruction is shown, creates an instruction
- [x] `src/features/credits/pages/credits-pages.test.tsx`: shows each rule with its condition, creates a rule with the fields of its type, lists students with their balance
- [x] `npm test`: 149 tests pass
- [x] `tsc -b`: passes
- [x] Build: succeeds
- [x] Lint: no warnings in the new files

**Manual checks (local):**
- [ ] Opening the new screens in a browser - not done, the page tests cover the main actions
