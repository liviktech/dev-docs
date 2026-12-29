# 2026-12-29 - validation-errors (backend)

## Summary

Three request problems ended as a server error (HTTP 500) when they are the caller's mistake. A date that is not on the calendar, such as `2018-02-31`, passed the shared date rule because it only checked the text pattern, and the database then refused it. The complaint date had its own copy of the same weak rule. Approving an invoice with no request body failed in the validator, because Express 5 leaves `req.body` undefined when nothing is sent. This PR makes all three a clean 400 or a normal success, and makes any schema that fails inside a controller answer 400 instead of 500.

The type check passes. The new and existing cases listed in the test plan pass against the local test backend with the e2e test company. Nothing was tried on UAT.

## What changed

| File | Change |
|---|---|
| `src/shared/validators/common.schema.ts` | New `isRealIsoDate` and `isoDateString`. The `dateFrom` / `dateTo` list filter rule now uses them, so every list that spreads `dateRangeQueryShape` refuses a date that is not on the calendar |
| `src/modules/sales/complaint/complaint.ts` | The complaint date uses `isoDateString` instead of its own pattern check |
| `src/shared/validators/validate.middleware.ts` | A missing body is treated as `{}` before it is validated and assigned |
| `src/middlewares/error.middleware.ts` | A `ZodError` that reaches the error handler (a schema parsed inside a controller) now answers 400 `VALIDATION_ERROR` with the field details, not 500 |

## Why

Ticket 03 (bugs PRD-16, QLT-06, SAL-04). The date rule is shared by the production, purchase and inventory lists, so one weak rule gave a 500 on all of them. The real work was finding the shared spots: one helper for the calendar check, one place that handles a missing body, and one place that handles a schema failure.

## How

**Calendar check**: the value must match `YYYY-MM-DD` and then be rebuilt as a UTC date. If the year, month and day come back different, the date is refused. This catches `2018-02-31`, `2023-02-29` and `2026-04-31`, and accepts `2024-02-29`.

**Missing body**: only for `body`, and only when it is `undefined`. A body that is sent is not touched. An empty POST then goes through the same schema as `{}`.

**ZodError net**: the response has the same shape as the `validate` middleware's (`message`, `code`, `details`), so the web app shows it the same way.

## Decisions made

**Equal start and end dates stay allowed.** Only whether the date exists is checked here. Whether `dateFrom` may be after `dateTo` is not part of this change.

**The ZodError handler is a safety net, not a replacement.** Routes that use `validate()` already return 400. The handler only covers controllers that parse by hand.

## Notes

- The working folder also had two edits that are not part of this PR: `src/config/env.ts` and `src/middlewares/rate-limit.middleware.ts`. They are not described here and should not be in this commit.

## Test plan

**Automated tests (all passing, Playwright project `eyegen-e2e-tests`, local test backend):**
- [x] `tests/validation/calendar-dates.api.spec.ts` (new): 7 lists (manufacturing orders, sterilisation batches, purchase orders, goods receipts, material indents, inventory movements, inventory reservations) answer 400 `VALIDATION_ERROR` for `2018-02-31`, `2023-02-29` and `2026-04-31` in `dateFrom` and `dateTo`, and accept real dates including a leap day
- [x] `tests/quality/complaints.api.spec.ts`, `CMP-004`: a complaint dated `2026-02-30`, `2026-13-45` or `2026-00-10` is a 400
- [x] `tests/sales/sales-documents.api.spec.ts`, "approving without a request body works": approve with no body returns 200 and the invoice is ISSUED
- [x] Type check (`tsc --noEmit`): no errors
