# 2026-12-12 - account-status-credit-rules (backend)

## Summary

Previously, credit rules could be edited while active (with only an `is_active` boolean), and admins had no endpoints to list parents or suspend/block student and parent accounts. This PR introduces the `draft` / `active` / `inactive` lifecycle for credit rules (with cloning and duplicate active rule protection) and adds the new `accounts` module for listing parents, updating student/parent account status with an audit history table, and automatically expiring suspensions via `effective_user_status`.

**Web app and mobile app changes are not included on purpose** - this task only covers the admin panel and backend repositories.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/0030_credit-rule-status.sql` (new) | Replaces `credit_rules.is_active` with `status` (`draft`, `active`, `inactive`), adds `cloned_from`, and adds unique index `credit_rules_active_config_key` on `(rule_type, settings)` where `status = 'active'`. |
| `src/database/migrations/0031_user-account-status.sql` (new) | Adds `suspended` and `blocked` to `user_status`, adds `status_reason` and `suspended_until` on `users`, creates `effective_user_status(status, suspended_until)`, and creates `user_status_events`. |
| `src/shared/account/account-status.ts` (new) | Shared status reason map, Zod schemas (`statusReasonSchema`, `accountStatusSchema`, `accountFields`), and `ACCOUNT_COLUMNS` SQL snippet using `effective_user_status`. |
| `src/modules/accounts/accounts.module.ts` (new) | NestJS module registering `AccountsAdminController`, `AccountsService`, and `AccountsRepository`. |
| `src/modules/accounts/accounts-admin.controller.ts` (new) | Admin endpoints: `GET /admin/users/parents`, `POST /admin/users/:userId/status`, and `GET /admin/users/:userId/status-history`. |
| `src/modules/accounts/accounts.service.ts` (new) | Business logic for updating account status in a transaction (with `ACCOUNT_STATUS_UNCHANGED` check and audit recording), fetching history, and listing parents. |
| `src/modules/accounts/repositories/accounts.repository.ts` (new) | Database queries for row-locking accounts, updating status and inserting `user_status_events`, reading history (limit 100), and listing parents with approved children. |
| `src/modules/accounts/schemas/account.schemas.ts` (new) | Request and response Zod schemas for parent list, status update (requiring future `suspendedUntil` for `suspended`), and status history. |
| `src/app.module.ts` | Registered `AccountsModule`. |
| `src/shared/constants/http.constants.ts` | Added `CREDIT_RULE_LOCKED`, `CREDIT_RULE_DUPLICATE`, and `ACCOUNT_STATUS_UNCHANGED` error codes. |
| `src/modules/auth/auth.service.ts` | Updated sign-in, token refresh, and email verification checks to use effective account status and return clear `403 ACCOUNT_INACTIVE` messages with status, reason category, and suspension end date (never internal admin notes). |
| `src/modules/auth/interfaces/auth.interfaces.ts` | Updated auth user/principal types for the expanded status fields. |
| `src/modules/auth/repositories/sessions.repository.ts` | Updated session queries to read effective account status. |
| `src/modules/auth/repositories/users.repository.ts` | Updated user queries to read `effective_user_status` and related columns. |
| `src/modules/auth/schemas/auth-response.schemas.ts` | Updated auth response schema for account status. |
| `src/modules/credits/credits-admin.controller.ts` | Updated rule endpoints to create/edit drafts and added `POST /admin/credits/rules/:ruleId/activate` and `.../deactivate`. |
| `src/modules/credits/schemas/credit.schemas.ts` | Replaced `isActive` with `status`, added `createdAt` and `clonedFromId`, added `createCreditRuleBodySchema`, and included `accountFields` in student responses. |
| `src/modules/credits/repositories/credits.repository.ts` | Updated rule queries for `status` and `cloned_from`, added `findActiveDuplicate` and `setRuleStatus`, and selected `ACCOUNT_COLUMNS` for student queries. |
| `src/modules/credits/services/credits.service.ts` | Enforced draft-only editing (`409 CREDIT_RULE_LOCKED`), clone replacement on activate, duplicate active condition check (`409 CREDIT_RULE_DUPLICATE`), award flush before activate/deactivate, and audit logging. |
| `src/modules/notifications/repositories/notification-outbox.repository.ts` | Checked `effective_user_status(status, suspended_until) = 'active'` for `PARENT_LINK_REQUEST`, `PARENT_LINK_APPROVED`, and `canReceive`. |
| `src/modules/parent/repositories/parent-links.repository.ts` | Used `effective_user_status` for lookup/validation and changed linked child check to `c.status <> 'disabled'` so parents can still see a suspended or blocked child's dashboard. |
| `test/integration/credits.int-spec.ts` | Updated integration tests for the new credit rule lifecycle (`draft`, `active`, `inactive`, cloning, duplicate protection). |
| `test/integration/accounts.int-spec.ts` (new) | Integration tests covering account status changes, history, parent listing, and auth enforcement. |
| `architecture.md` | Documented credit rule lifecycle (migration 0030) and section 10o account status (migration 0031). |

## Why

Credit rules needed a safe way to change without mutating live rules mid-flight or allowing two active rules to reward the same condition. User management needed first-class suspend and block states for students and parents, with automatic suspension expiry, immediate access revocation, and a permanent history of every change.

## How

**Credit rule lifecycle**: Every new rule starts as `draft`. Only drafts can be edited (`PATCH` returns `409 CREDIT_RULE_LOCKED` otherwise). To change an active or inactive rule, an admin creates a clone with `clonedFromId`. Activating a clone awards what is currently owed, checks for duplicate active rules with the same `(rule_type, settings)` (ignoring the rule being replaced), switches off the source active rule if it is still active, and sets the clone to `active` with `effective_from = now()`.

**Effective account status**: Reading status through `effective_user_status(status, suspended_until)` ensures a suspension automatically behaves as `active` once `suspended_until <= now()` without needing a cron job. `disabled` remains reserved for deleted accounts.

**Immediate enforcement and privacy**: Auth checks and session refresh reject suspended or blocked accounts right away with `403 ACCOUNT_INACTIVE`. After proof of identity (password, Google, refresh token), the message includes the suspension end date and reason category, while admin `note` values are never returned to users. Parents still retain dashboard access for a suspended or blocked child because the linked child check uses `c.status <> 'disabled'`.

**Atomic status updates**: `AccountsService.setStatus` row-locks the user row (`FOR UPDATE`), checks for redundant activation (`409 ACCOUNT_STATUS_UNCHANGED`), updates `users`, inserts an append-only row into `user_status_events`, and records an audit event (`user.status.update`).

## Decisions made

**Use a PostgreSQL function `effective_user_status` instead of a background job.** This keeps suspension expiry exact on every query across auth, notifications, parent links, and admin views without extra scheduler complexity.

**Compare `status::text = 'suspended'` inside migration 0031.** PostgreSQL does not allow referencing newly added enum values directly in the same migration transaction, so comparing as text avoids a migration failure.

## Test plan

**Automated tests (typecheck passing; lint and unit tests hit sandbox issues):**
- [x] `npm run typecheck` (`tsc --noEmit -p tsconfig.json`): passed with no errors.
- [ ] `npm run lint` (`oxlint --type-aware --deny-warnings src/ test/`): failed to spawn `tsgolint.exe` inside the sandbox (`UNKNOWN` / errno `-4094`).
- [ ] `npm run test` (`vitest run`): 14 test files passed (173 tests passed), 13 suites failed to initialize inside the sandbox (`Cannot read properties of undefined (reading 'config')` / `Vitest failed to find the current suite`).
- [ ] `test/integration/accounts.int-spec.ts` and `test/integration/credits.int-spec.ts`: not run here because integration tests require a running PostgreSQL database.

**Manual checks (local):**
- [ ] Call `POST /api/v1/admin/credits/rules`, `PATCH`, `POST .../activate`, and `POST .../deactivate` including cloning an active rule and triggering `409 CREDIT_RULE_LOCKED` and `409 CREDIT_RULE_DUPLICATE`.
- [ ] Call `GET /api/v1/admin/users/parents`, `POST /api/v1/admin/users/:userId/status`, and `GET /api/v1/admin/users/:userId/status-history`.
- [ ] Verify a suspended or blocked student/parent is rejected immediately on existing sessions, refresh, and sign-in without exposing the internal admin note.
