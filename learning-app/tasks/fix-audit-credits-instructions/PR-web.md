# 2026-12-10 - forward-user-agent (web)

## Summary

Every request from the browser goes through the web app's own API proxy, so the backend saw the web server as the browser of every user and the audit log could not show the real browser. This PR passes the browser's `User-Agent` on to the backend. It is a three line change, checked by the type check only.

## What changed

| File | Change |
|---|---|
| `src/app/api/[...path]/route.ts` | Forwards the incoming `User-Agent` header to the backend, next to the existing `X-Forwarded-For`. |

## Why

The backend now saves the IP and browser on every audit event. The IP was already passed on. Without this change the browser column would show the server's own agent.

## How

**Header**: if the incoming request has a `User-Agent`, it is copied to the call to the backend. If it has none, nothing is added. No other header or value changed.

## Notes

- The IP saved on the backend still depends on its proxy settings. It has to trust one proxy hop in production.
- Other uncommitted changes in this repository are not part of this work and are not described here.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit`: passes

**Manual checks (local):**
- [ ] Checking the browser value on a real audit event - not done, needs the backend and web app running together
