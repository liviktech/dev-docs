# 2026-12-31 - master-codes-and-currency (backend)

## Summary

Before this PR, users had to type codes by hand when adding Settings masters (brands, categories, divisions, departments, payment modes, employees, document types, transporters, and cartons), exchange rates were capped at 4 decimal places (too coarse for currencies like VND or IDR), and the country seed only listed 10 countries. This PR adds auto-generated sequential master codes with a read-only preview endpoint, raises exchange rate precision to 8 decimal places, and seeds the rest of the world's countries.

## What changed

| File | Change |
|---|---|
| `src/modules/master-config/master-code/master-code.ts` (new) | Preview router (`GET /master-config/next-code/<kind>`) and `nextMasterCode` helper using a transaction-scoped advisory lock (`pg_advisory_xact_lock`) so concurrent creates cannot get the same code. |
| `src/modules/master-config/master-config.routes.ts` | Mounts `masterCodeRouter` under `/master-config/next-code`. |
| `src/modules/master-config/brand/*` | Makes `brandCode` optional on create and assigns the next `BRD-` code when omitted. |
| `src/modules/master-config/category/*` | Makes `categoryCode` optional on create and assigns the next `CAT-` code when omitted. |
| `src/modules/master-config/payment-mode/*` | Makes `modeCode` optional on create and assigns the next `PM_` code when omitted. |
| `src/modules/master-config/regulatory/*` | Makes `code` optional on create and assigns the next `DOC-` code when omitted. |
| `src/modules/director/director.schema.ts`, `director.service.ts` | Makes `employeeCode` optional on create and assigns the next `EMP-` code when omitted. |
| `src/modules/purchase/purchase-controls/purchase-controls.ts` | Assigns the next `DIV-` or `DEP-` code on create, and fills in a missing code when an older division or department without one is saved. |
| `src/modules/sales/packing-master/packing-master.ts` | Makes `code` optional on create and assigns the next `TRN-` or `CTN-` code when omitted; skips updating `code` when omitted on edit. |
| `src/modules/master-config/currency/currency.schema.ts`, `currency.service.ts` | Allows up to 8 decimal places on exchange rates (`multipleOf(0.00000001)`, max `100_000_000`) and updates the rate-change comparison threshold to `0.000000005`. |
| `src/database/migrations/142_exchange_rate_precision.sql` (new) | Widens `exchange_rate` (and `quote_exchange_rate` on `purchase.purchase_order`) from 4 decimals to `NUMERIC(18,8)` across master, sales, and purchase tables. Not yet run. |
| `src/database/seeds/admin/003_country.sql` | Adds the remaining countries after the initial 10 with sort order `100`. |

## Why

Typing codes by hand for every new master record was error-prone and slowed down setup. Low-value currencies such as Vietnamese dong (VND) or Indonesian rupiah (IDR) lose accuracy when stored as INR per 1 unit with only 4 decimal places. Expanding `003_country.sql` gives tenants the full country list out of the box instead of only 10 countries.

## How

**Sequential master codes**: `master-code.ts` defines a table mapping each kind (`brand`, `category`, `division`, `department`, `payment-mode`, `employee`, `document-type`, `transporter`, `carton`) to its table, column, prefix (`BRD-`, `CAT-`, `DIV-`, `DEP-`, `PM_`, `EMP-`, `DOC-`, `TRN-`, `CTN-`), and permission guard. On `GET /master-config/next-code/<kind>`, it returns the current highest numeric suffix plus 1 padded to 3 digits without locking. On create, `nextMasterCode` takes a `pg_advisory_xact_lock` keyed by tenant and kind inside the insert transaction before computing the next code. Existing callers that still pass an explicit code continue to work untouched.

**8-decimal exchange rates**: Validation in `currency.schema.ts` and the sync tolerance in `currency.service.ts` now match `NUMERIC(18,8)` defined in `142_exchange_rate_precision.sql`.

## Notes

- Migration `142_exchange_rate_precision.sql` has not been run yet; run `npm run migrate` (and `npm run root:seed` for `003_country.sql`) before testing against a database.

## Test plan

**Automated tests (the repo has no test suite, so build and checks only):**
- [x] `npm run build`: passes.
- [x] `npm run check:permissions`: passes (259 permission codes in use, all present in the catalogue).

**Manual checks (local):**
- [ ] Run migration `142_exchange_rate_precision.sql` and seed `003_country.sql` - not yet run.
- [ ] Create each master record without a code and verify auto-generation and concurrency locking - not tested against a live server.
- [ ] Save an 8-decimal exchange rate - blocked on running migration `142_exchange_rate_precision.sql`.
