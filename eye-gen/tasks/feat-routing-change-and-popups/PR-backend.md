# 2026-12-31 - routing-change-request-fixes (backend)

## Summary

Submitting a routing change request in Manufacturing Setup failed with an internal server error, and the request list did not say what happened last on a request. This PR fixes the submit, sends the last history step with each request and routing, and updates the messages to the new button names. The API paths and request bodies are unchanged.

## What changed

| File | Change |
|---|---|
| `src/modules/master-config/routing-change/routing-change.repository.ts` | The stage progress query no longer reads `se.is_rework` and `se.held_wip_quantity`. The request query also returns the last history step (action, time and who did it). |
| `src/modules/master-config/routing-change/routing-change.service.ts` | The response has `submittedById`, `lastAction`, `lastActionAt` and `lastActionByName`. |
| `src/modules/master-config/routing-change/routing-change.types.ts` | Types for the new fields. |
| `src/modules/master-config/routing-change/routing-change.controller.ts` | Success messages now say "taken back", "sent back" and "cancelled". |
| `src/modules/master-config/routing/routing.repository.ts` | The open change on a routing also returns its last history step. |
| `src/modules/master-config/routing/routing.service.ts` | `openChange` has `lastAction`. Two error messages use the new wording ("Take back", "cancel"). |
| `src/modules/master-config/routing/routing.types.ts` | Types for `lastAction`. |

## Why

Users could not send a change for approval because the progress query failed with `column se.is_rework does not exist`. Once a request was taken back it was saved as a draft again, so the screen needs the last history step to tell a taken-back change apart from one being edited. The screen also needs to know who submitted a request, so it can hide Send Back on your own request.

## How

**Progress check**: a stage counts as started from its status, start time and saved records (parameter values, material issues, rejections and so on).

**Last step**: it is read from `manufacturing.routing_change_event`, newest first, one row per request. No new column or table.

**Messages only**: the stored action and status values (`WITHDRAWN`, `RETURNED`, `DISCARDED`) and the route names stay as they are. Only the words shown to users changed.

## Decisions made

**Two checks removed, not replaced.** A pending stage with no start time and no saved records is now treated as not started, even if it is marked as rework or has held WIP.

## Test plan

**Automated tests (all passing):**
- [x] `npx tsc --noEmit`: no errors
