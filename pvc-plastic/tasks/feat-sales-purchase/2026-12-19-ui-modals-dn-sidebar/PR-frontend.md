# 2026-12-19 - ui-modals-dn-sidebar (frontend)

## Summary

This PR updates the Administration sidebar icons and renames **Nominal Diameter (DIA)** to **Diameter Nominal (DN)**, standardizes the global modal components (hiding header descriptions, darkening labels, slightly increasing text size, pinning footers cleanly outside the scroll area, and tightening spacing), converts **Customer**, **Supplier**, **Purchase Quotation**, and **Purchase Order** detail views to modals (removing the standalone view page code), and darkens/compacts spacing on **Purchase** and **Sales** pages without reducing font sizes.

## What changed

| File | Change |
|---|---|
| `src/config/appConfig.ts` | Replaced duplicate `Ruler` icons under Administration > Master Data and duplicate `Users` icon on Employees with distinct icons (`Diameter`, `Percent`, `Cylinder`, `Gauge`, `Ratio`, `Award`, `SwatchBook`, `IdCard`) in both `SIDEBAR_GROUPS` and `NAVIGATION_ITEMS`. Renamed `Nominal Diameter (DIA)` to `Diameter Nominal (DN)` and updated its description. |
| `src/features/items/pages/DiametersPage.tsx` | Renamed table header, page title, create/edit/view modal titles, input label (`Diameter Nominal (DN) — mm`), and view field label to `Diameter Nominal (DN)`. Replaced submit button `Ruler` icon with `Diameter`. |
| `src/features/items/pages/ItemsPage.tsx` | Renamed table header and item detail modal label from `Nominal Diameter` to `Diameter Nominal (DN)`. |
| `src/features/items/components/ItemCreateModal.tsx` | Updated validation message, field label (from `DN (mm)`), and select placeholder to `Diameter Nominal (DN)`. |
| `src/features/inventory/components/OpeningStockModal.tsx` | Renamed `Nominal Diameter (DN)` label to `Diameter Nominal (DN)`. |
| `src/features/inventory/components/StockItemDetailModal.tsx` | Renamed `Nominal Diameter (DN)` label to `Diameter Nominal (DN)`. |
| `src/components/ui/Modal.tsx` | Removed rendering of header `description` across all modals (prop kept optional for caller compatibility). Added optional `footer` (pinned below the scrollable body, removing horizontal scrollbars from negative-margin footers) and `headerBadge` props. Tightened header/body/footer padding and added `.modal-body` scope class with `overflow-x-hidden overflow-y-auto`. |
| `src/components/ui/DetailModal.tsx` | Forwarded `icon`, `headerBadge`, `variant`, and `footer` straight to `Modal` (eliminating `-mx-*` negative margins). Tightened `DetailSection` and `DetailField` padding/labels and added reusable `DetailRow` for key-value rows. |
| `src/components/commercial/PartyDetailModal.tsx` (new) | Reusable modal for Customer and Supplier details using `DetailModal`, `DetailSection`, `DetailRow`, and `headerBadge` (`StatusBadge`). Row 1 displays **Contact & GST** and **Bank Details** side by side at equal height; Row 2 displays **Credit & Terms** / **MSME & Compliance**; Row 3 displays **Billing Address** and **Shipping Addresses** side by side at equal height. Removes duplicate `Active` and code pills from the body and nests address boxes only when multiple shipping addresses exist. |
| `src/components/commercial/PartyMasterView.tsx` | Wired `PartyDetailModal` directly for both Customers and Suppliers when clicking the code link or **View** / **View Details** actions. |
| `src/components/commercial/PartyFormPage.tsx` | Updated save and back navigation to return directly to `basePath` since standalone Customer/Supplier detail routes were removed. Removed unused `saved` variable. Also includes two local edits already in the working tree before these changes: removed `PageHeader` subtitle and darkened Billing Address section heading to `text-slate-800`. |
| `src/components/commercial/PartyDetailPage.tsx` (deleted) | Deleted now-unused standalone party detail page. |
| `src/features/sales/pages/CustomersPage.tsx` | Removed `CustomerDetailPage` and unused `PartyDetailPage` import. |
| `src/features/sales/index.ts` | Removed `CustomerDetailPage` export. |
| `src/features/purchase/pages/SuppliersPage.tsx` | Removed `SupplierDetailPage` and unused `PartyDetailPage` import. |
| `src/features/purchase/index.ts` | Removed `SupplierDetailPage` export. |
| `src/features/purchase/components/PurchaseQuotationModal.tsx` (new) | View modal for Purchase Quotations with `StatusBadge` in `headerBadge`, Quotation Info, Terms & Remarks, Summary, Items table, Compare quotes modal, Cancel confirmation, Convert to PO, Edit, and View PO actions. |
| `src/features/purchase/components/PurchaseOrderModal.tsx` | Upgraded to the compact reusable `DetailModal`/`DetailSection`/`DetailRow` layout with `StatusBadge` in `headerBadge`, clickable origin quotation link, `onChanged` list refresh callback, and full view actions (`Edit PO`, `Print PO`, `Approve`, `Send` via Email/WhatsApp, `Create GRN`, `Create Bill`, `Cancel PO`). |
| `src/features/purchase/pages/PurchaseQuotationsPage.tsx` | Switched to `useRouteViewId('quotationId', '/purchase/quotations')`, wired `PurchaseQuotationModal` and `PurchaseOrderModal` on links/actions, and routed **Edit** to `/purchase/quotations/:id/edit`. |
| `src/features/purchase/pages/PurchaseOrdersPage.tsx` | Switched to `useRouteViewId('poId', '/purchase/purchase-orders')`, wired `PurchaseOrderModal` and `PurchaseQuotationModal` on links/actions, and passed `onChanged` to refresh the table. |
| `src/features/purchase/pages/PurchaseQuotationPage.tsx` | Removed read-only view page code (Compare quotes modal, Cancel dialog, Convert to PO, View PO). Now strictly Create/Edit; opening `/edit` on a non-`DRAFT` quote redirects to the view modal route. |
| `src/features/purchase/pages/PurchaseOrderPage.tsx` | Removed read-only view page code (`wantsEdit`, `DocumentStepper`, `Approve`, `Send`, `Print / PDF`, `Create GRN`, `Cancel PO`, send modal, confirm dialog, print preview modal). Now strictly Create/Edit; opening `/edit` on a non-editable PO redirects to the view modal route. |
| `src/routes/AppRoutes.tsx` | Removed `/sales/customers/:id` and `/purchase/suppliers/:id` routes and `CustomerDetailPage`/`SupplierDetailPage` imports. Updated `/purchase/quotations/:quotationId` and `/purchase/purchase-orders/:poId` to render the list pages with modals (matching Sales Quotations and Sales Orders). |
| `src/components/ui/Card.tsx` | Added `app-card`, `app-card-header`, and `app-card-content` marker classes (no visual change outside `.doc-labels`). |
| `src/features/purchase/components/DocumentFormParts.tsx` | Darkened `DocField` label (`font-semibold text-slate-700`) and `SummaryRow` muted text (`text-slate-600`). Tightened `DocField` margin, `DocSection` header bottom padding, and `SummaryRow` padding. |
| `src/features/purchase/components/PurchaseShell.tsx` | Added `.doc-labels` class and reduced outer vertical gap (`gap-3` to `gap-2`). |
| `src/features/sales/components/SalesShell.tsx` | Added `.doc-labels` class and reduced outer vertical gap (`gap-3` to `gap-2`). |
| `src/index.css` | Added `.modal-body` rules to darken labels (`var(--color-slate-700)`) and slightly bump `text-[11px]` (to `12px`) and `text-xs` (to `14px`) across all modals. Added `.doc-labels` rules for Purchase and Sales pages to darken labels/table headers and compact card/grid/table spacing without reducing any font sizes. |

