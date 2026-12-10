# 2026-12-10 - party-search-refresh (frontend)

## Summary

On the Party page the search text was cleared when the page was refreshed. This PR keeps the search term across a refresh. It is a one file change.

Only `tsc --noEmit` was run on this repo. The behaviour was not checked live in a browser.

## What changed

| File | Change |
|---|---|
| `src/routes/party.tsx` | The Party search term now survives a page refresh. |

## Why

It came from the Playwright bug report shared on 9-Dec-26 (item 13). It was a small fix, and the rest of that report is backend work (see `PR-backend.md`).

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit`: passes.

**Manual checks (local):**
- [ ] Type a search on the Party page and refresh - not checked live, please check in the browser.
