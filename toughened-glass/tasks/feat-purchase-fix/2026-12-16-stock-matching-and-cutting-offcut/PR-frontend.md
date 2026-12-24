# 2026-12-16 - stock-matching-and-cutting-offcut (frontend)

## Summary

The Cutting popup treated customer glass differently from our own stock: editing the finished glass did not recalculate the offcut, and the offcut boxes were never locked when nothing was left over. Both now behave the same for customer glass and our own stock, on desktop and mobile.

## What changed

| File | Change |
|---|---|
| `src/features/production-scan/components/cutting-entry-dialog.tsx` | Removed the customer glass exceptions for recalculating and locking the offcut. |
| `src/features/pwa/work-orders/mobile-piece-detail.tsx` | Same change for the mobile Cutting sheet. |

## Why

Company stock (With Material) was confirmed as the correct behaviour, and customer glass had to follow it.

## How

**Recalculation**: editing the finished glass recalculates the offcut length from the glass taken.

**Locking**: when the plan has no leftover, the offcut boxes stay at 0 for both kinds of glass.

**Kept the same**: the message saying the balance stays with the customer.

## Notes

- Deploy with the backend PR of the same name, which sends the actual SQM as the finished glass.

## Test plan

**Automated tests (no frontend tests for these screens):**
- [x] `npx tsc --noEmit -p tsconfig.app.json`: passes

**Manual checks (local):**
- [ ] Complete Cutting on a customer glass piece on desktop and mobile, edit the finished glass and check the offcut - not run in the app yet
