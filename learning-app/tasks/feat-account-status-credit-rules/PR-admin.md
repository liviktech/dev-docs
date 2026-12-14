# 2026-12-12 - account-status-credit-rules (admin)

## Summary

Admins could previously edit active credit rules in place and had no way to view parents or suspend/block student and parent accounts. This PR adds the credit rule lifecycle UI (draft, active, inactive, clone to edit), adds the new Users section with Students and Parents pages plus suspend/block/activate and status history dialogs, and moves Credit Rules and Cooldown under a new Settings section while keeping redirects for old URLs.

**Web app and mobile app changes are not included on purpose** - this task only covers the admin panel and backend repositories.

## What changed

| File | Change |
|---|---|
| `src/layouts/dashboard-layout.tsx` | Replaced the Cooldown and Credits sidebar links with Users (`/users`) and Settings (`/settings`). |
| `src/routes/routes.tsx` | Added `/users/students`, `/users/students/:userId`, `/users/parents`, `/settings/credit-rules`, and `/settings/cooldown`, with redirects from `/cooldown`, `/credits`, and `/credits/students/*`. |
| `src/features/settings/components/settings-section-tabs.tsx` (new) | Shared section tabs switching between Credit rules and Cooldown under Settings. |
| `src/features/users/components/users-section-tabs.tsx` (new) | Shared section tabs switching between Students and Parents under Users. |
| `src/features/users/schemas/users.schemas.ts` (new) | Zod schemas and types for account status, reasons, parent list rows, and status history events. |
| `src/features/users/api/users.queries.ts` (new) | React Query hooks to list parents, update account status, and fetch status history. |
| `src/features/users/components/account-status-badge.tsx` (new) | Badge showing Active, Suspended, Blocked, Disabled, or Pending account status. |
| `src/features/users/components/account-status-dialog.tsx` (new) | Dialog for activating, suspending (with end date and reason), or blocking (with reason) an account, plus an admin-only note. |
| `src/features/users/components/status-history-dialog.tsx` (new) | Dialog showing an account's status change history with actor, timestamps, reason, and notes. |
| `src/features/users/components/account-actions.tsx` (new) | Row action menu bundling Activate, Suspend, Block, and History actions with their dialogs. |
| `src/features/users/pages/students-page.tsx` (new) | Students list page moved under Users, showing account status and row actions alongside credit balances. |
| `src/features/users/pages/student-page.tsx` (new) | Student detail page moved under Users, showing account status and status actions alongside credits and history. |
| `src/features/users/pages/parents-page.tsx` (new) | New Parents page under Users listing parents, approved linked children, account status, search, pagination, and actions. |
| `src/features/credits/schemas/credits.schemas.ts` | Replaced `isActive` with `status` (`draft`, `active`, `inactive`), added `createdAt` and `clonedFromId`, and added shared `accountFields` to student schemas. |
| `src/features/credits/api/credits.queries.ts` | Added `useSetCreditRuleActive` mutation for activate and deactivate endpoints. |
| `src/features/credits/components/credit-rule-dialog.tsx` | Updated rule dialog to support creating drafts, editing drafts, and cloning existing rules into new drafts. |
| `src/features/credits/pages/credit-rules-page.tsx` | Moved under Settings tabs; shows Draft/Active/Inactive badges, Created date, Edit only for drafts, Clone for any rule, and confirm dialogs for Activate and Switch off. |
| `src/features/credits/pages/credits-pages.test.tsx` | Updated tests for the new rule lifecycle actions, status badges, and Users/Settings navigation. |
| `src/features/credits/components/credits-section-tabs.tsx` (deleted) | Removed old Credits tabs after moving Students to Users and Credit rules to Settings. |
| `src/features/credits/pages/credit-students-page.tsx` (deleted) | Replaced by `src/features/users/pages/students-page.tsx`. |
| `src/features/credits/pages/credit-student-page.tsx` (deleted) | Replaced by `src/features/users/pages/student-page.tsx`. |
| `src/features/cooldown/pages/cooldown-page.tsx` | Moved page header to Settings and added `SettingsSectionTabs`. |
| `src/features/audit/lib/audit-formatters.ts` | Added human-readable labels for `credit.rule.activate`, `credit.rule.deactivate`, and `user.status.update`. |
| `src/features/audit/pages/audit-page.tsx` | Added `User accounts (user.*)` filter option to the audit domain selector. |
| `src/components/common/filter-bar.tsx` | Widened the search input on small-and-up screens from `sm:w-56` to `sm:w-64`. |

## Why

Editing active credit rules directly made it hard to track what changed and risked changing how credits are awarded without a clear transition. At the same time, admins needed a dedicated place to manage both student and parent accounts, including suspending or blocking accounts with a recorded reason and history. Grouping Students and Parents under Users and Credit Rules and Cooldown under Settings keeps navigation cleaner.

## How

**Credit rule lifecycle**: Only draft rules show the Edit action. To change an active or inactive rule, admins click Clone to create a new draft prefilled from the original rule. Activating a clone shows a confirmation message noting that the active rule it was copied from will be switched off.

**Account status management**: Both `StudentsPage` and `ParentsPage` reuse `AccountActions`, which opens `AccountStatusDialog` (activate, suspend with future end date and reason, or block with reason, plus an internal note) and `StatusHistoryDialog`.

**Backwards-compatible routes**: Old paths (`/cooldown`, `/credits`, and `/credits/students/*`) redirect to their new locations under `/settings` and `/users` so saved bookmarks keep working.

## Decisions made

**Move Students out of Credits into Users.** Because admins now manage account status (not just credits) for students and parents, grouping both under `/users` fits better than leaving students under `/credits`.

**Redirect old routes instead of removing them.** Redirecting `/cooldown`, `/credits`, and `/credits/students/*` avoids broken links for existing admin bookmarks.

## Test plan

**Automated tests (typecheck passing, lint 0 errors / 12 warnings, unit tests blocked by sandbox):**
- [x] `npm run typecheck` (`tsc -b`): passed with no errors.
- [x] `npm run lint` (`oxlint`): passed with 0 errors and 12 pre-existing warnings across 229 files.
- [ ] `npm run test` (`vitest run`): all 26 suites failed to initialize inside the sandbox (`Error: Vitest failed to find the current suite` at `src/test/setup.ts:32`). Re-run outside the sandbox to verify `src/features/credits/pages/credits-pages.test.tsx` and the rest of the suite.

**Manual checks (local):**
- [ ] Open `/settings/credit-rules` and verify creating a draft, editing a draft, cloning an active rule, activating (with replacement confirmation), and switching off.
- [ ] Open `/users/students` and `/users/parents` and verify searching, suspending with a future date and reason, blocking with a reason, activating, and viewing status history.
- [ ] Visit `/cooldown`, `/credits`, and `/credits/students` to verify redirects to the new routes.
- [ ] Check `/audit` domain filter includes `User accounts (user.*)` and renders labels for the new actions.
