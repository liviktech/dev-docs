# 2026-12-22 - item-country-checks (backend)

**Companion PR**: `eyegen-tool-frontend` - `<frontend PR link>` (country fields and the registration warning). Merge and deploy the backend first and run the migration and seed, or the country dropdowns are empty.

## Summary

Countries were a fixed list in the frontend with no codes, while item country registrations are saved by code, so the two could not be matched. Item country registrations were also never checked against a sale. This PR adds a country table with codes, an endpoint for it, and an endpoint that lists the items on a document that are not registered for the ship-to country. It type checks. The migration, seed and new endpoints were not run.

**Blocking a sale is not included on purpose** - the check only warns, because existing items may have no registrations entered.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/131_country.sql` (new) | `master.country` table (code, name, sort order, active) |
| `src/database/seeds/admin/003_country.sql` (new) | 10 countries. Existing rows are left as they are |
| `src/modules/master-config/country/` (new) | `GET /master-config/countries`, open to any signed-in user |
| `src/modules/master-config/master-config.routes.ts` | Mounts the country routes |
| `src/modules/master-config/item/item.routes.ts`, `item.schema.ts`, `item.controller.ts` | `GET /master-config/items/registration-warnings?country=&itemIds=` |
| `src/modules/master-config/item/item.service.ts`, `item.repository.ts` | Finds items with no registration, or an expired one, for the country |

## Why

A registration says an item may be sold in a country. Without a shared list of codes and a check, nobody was told when an export included an item that was not registered.

## How

**One list**: addresses save the country name and registrations save the code. The check turns the name into the code through `master.country`.

**Warning data only**: India returns nothing. A name that is not in the table returns `countryKnown: false`, so the screen can say it could not check. Only FG, OEM, TRD and RM items are checked.

## Decisions made

**Seed file instead of a management screen.** A new country is a line in the seed and a `root:seed` run. A screen was not asked for.

**Open endpoints.** Both are read only reference data for forms, like the item lookup. The warning returns item codes and names only.

## Bugs found while testing (already there before, not fixed here)

**1. The item Licence No. is never printed on box labels.** The label takes the licence from Company Profile (MD-5 first), so an item under a different licence carries the wrong number. Affects box labels of production and delivery orders.

## Notes

- The server still accepts any 2 or 3 letter code on a registration. It does not check it against the new table.
- Renaming a country breaks the match for addresses already saved with the old name, because addresses save the name.
- Quantity Per Box is made mandatory by the screens only. The server does not enforce it.

## Next steps

- Save the country code on addresses too.
- Add a report of registrations that are expired or close to expiry.
- Decide whether box labels should print the item Licence No.

## Test plan

**Automated tests (no test files):**
- [x] `npx tsc --noEmit`: passed
- [x] `npm run check:permissions`: the new routes are not listed as unguarded

**Manual checks (local):**
- [ ] `npm run migrate` and `npm run root:seed` - not run, the database was not changed
- [ ] Both new endpoints - not called, they need the migration first
