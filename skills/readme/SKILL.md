---
name: readme
description: Write or update a project's README so it stays a short entry point — what it is, how to run it, one example, where the details live — under 150 lines. Use when creating a README, editing one, when a change touches install, run, or usage, or when the user says a README is too long.
---

# README

A README is the entry point, not the manual. It gets a reader from "what is this" to
"it runs on my machine", then points them at everything else. The details exist; they
live somewhere else.

## What it answers

In this order, and nothing more:

1. **What it is** — one or two sentences: what it does and for whom. No history, no motivation essay.
2. **How to install and run it** — prerequisites (runtime and version), then the commands, in code blocks that work when pasted.
3. **One minimal example** — the smallest real use: a command and its output, a request and its response, a few lines of code.
4. **Where to go next** — one line per link: `docs/<topic>.md`, `.env.example`, `--help`, the API schema, `CONTRIBUTING.md`.

A section for something the reader needs before step 2 can work — a required
service, a security warning about exposing it — is fine. Keep it a few lines.

## What stays out

Each of these goes in the place named, and the README links to it at most once:

| Out of the README | Put it in |
| --- | --- |
| Every endpoint, flag, option, or env var | The API schema, `--help`, `.env.example`, `docs/` |
| Internal architecture, module-by-module notes | `docs/architecture.md`, or the [architecture](../architecture/SKILL.md) skill's output |
| A directory tree with a line per file | Nowhere — the file tree already shows it |
| A feature list that restates what the UI or `--help` shows | Nowhere |
| Changelog, release notes | `CHANGELOG.md`, the releases page |
| Rare troubleshooting, edge cases, design decisions | `docs/`, or code comments next to the code they explain |
| Several alternative setups explained in full | The recommended one in the README; the rest in `docs/` |

No empty headings — "Introduction", "Overview", "About" — and no badge wall.

## Size

- **The whole file stays under 150 lines.** If it's over, move sections out before adding anything.
- **A section past ~15 lines moves** to `docs/<topic>.md`, leaving a one-line link behind.
- **Commands and examples over prose.** If a block of text explains what a command does, show the command and its output instead.

## Updating it

Change the README only when install, run, or basic usage changed — a new
prerequisite, a renamed command, a different first step. A new feature does not get
its own README section; it gets a doc, a `--help` line, or nothing.

Before adding a line, check whether it answers one of the four questions above. If
it doesn't, it belongs somewhere else.

## Language

Write in the project's language: the existing README, else the repo's recent commit
messages, else the language the user is writing to you in. Commands, paths, and
identifiers stay as they are.

## Not this skill

Directory READMEs that the [architecture](../architecture/SKILL.md) skill writes
follow that skill's own template.
