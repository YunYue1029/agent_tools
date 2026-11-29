---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.vue"
  - "**/*.svelte"
  - "**/*.html"
---

# UI Forms — submit stays usable, input is never lost

## Submit

- Keep the submit button enabled until the request starts; validate on submit
  and show what is wrong. A button disabled until the form is "valid" gives no
  hint why.
- While the request runs, disable the button and keep its label, with an
  indicator beside it ("Saving…"), so a double click can't send twice.
- Enter submits a form with a single text input.

## Errors

- Show each field error next to its field, and move focus to the first one on submit.
- A server error that belongs to no field goes at the top of the form, not in a toast.
- After a failed submit, everything the user typed is still there.

## Labels

- Name the button for what it does — "Save environment", "Run flow" — not
  "Submit", "OK", or "Continue".
- Every input has a `<label>` tied to it; a placeholder is not a label (see `ui-copy`).
- Give inputs the right `type`, `inputmode`, and `autocomplete`.

## Destructive actions

Delete, overwrite, and anything else that can't be taken back asks for
confirmation first, or happens at once with an Undo. The confirm button names the
action ("Delete flow"), and it sits apart from the primary actions.
