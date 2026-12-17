# 2026-12-16 - downtime-and-number-formats (frontend)

## Summary

The work order page had no way to record or see a production stoppage, and Settings had no way to add a number format that was missing. This PR adds downtime entry and history on work orders, a View action for every work order, and an Add Number Format button.

## What changed

| File | Change |
|---|---|
| `src/features/production/components/DowntimeModal.tsx` (new) | Form to add a downtime or end the open one |
| `src/features/production/components/DateTimeField.tsx` (new) | Date, hour, minute and AM/PM input |
| `src/features/production/components/ViewWorkOrderModal.tsx` (new) | Work order details with items and downtime history |
| `src/features/production/components/Detail.tsx` (new) | Label and value block, moved out of the approve modal |
| `src/features/production/components/ApproveWorkOrderModal.tsx` | Uses the shared `Detail`, no real change |
| `src/features/production/components/WorkOrderTab.tsx` | Downtime column with Stopped badge, and View and Add or End downtime actions |
| `src/features/production/downtime.ts` (new) | Time and duration helpers |
| `src/features/production/api.ts`, `types.ts` | Downtime calls and types |
| `src/features/settings/AddNumberFormatModal.tsx` (new) | Form to add a number format, with a preview |
| `src/features/settings/NumberConfigurationTab.tsx` | Add Number Format button and a clearer empty message |
| `src/features/settings/api.ts`, `types.ts` | Calls and types for adding a format |

## Why

Users need to note why and for how long production stopped, and see it on the work order. They also need to add number formats themselves, because documents cannot be saved without one.

## How

**Downtime action**: In progress rows show Add downtime, which changes to End downtime while one is open.

**Times**: the user picks a date and a 12 hour time, which is sent to the API as an ISO time.

**Total downtime**: the list column shows finished downtimes only. An open one shows as a red Stopped badge.

**Actions column**: it now shows on every tab, including Completed, because View is always available. Approve, downtime and finish still need the approve permission.

**Number formats**: picking a document type fills in the suggested format, which can be changed before saving.

## Test plan

**Automated tests (no tests run, build and lint only):**
- [x] `npm run build` (`tsc -b` and `vite build`): passed
- [x] `oxlint` on the changed files: 3 `set-state-in-effect` warnings, in `ViewWorkOrderModal.tsx`, `ApproveWorkOrderModal.tsx` and `NumberConfigurationTab.tsx`
