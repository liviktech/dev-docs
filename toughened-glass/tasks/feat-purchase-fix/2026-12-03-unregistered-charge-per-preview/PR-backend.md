# 2026-12-03 - unregistered-and-charge-per (backend)

## Summary
Two things were missing in the backend. A customer with no GSTIN could not get an invoice through the GST step, because the e-Invoice and e-Way Bill code refused to run without a buyer GSTIN. And the Charge Per options of an order size (Actual, +20MM, +30MM, +50MM) were fixed in the code and in a database check, so a new option could not be added. This PR adds an explicit "unregistered customer" flag with the GST rules that go with it, two configurable e-Way Bill limits, and a Charge Per master whose records carry the allowance (mm) used in the size calculation.

Registered customers behave exactly as before. For the four existing Charge Per options the calculated sizes are identical to before (checked with 45 test inputs, see "Test plan").

## What changed

| File | Change |
|---|---|
| `src/database/migrations/220_party_unregistered.sql` (new) | Adds `master.party.is_unregistered` (default false, so every existing party stays registered). |
| `src/database/migrations/221_eway_bill_limits.sql` (new) | Adds two limits to `core.company`: `eway_bill_limit_intra_state` and `eway_bill_limit_inter_state` (default 50000, must be 0 or more). |
| `src/database/migrations/222_charge_per_master.sql` (new) | Creates `master.charge_per` (code, name, `allowance_mm`, active flag, created by), copies the four existing options in for every company, widens `sales.order_booking_size.charge_per` to 50 characters, drops its 4-value check, and adds the four Charge Per rights (inactive, like every new catalog right). |
| `src/modules/master/party/party.schema.ts`, `party.types.ts`, `party.repository.ts` | The party carries `isUnregistered`. An unregistered party must have a state on its main address and never stores a GSTIN. A registered party is validated as before. |
| `src/shared/gst/gst-codes.util.ts` | Adds the `URP` code, the default 50000 limit and the limits type. |
| `src/shared/gst/gst-invoice-snapshot.ts` | An unregistered buyer is sent as `URP`, with the state taken from the address. The snapshot now says whether an e-Way Bill is required and which limit applied (`ewayBillRule`). |
| `src/shared/gst/gst-invoice-source.repository.ts` | Reads the party's unregistered flag and the company's two limits. |
| `src/shared/gst/eway-bill-requirement.ts` (new) | `isEwayBillRequired`: the same rule for the dispatch screens. Only an unregistered customer's invoice can be "not required", and if the invoice cannot be read it counts as required. |
| `src/modules/e-invoice/e-invoice.service.ts` | Refuses to generate an e-Invoice for an unregistered customer (code `EINVOICE_NOT_APPLICABLE_UNREGISTERED`). Nothing is sent to the portal. |
| `src/modules/e-way-bill/e-way-bill.service.ts` | Comment only, no behaviour change. It records that an e-Way Bill below the limit is optional, so nothing here refuses it. The buyer `URP` and the limit come from the snapshot. |
| `src/modules/dispatch/dispatch-shipment.repository.ts`, `dispatch-shipment.service.ts`, `dispatch.types.ts` | Each invoice of a shipment now says whether it needs an e-Way Bill (`eWayBillRequired`). |
| `src/modules/final-invoice/final-invoice.repository.ts`, `final-invoice.types.ts` | The Final Invoice list returns `party_unregistered`. |
| `src/modules/master/admin-configuration/admin-configuration.repository.ts`, `admin-configuration.schema.ts` | The two e-Way Bill limits can be read and saved (left out of a request means kept). |
| `src/modules/master/stock-option/stock-option.config.ts` | Adds the Charge Per config with the `allowanceMm` field, and a new `lockedWhenUsed` setting. |
| `src/modules/master/stock-option/stock-option.repository.ts`, `stock-option.service.ts` | Extra fields come back as text. A record that a saved order size uses keeps its code and allowance (error code `CHARGE_PER_IN_USE`). |
| `src/modules/master/stock-option/stock-option.routes.ts`, `src/modules/master/master.routes.ts`, `master-rights.ts`, `src/shared/rbac/permissions.ts` | Mounts `/master/charge-per` with its own View, Add, Edit and Delete rights. |
| `src/modules/master/lookup/lookup.datasets.ts`, `lookup.repository.ts` | Adds `chargePer` (with the allowance) to the central lookup. |
| `src/modules/order-booking/order-booking.repository.ts` | The chargeable width and height now add the allowance of the Charge Per record instead of a fixed +20/+30/+50. Same change for new and edited sizes. |
| `src/modules/order-booking/order-booking.schema.ts` | A size accepts any Charge Per code (the old fixed list is gone). |
| `src/shared/constants/error-messages.ts` | Adds the "already used by saved orders" message. |
| `src/shared/gst/unregistered-buyer.test.ts` (new) | 14 tests for the unregistered rules. |
| `src/modules/master/stock-option/supplier-isolation.test.ts` (new) | 4 tests that Supplier GSTIN, PIN code and Purchase code are not affected. |
| `tests/charge-per-master.test.ts` (new) | 5 tests for the Charge Per master. |
| `tests/rbac-permission-catalog.test.ts` | Adds migration 222 to the list of catalog migrations. No other change. |

