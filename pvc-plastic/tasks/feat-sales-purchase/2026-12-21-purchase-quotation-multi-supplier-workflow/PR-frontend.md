# 2026-12-21 - purchase-quotation-multi-supplier-workflow (frontend)

**Companion PR**: `pvc-plastic-backend` — `PR-backend.md`. Merge and migrate the backend first.

## Summary
Updates the Purchase Quotation and Purchase Order frontend flows:
- **Create / Edit Quotation (`PurchaseQuotationPage.tsx`)**:
  - Dedicated **Select Suppliers (N selected)** section with checkbox pills and a live GSTIN, State, and Tax type summary table when multiple suppliers are selected; creates **one** quotation with all selected suppliers attached.
  - Required **Valid till** date validation on save.
  - Commented out the **Received via** field and removed the duplicate **Add item** button inside the empty items state.
  - Allows editing `SENT` quotations as well as `DRAFT`.
- **Add / Edit Item Modal (`PurchaseLineItemModal.tsx`)**:
  - Moved **Material type** first and filtered the **Item** dropdown based on the selected Material type.
- **Quotations List & Modal (`PurchaseQuotationsPage.tsx`, `PurchaseQuotationModal.tsx`)**:
  - Displays multi-supplier `DRAFT`/`SENT` quotations using `CodeList` (`Supplier Name [+N]` pill with popover) and only the selected supplier once `CONFIRMED`/`CONVERTED`.
  - Added **Sent** and **Confirmed** tabs/KPIs, **Send Quotation** (kebab menu + modal footer on `DRAFT`), **Confirm** (`DRAFT`/`SENT`), and **Delete** (on `CANCELLED` quotations).
  - Moved supplier selection (**Select & Confirm** with confirmation dialog) exclusively into **Compare quotes**, removed duplicate supplier text and already-approved cards from **Compare quotes**, and hid **Compare quotes** for `CONFIRMED`/`CONVERTED`/`CANCELLED` quotations.
- **Purchase Order Creation (`PurchaseOrdersPage.tsx`, `PurchaseQuotationPickerModal.tsx`, `PurchaseOrderPage.tsx`)**:
  - Added **New Direct PO** and **New PO** (opens `PurchaseQuotationPickerModal` showing `CONFIRMED` quotations without a PO).
  - Restricted PO quotation linking to `CONFIRMED` quotations and renamed **Vendor** labels to **Supplier**.

`npx tsc --noEmit` and `npm run build` (`tsc -b && vite build`) pass.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/features/purchase/types.ts`, `src/features/purchase/api.ts` | Added `SENT` and `CONFIRMED` statuses, `PurchaseQuotationSupplier`, `suppliers` on summary/detail, plus `send`, `confirm`, and `remove` API calls. |
| `src/components/ui/Dropdown.tsx` | Added reusable `MultiDropdown` component. |
| `src/features/purchase/pages/PurchaseQuotationPage.tsx` | Dedicated `Select Suppliers` section, single-quotation submit with `supplierIds`, required `Valid till` validation, commented `Received via`, removed empty-state `Add item` button, allow editing `SENT`. |
| `src/features/purchase/components/PurchaseLineItemModal.tsx` | `Material type` field placed first; filters `Item` options by selected Material type. |
| `src/features/purchase/pages/PurchaseQuotationsPage.tsx` | `CodeList` supplier pill, `Sent` & `Confirmed` tabs, `Send Quotation` & `Delete` kebab actions, `Confirm` on `DRAFT`/`SENT`, `Convert to PO` on `CONFIRMED`. |
| `src/features/purchase/components/PurchaseQuotationModal.tsx` | `Send Quotation`, `Confirm`, and `Delete` actions; `Compare quotes` restricted to `DRAFT`/`SENT` and shows supplier **Select & Confirm** with confirmation dialog. |
| `src/features/purchase/components/PurchaseQuotationPickerModal.tsx` (new) | Modal to pick one or more `CONFIRMED` quotations of a single supplier to create a PO. |
| `src/features/purchase/pages/PurchaseOrdersPage.tsx`, `PurchaseOrderPage.tsx` | Added `New Direct PO` + `New PO` header buttons, `quotationIds` query param pre-fill, `CONFIRMED` quotation filter, and **Vendor** → **Supplier** rename. |

## Test plan
- [x] `npx tsc --noEmit` in `pvc-plastic-frontend`: passes.
- [x] `npm run build` (`tsc -b && vite build`) in `pvc-plastic-frontend`: passes (`3103 modules transformed`).
