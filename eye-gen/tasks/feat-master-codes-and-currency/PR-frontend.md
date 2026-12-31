# 2026-12-31 - master-codes-and-currency (frontend)

## Summary

Before this PR, adding a Settings master record required typing a unique code manually, the Add Currency dropdown was hardcoded to only 3 currencies (`INR`, `USD`, `EUR`), and exchange rate inputs were limited to 4 decimal places. This PR replaces manual code entry with a read-only preview of the next auto-generated code across all 9 master forms, populates the Add Currency dropdown from `Intl.supportedValuesOf('currency')`, and updates exchange rate inputs to accept 8 decimal places. Only the production build was run; none of the screens were tested live against the backend.

## What changed

| File | Change |
|---|---|
| `src/lib/next-code.ts` (new) | Adds `useNextCode(kind, enabled)` hook to fetch `/master-config/next-code/<kind>` with `gcTime: 0` so add forms never show a stale code. |
| `src/features/master-data/brands/brand-drawer.tsx`, `brand-form.tsx` | Shows disabled preview code on add and omits `brandCode` from the create request. |
| `src/features/master-data/categories/category-drawer.tsx`, `category-form.tsx` | Shows disabled preview code on add and omits `categoryCode` from the create request. |
| `src/features/master-data/employees/components/employee-drawer.tsx`, `employee-form.tsx`, `employees/types.ts` | Shows disabled preview code on add, makes `employeeCode` optional in `CreateEmployeeInput`, and omits it from the create request. |
| `src/features/master-data/payment-modes/payment-mode-drawer.tsx`, `payment-modes/types.ts` | Shows disabled preview code on add, makes `modeCode` optional in `CreatePaymentModeInput`, and omits it from the create request. |
| `src/features/master-data/regulatory/document-type-page.tsx`, `regulatory/types.ts` | Shows disabled preview code on add, makes `code` optional in `DocumentTypeInput`, and omits it from the save payload. |
| `src/features/master-data/types.ts` | Makes `categoryCode` and `brandCode` optional in their create input types. |
| `src/features/purchase/controls/department-dialogs.tsx` | Shows disabled preview code when creating (or editing an older division/department without a code) and omits `code` from the payload. |
| `src/features/sales/packing-lists/api.ts`, `src/features/settings/packing/packing-record-modal.tsx` | Shows disabled preview code for transporters and cartons on add, makes `code` optional in `saveTransporter` and `saveCarton`, and omits it from the payload. |
| `src/features/master-data/currencies/iso-currencies.ts` | Replaces hardcoded `['INR', 'USD', 'EUR']` with `Intl.supportedValuesOf('currency')` sorted by display name. |
| `src/features/master-data/currencies/currency-converter.tsx` | Updates conversion rounding, regex validation, and `decimalScale` from 4 to 8 decimal places. |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx`, `src/features/purchase/rfqs/components/quotation-entry-page.tsx`, `src/features/sales/components/currency-fields.tsx` | Updates exchange rate `NumberInput` `decimalScale` from 4 to 8. |
| `src/routeTree.gen.ts` | no real change (line endings only) |

## Why

Manual code entry on master forms added unnecessary friction, and restricting the currency picker to 3 currencies prevented users from adding other ISO currencies or entering accurate 8-decimal rates for low-value currencies.

## How

**Code preview on add forms**: `useNextCode` fetches the preview code only when creating a new record (or editing a division/department that has no saved code). The code input is disabled and styled monospace, and the create mutation omits the code field so the backend assigns the final code inside its locked transaction.

**All ISO currencies and 8-decimal rates**: `isoCurrencies()` reads `Intl.supportedValuesOf('currency')` with `Intl.DisplayNames` and `currencyDisplay: 'symbol'`, keeping the existing 2-decimal cap on currency amount formatting. Exchange rate inputs across Currency Converter, Purchase Orders, Supplier Quotations, and Sales Currency Fields now use `decimalScale={8}`.

## Notes

- Merge and deploy the backend PR (including its migration) before testing these screens live, as the create forms omit `code` and rely on `/master-config/next-code/*` and 8-decimal rate validation on the server.
- `npm run build` prints an existing `eval` warning from `lottie-web` and a chunk-size notice, both unrelated to this PR.

## Test plan

**Automated tests (the repo has no test suite, so build only):**
- [x] `npm run build` (`tsc -b && vite build`): passes.

**Manual checks (local):**
- [ ] Add forms for all 9 master types showing preview code and saving without manual code - not tested live.
- [ ] Add Currency dropdown showing all ISO currencies and saving an 8-decimal exchange rate - not tested live.
