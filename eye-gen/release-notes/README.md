# EyeGen release notes

Two kinds of notes. Daily notes are for the team. Client notes are built from the daily notes for a date range.

```
release-notes/
  daily/YYYY-MM-DD-notes.md                <- one per day, shared by all developers
  client/vX.Y_YYYY-MM-DD_to_YYYY-MM-DD.md  <- one per client release
```

## Daily notes

Template: [`TEMPLATE-RELEASE-DAILY.md`](../../templates/TEMPLATE-RELEASE-DAILY.md)

1. When a change is finished (or you stop with part of it done), run `git pull` in `dev-docs`.
2. Open today's file in `daily/`. If it is not there, create it from the template.
3. Add your entry at the bottom. One entry per change. Unrelated changes get separate entries.
4. Commit and push straight away, so the next developer builds on your entry.

If git still reports a conflict in the daily file, keep both entries, one after the other, and check that each still has all its lines.

Use the date you write the entry, even if the work started earlier. This way a late entry never falls inside a period that was already sent to the client.

### Types

| Type | Use it for | Goes to client |
|---|---|---|
| NEW | A new page, feature, report or module | Yes |
| CHANGE | A flow, business rule or permission now works differently | Yes, if users will notice |
| ENHANCEMENT | An existing feature got better, same flow | Only if users will notice |
| FIX | Something broken now works as it should | No |

The `Client` line decides what goes to the client. If an entry has no `Client` line, it stays internal.

### Rules

- `Done` means the code is complete. It does not mean tested or live. Write `Tested: Yes` only for a check you ran, and say how.
- Database changes and new rights always go on the `Setup` line.
- Deeper technical detail stays in the PR doc. Link it on the `Ref` line, do not repeat it.
- If a later change replaces an earlier one, add a new entry. Do not rewrite history.

### Example

```markdown
## NEW - Sales: Direct invoice

- **By:** <name> | **Status:** Partial | **Tested:** Yes, API script on a local database copy
- **What:** An invoice can be raised without picking and packing for urgent cases. Stock leaves on approval.
- **Affects:** Sales orders, quotations, pick lists, stock
- **Setup:** Migration 121, run the admin seed, give `SALES.INVOICE.DIRECT` and `SALES.INVOICE.EXCEPTION_APPROVE` to roles
- **Pending:** Bill in Advance is not built. Sales reports do not show the mode yet.
- **Ref:** tasks/feat-dec-improvements/PR-backend-direct-invoice.md
- **Client:** You can now raise an invoice directly for urgent orders, with approval.
```

## Client notes

Template: [`TEMPLATE-RELEASE-CLIENT.md`](../../templates/TEMPLATE-RELEASE-CLIENT.md)

1. Pick the from date and to date (both included). Start the day after the last client release ended.
2. Take every entry in that range that has a `Client` line.
3. Check each one is live for the client. Leave out what is not, and add a new daily entry for it on the day it goes live so it is picked up next time. For a `Partial` entry, include only the part that works.
4. Merge entries about the same feature and describe how it works at the end of the period.
5. Put NEW under "New features", CHANGE under "Changes to how things work" and ENHANCEMENT under "Improvements". Turn `Setup` items the client must act on into "What you need to do".
6. No bug fixes, file names, developer names or technical terms. Remove empty sections.
7. Give it the next version number and save it in `client/`.