## Why
Small customers without a GSTIN were blocked at the invoice stage even though the earlier steps already worked for them. GST rules treat them differently: no e-Invoice, and an e-Way Bill only above a value limit (buyer shown as URP). Separately, the production team wanted to add Charge Per options themselves, but each option was hardcoded in the frontend, in the size SQL and in a database check.

## How
**Explicit unregistered flag**: A party is unregistered only when someone ticks it. A blank GSTIN on a registered party is still refused, so a forgotten GSTIN can never silently skip the e-Invoice.

**e-Way Bill rule**: A registered customer always needs one, as before. For an unregistered customer it is required only when the invoice value is above the limit. The limit used depends on where the goods go, compared with the seller's state: the "within state" limit or the "other state" limit. At or below the limit the bill is "not required" but can still be generated.

**Tax type is not changed**: CGST/SGST or IGST still comes from the seller and buyer states. Being unregistered does not decide it.

**Charge Per allowance**: Each record stores its allowance in millimetres. When a size is saved, the allowance is read from the master (outside the save transaction, read only) and added to the actual width and height. If the master table is not there yet, the four built-in values are used so saving still works. A size stores the record's code. If the code does not exist the save is refused with `CHARGE_PER_NOT_FOUND`.

**Lock once used**: When a saved order size uses a record, its code and allowance cannot change. Name and active status still can. Deactivating a used record is allowed.

**Same machinery as other masters**: Charge Per reuses the shared stock-option code (like Layer, Port, Logo and Supplier) rather than a new module. The two additions are generic: extra fields returned as text, and the lock-when-used setting. Other masters do not use the lock.

## Decisions made
**Optional e-Way Bill below the limit.** The server does not refuse to generate one below the limit, because GST permits a voluntary bill. The screens show it as "Not Required (Optional)" with the Generate button still available. Refusing it was considered and not picked.

**Both limits configurable, both start at 50000.** The intra-state limit may differ for Tamil Nadu. It is a setting on Admin Configuration, so it changes without a code change.

**Dispatch reuses the invoice rule.** Instead of repeating the limit logic in SQL, dispatch calls the same snapshot rule (`isEwayBillRequired`). Only unregistered customers trigger the extra read, so registered invoices cost nothing extra.

**Rights inserted inactive.** The permission catalog test requires new Master Data rights to start inactive. Super Admin and Admin pass every check anyway. Other roles need the rights switched on first.

**Allowance read before the transaction.** Reading it inside the save would abort the whole transaction if the table were missing. Reading it outside lets older databases keep working with the four built-in values.

## Notes
- Migrations 220, 221 and 222 are tested only on a local scratch Postgres. They are not applied to the shared Neon database. The new code reads their columns, so apply all three before running this code against that database.
- The PI sheet attachment builder (`src/modules/notifications/attachments/pi-sheet/pi-sheet.format.ts`) still has the four built-in allowances. It only matters for very old rows that have no saved chargeable sides.
- `src/modules/master/stock-option/stock-option.routes.ts` and `master.routes.ts` only gain the new route and mount. No other master changes behaviour.

## Test plan
**Automated tests (full run: 1458 tests, 1428 passing, 11 failing, all 11 already failing before, see Bugs):**
- [x] `src/shared/gst/unregistered-buyer.test.ts`: 14 cases passing (URP and state from the address, the exact limit, limits by delivery state, billing and delivery in different states, several addresses, optional generation, registered customer unchanged, registered customer with a blank GSTIN still refused).
- [x] `src/modules/master/stock-option/supplier-isolation.test.ts`: 4 cases passing (Supplier GSTIN stays optional and 15 characters, PIN code rule unchanged, no unregistered field on suppliers, supplier and purchase code does not use the flag).
- [x] `tests/charge-per-master.test.ts`: 5 cases passing (allowance 0 to 999 whole mm, name required, locked fields, mount and rights, order size accepts any code).
- [x] `tests/rbac-permission-catalog.test.ts`: 381 checks passing, `tests/master-route-rights.test.ts`: 51 checks passing.
- [x] Full run of `tests/*.test.ts` and `src/**/*.test.ts` on a local Postgres with every migration applied: 1458 tests. A clean checkout of the code before the Charge Per commit gives 1448 tests with the same 11 failures. The 10 extra tests are the new Charge Per tests, all passing.
- [x] `npx tsc --noEmit`: no errors.

**Manual checks (local scratch Postgres, not the Neon database):**
- [x] Migration 222 compared before and after on a database with legacy order sizes: the only differences were the new `master.charge_per` table (4 rows), 4 new rights rows, the widened `charge_per` column and the dropped check. The other 197 tables had identical contents, and the schema dump differed only by those objects.
- [x] Old code against the old database and new code against the migrated one, with the same 45 size inputs (5 Charge Per values, 3 discount types, 3 side layouts, insert and update): identical rows every time.
- [x] A script against the migrated database (21 checks): create, duplicate name refused, lookup with allowance, edit while unused, chargeable size uses the record's allowance (1000 wide with allowance 45 saved as 1045), allowance and code locked once a size uses the record, name change and deactivate still allowed.
- [x] A script for the party flow (10 checks): schema rules, save and read back, GSTIN dropped for unregistered and restored when switched back. Admin Configuration limits saved and kept (5 checks).
- [ ] Not run against the Neon database: migrations 220, 221 and 222 are not applied there.
- [ ] Not run through the HTTP API with a real login: the local database had no seeded users, so the checks above call the services and repositories directly.
