# 2026-12-15 - inventory-item-flow (frontend)

## Summary
The PVC frontend had no screens for managing items or viewing stock. This PR adds an **Item Master** area (items list with simple RM/FG creation modal, modular tabbed detail/edit page, brands, and UOMs with bag/unit weights) and an **Inventory** area (stock balances, stock movements, locations, and opening stock), wired to the backend APIs with sidebar entries and permission checks. UI was iteratively refined based on user feedback: simplified item creation into a modal without `Polymer Grade / Spec`, removed `Decimals` on UOMs in favor of `Bag / Unit Weight (kg)`, simplified Items & Stock tabs to 3 tabs without extra dropdowns, removed Categories & HSN/SAC from the sidebar dropdown, fixed sidebar multi-tab highlight bugs, and removed approval/Mfg/Exp date restrictions on Opening Stock. Frontend `typecheck`, `lint`, and `build` all pass.

**Stock reservation screens are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/features/items/pages/ItemsPage.tsx` (new) | Items list simplified to 3 filter tabs (`All`, `Finished Goods`, `Raw Materials`), search toolbar (dropdown filters removed), CSV import trigger, and modal-based **Create Item** button. |
| `src/features/items/components/ItemCreateModal.tsx` (new) | Simple item creation modal with **Raw Material (`RM`)** / **Finished Good (`FG`)** selector, auto SKU preview, Base Unit dropdown (displaying `weightKg` when set), Item Name, Brand, Rate, GST %, and HSN/SAC (without `Polymer Grade / Spec`; sets `expiryTracked: false`). |
| `src/features/items/pages/ItemDetailPage.tsx` (new) | Modularized item detail/edit page split across `itemFormState.ts`, `ItemDetailsTab.tsx` (without `Polymer Grade / Spec`, displaying UOM `weightKg`), `ItemAttributesTab.tsx`, `ItemQualityTab.tsx`, `ItemSuppliersTab.tsx`, and `ItemWorkflowBar.tsx`. |
| `src/features/items/pages/UomsPage.tsx`, `BrandsPage.tsx` (new) | Master data pages with create/edit modals and active toggles. `UomsPage.tsx` replaces the `Decimals` column/input with an optional **Bag / Unit Weight (kg)** (`weightKg`) column/input (auto-defaulting decimals in the API payload). |
| `src/features/items/components/*`, `api.ts`, `types.ts`, `index.ts` (new) | Item modals, modular tabs, shared form state, API clients, and TypeScript types (`UomItem.weightKg`). |
| `src/features/inventory/pages/InventoryStockPage.tsx` (new) | Item-wise stock page with 3 filter tabs (`All Stocks`, `Raw Materials`, `Finished Goods`) querying across active warehouse locations, on-hand/reserved/available quantities, and lot/location detail modal. |
| `src/features/inventory/components/OpeningStockModal.tsx` (new) | Opening stock modal allowing any active created item (no approval-only copy or restriction) to record lot balance with quantity, location, rate, and optional supplier batch/lot number (`Mfg Date` and `Exp Date` removed). |
| `src/features/inventory/pages/InventoryMovementsPage.tsx`, `InventoryLocationsPage.tsx`, `components/*`, `api.ts`, `types.ts`, `index.ts` (new) | Stock movements ledger, warehouse locations & location-type management, modals, and API types. |
| `src/routes/AppRoutes.tsx` | Adds `/items/*` and `/inventory/*` routes behind permissions; redirects `/items/new` to `/items`, `/inventory` to stock, and `/inventory/ledger` to movements. |
| `src/config/appConfig.ts` | Adds **Inventory** and **Item Master** (`Items`, `Brands`, `Units (UOM)` — Categories and HSN/SAC removed) sidebar groups and search entries. |
| `src/components/layout/Sidebar.tsx` | Maps feature keys for dynamic module visibility and fixes sibling route active-state highlighting (`hasMoreSpecificSibling`) so clicking `Brands` or `Units (UOM)` does not keep `Items` highlighted. |
| `src/features/auth/permissions.ts` | Adds the new Item Master and Inventory permission constants matching the backend. |
| `src/components/shared/DataTable.tsx` | Renders `EmptyState` (`emptyTitle` and `emptyDescription` props) inside the table state when no rows exist. |
| `src/services/masterApi.ts`, `src/types/navigation.ts` | Adds `weightKg?: number | null` to `MasterUom` and navigation typing updates. |

## Why
Users need a fast, uncluttered PVC-specific workflow for setting bag/unit weights on UOMs, creating Raw Material or Finished Good items in a modal, and immediately recording and viewing opening stock across raw materials and finished goods without extra approval or Mfg/Exp date friction.

## How
- **Modal-first creation**: Creating an item happens in `ItemCreateModal.tsx` directly on `/items` rather than a multi-section `/items/new` page, while full configuration remains accessible by clicking any item's SKU link into `ItemDetailPage.tsx`.
- **Modular detail tabs**: `ItemDetailPage.tsx` delegates tab rendering and form state to dedicated tab modules (`ItemDetailsTab.tsx`, `ItemAttributesTab.tsx`, `ItemQualityTab.tsx`, `ItemSuppliersTab.tsx`) and `itemFormState.ts`.
- **Clean empty states**: `DataTable.tsx` renders `EmptyState` cleanly across unpopulated tables.

## Decisions made
- **Reservations screens removed**: Standalone stock reservations UI was omitted for now; `Reserved` quantity on `InventoryStockPage` reflects sales order allocations.
- **Categories & HSN/SAC hidden from Item Master sidebar**: Removed from sidebar navigation and `src/features/items/index.ts` exports per user request.
- **Simplified filters & modals**: Kept 3 filter tabs on both Items (`All`, `Finished Goods`, `Raw Materials`) and Stock (`All Stocks`, `Raw Materials`, `Finished Goods`), removed `Polymer Grade / Spec`, removed `Decimals` on UOMs, and removed `Mfg Date` / `Exp Date` in `OpeningStockModal.tsx`.

## Test plan
**Automated checks:**
- [x] `npm run typecheck` (`tsc -b --noEmit`) — **Passed (exit 0)**
- [x] `npm run lint` (`oxlint`) — **Passed with 0 errors** across 251 files (101 existing warnings)
- [x] `npm run build` (`tsc -b && vite build`) — **Passed (exit 0)**
- [ ] Component unit tests not yet added for new screens.

**Manual checks (in browser):**
- [x] Verified clean empty states on Items and Inventory tables after clearing seed/mock data.
- [x] Iteratively reviewed UOM modal/table, Item Create modal, Sidebar Item Master tabs, Items tabs, and Opening Stock modal with user screenshots.
