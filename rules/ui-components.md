---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.vue"
  - "**/*.svelte"
  - "**/*.html"
---

# UI Components — reuse what exists, and keep it operable

## Use the project's pieces

- Before writing a button, input, dialog, tooltip, or table, look for the one the
  project already has, and use it.
- Style with the project's tokens — its CSS variables, theme, or Tailwind config.
  No raw hex colors, ad-hoc pixel spacings, or one-off font sizes.
- Don't add a new variant (a button style, a badge color, a spacing step) to fit
  one screen. If an existing one truly doesn't fit, say so and ask.
- Use a dialog only for a short confirmation or one isolated edit. A task with
  several decisions gets its own page or panel.

## Keep it operable

- Use the native element for the job: `<button>` for actions, `<a href>` for
  navigation, `<input>` / `<select>` for input — not a clickable `<div>`.
- An icon-only button has an `aria-label`, and a tooltip with the same text
  (see `ui-copy`).
- Every focusable element shows a visible `:focus-visible` style; don't remove
  the outline without replacing it.
- Never carry meaning by color alone: an error, status, or diff also has an
  icon or text.
- A dialog moves focus into itself, keeps it there, and returns it on close —
  use the library's dialog rather than building one.
- Anything done by hover, drag, or right-click also has a click or keyboard path.