## Why

- Administration > Master Data repeated `Ruler` across 8 items and `Users` across Users and Employees, making sidebar navigation hard to scan.
- The diameter master used `Nominal Diameter (DIA)` instead of the PVC/ISO naming convention `Diameter Nominal (DN)` used alongside `Pressure Nominal (PN)` and `Standard Dimension Ratio (SDR)`.
- Standalone detail pages for Customers, Suppliers, Purchase Quotations, and Purchase Orders broke consistency with the modal view pattern already used by Sales Quotations and Sales Orders.
- Modal headers carried unnecessary descriptions, light muted labels reduced readability, negative-margin footers triggered a horizontal scrollbar on Windows, and excessive card/form padding created empty space on both modals and Purchase/Sales document pages.

## How

**Distinct sidebar icons**: Each of the 17 Administration entries in `SIDEBAR_GROUPS` and `NAVIGATION_ITEMS` now maps to a unique Lucide icon verified against the installed `lucide-react` version.

**Global modal shell (`Modal.tsx` + `DetailModal.tsx` + `.modal-body`)**: Keeping `description?: string` optional avoids breaking any existing modal caller while ensuring header descriptions never render. Rendering `footer` as a dedicated flex sibling outside `.modal-body` fixes the horizontal overflow permanently across all modals. Scoped `.modal-body` rules in `src/index.css` apply theme-aware darkened labels and a slight `text-[11px]` / `text-xs` bump in both light and dark modes.

