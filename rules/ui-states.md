---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.vue"
  - "**/*.svelte"
  - "**/*.html"
---

# UI States — every screen that loads data handles every state

A component that fetches or receives a list or record renders all of these, not
only the happy path:

| State | Render |
| --- | --- |
| Loading, first time | A skeleton shaped like the content, or a spinner where there is no shape to mirror |
| Refreshing | The data already on screen, with a small indicator — never blank it and spin again |
| Empty | One short line and the action that fills it: "No flows yet" + `[New flow]` |
| Empty after filtering | Say the filter matched nothing and offer to clear it — not the first-run empty state |
| Error | What failed and a retry; keep any data that was already loaded |

## Put feedback where the action happened

- A failure in one row, card, or field shows on that row, card, or field — not as
  a page-level toast or banner.
- A success that changes something visible is shown by the change itself (the
  row updates, the item appears). Add a toast only when the result is off-screen.
- Don't both redirect and toast for the same success; pick one.

## Don't let the layout jump

A skeleton takes the size of what replaces it, and an indicator that appears or
disappears doesn't shift the content around it.
