---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.vue"
  - "**/*.svelte"
  - "**/*.html"
---

# UI Copy — explanations go in a tooltip, not on the screen

The screen shows labels, data, and actions. Anything that explains them — what a
field means, why a setting exists, how a feature works — goes in a tooltip that
appears on hover or focus, never as visible text.

## Don't render a description under a label

```
Discord   [ Disabled ]
Connect Hermes to Discord DMs, channels, and threads.   ← don't write this
```

Don't use any of the elements that produce it:

- **Component slots and props** — `FormDescription`, `FieldDescription`, `CardDescription`, `DialogDescription` (shadcn); `helperText`, `FormHelperText`, `ListItemText secondary` (MUI); the `description` prop (Mantine, settings-row components); `<Description>` (Headless UI); `<Text slot="description">` (React Aria); `extra` on `Form.Item` (Ant Design); `FormHelperText` / `Field.HelperText` (Chakra).
- **Hand-written** — a muted `<p>` or `<span>` under a label or heading: `text-sm text-muted-foreground`, `.description`, `.subtitle`, `.hint`, `.help-text`, `.caption`.
- **Intro paragraphs** under a page, section, card, or modal title.

Radix `Dialog` warns when `DialogDescription` is missing — pass `aria-describedby={undefined}` to `DialogContent` instead of writing one.

## Don't move the explanation somewhere else on the screen

The same text is just as noisy in another spot. Don't write:

- **Tip boxes** — a callout, alert, or banner whose content is advice ("💡 Tip: …", "Note: …") rather than a state the user has to act on.
- **Sentence placeholders** — a placeholder shows the format (`name@example.com`, `https://…`), not instructions ("Enter the URL your webhook should call").
- **Empty-state essays** — an empty state is one short line and the action that fills it: "No flows yet" + `[New flow]`.
- **Text beside a button** explaining what it does — the button's label says it.
- **Footnotes** under a form or table.

## Where the explanation goes

First try to make it unnecessary: if a control can't be understood from its
label, rename the label. If it still needs explaining, put the text in a tooltip:

```tsx
<label>
  Retry count
  <Tooltip content="Failed steps are re-sent this many times before the flow stops.">
    <button type="button" aria-label="About retry count"><InfoIcon /></button>
  </Tooltip>
</label>
```

- Use the project's existing tooltip component. Without one, use the UI
  library's (`Tooltip` in Radix, shadcn, MUI, Mantine, Chakra, Ant Design);
  with no library, build one small shared component instead of scattering ad-hoc ones.
- Attach it to a small info icon beside the label, or to an icon-only button
  itself (its tooltip is its name).
- The trigger must be focusable (a `<button type="button">`), so keyboard users
  reach it, and the tooltip must open on focus as well as hover.
- Don't rely on the native `title` attribute: it never shows on focus or touch,
  and has a delay you can't control.
- Keep it to one or two sentences. Content that needs links, steps, or more than
  that belongs in a docs page or a popover the user opens deliberately.

## What may stay on the screen

Text that changes with the data: a validation error (`FormMessage`), or the
current status — "Last synced 2 min ago", "3 steps skipped".
