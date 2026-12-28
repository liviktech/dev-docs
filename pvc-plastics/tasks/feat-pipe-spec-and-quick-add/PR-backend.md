# 2026-12-21 - pipe-spec-and-quick-add (backend)

## Summary

Implemented soft-deletion (archiving), regeneration, dependency preview, item migration, and audit logging for Pipe Spec SDR mappings in `pipe-spec.service.ts` and `pipe-spec.routes.ts`.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/062_pipe_spec_archive_and_audit.sql` (new) | Added `is_archived`, `archived_at`, `archived_by` to `master.pipe_spec_map`, replaced the table-level unique constraint with partial unique index `uq_pipe_spec_map_active` (`WHERE is_archived = FALSE`), and created `master.pipe_spec_audit`. |
| `src/modules/items/pipe-spec/pipe-spec.service.ts` | Filtered active mapping queries by `is_archived = FALSE`; added `previewMappingDelete`, `deleteAndRegenerateMapping` (supporting `KEEP_EXISTING` and `UPDATE_EXISTING` inside a transaction with audit logging), and `listPipeSpecAudit`. |
| `src/modules/items/pipe-spec/pipe-spec.routes.ts` | Added `POST /mappings/:id/preview-delete`, `POST /mappings/:id/delete-regenerate`, and `GET /audit` endpoints with Zod validation and `MASTER_DATA.PIPE_SPEC` permission checks. |

## Why

Deleting or regenerating an SDR mapping when finished-good items already reference that Grade + PN previously risked breaking item specifications or losing historical context. Soft-deleting (`is_archived = TRUE`) and logging changes in `master.pipe_spec_audit` preserves historical batches, sales orders, and purchase orders while allowing safe regeneration.

## How

- `previewMappingDelete` computes the new SDR (using optional `designFactorC` or `sdr` overrides) and lists all affected `FG` items with their current vs. new wall thickness and weight from `master.pipe_size_chart` / `computePipeSizeSpec`.
- `deleteAndRegenerateMapping` runs inside `withTransaction` to archive the old mapping, optionally insert the new active mapping, record the migration, and write an audit row to `master.pipe_spec_audit`.

## Test plan

**Automated tests:**
- [x] `npm run build` (`tsc` + migration copy): passed with 0 errors.

**Manual checks (local):**
- [x] Verified `preview-delete` and `delete-regenerate` endpoints from the Pipe Spec Mapping UI.