**Modal-driven detail routes (`useRouteViewId`)**: Customers and Suppliers open `PartyDetailModal` directly from `PartyMasterView`. Purchase Quotations and Purchase Orders mirror Sales Quotations and Sales Orders by keeping `/:id` URLs routed to the list page with the modal open and `/:id/edit` routed to the form page. Form pages redirect back to the modal route if opened on a non-editable record.

**Scoped Purchase/Sales styling (`.doc-labels`)**: Applying `.doc-labels` to `PurchaseShell` and `SalesShell` targets Purchase and Sales pages (including Create/Edit forms and detail views) while leaving portalled modals untouched. Font sizes are preserved and existing `font-semibold` weights are not overridden.

## Decisions made

**Kept `description?: string` prop on `ModalProps` and `DetailModalProps`.** Removing the prop would require touching dozens of modal callers without changing runtime behavior. Ignoring it inside `Modal` guarantees no header description renders anywhere while keeping TypeScript compatibility.

**Kept `PartyFormPage` and `PurchaseQuotationPage` / `PurchaseOrderPage` strictly for Create/Edit.** Redirecting non-editable records to the modal view route prevents stale bookmarks or direct `/edit` URLs from exposing read-only form pages.

**Scoped Purchase/Sales label darkening and spacing via `.doc-labels` on `PurchaseShell` / `SalesShell` instead of editing every form field.** This covers all Purchase and Sales pages in one maintainable place and never leaks into modals (which portal to `document.body`).

## Notes

- `src/components/commercial/PartyFormPage.tsx` already had local unstaged edits (subtitle removal and `Billing Address` heading darkening) before this work began; those were kept intact.
- `vite build` reports the pre-existing chunk size warning (`dist/assets/index-*.js` > 500 kB).

## Test plan

**Automated tests (typecheck, lint, and build passing):**
- [x] `npm --prefix pvc-plastic-frontend run typecheck`: passed with 0 errors after each change set.
- [x] `npm --prefix pvc-plastic-frontend run lint`: passed with 0 errors (111–112 pre-existing warnings, mostly `react(set-state-in-effect)`).
- [x] `oxlint` on the 6 modified Purchase modal/page files: passed with 0 errors (4 pre-existing warnings).
- [x] `npm --prefix pvc-plastic-frontend run build`: passed with 0 errors (`dist/assets/index-*.js`, built in 950ms).

**Manual checks (local):**
- [x] Reviewed user-provided screenshots of `PartyDetailModal` (spotted horizontal scrollbar, excessive white space, and body `Active`/code pills) and `PurchaseQuotationPage` (identified muted labels and excessive card padding).
- [ ] Not manually re-checked live in the browser after the final modal header badge, slight modal font-size bump, Purchase/Sales spacing tightening, and Purchase Quotation/Order modal conversion — verify visually in both light and dark themes.
