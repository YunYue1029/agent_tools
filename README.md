# agent_tools

Tooling for AI coding agents: a collection of [Claude Code skills](skills/)
for software-development workflows, plus [rules](rules/) for conventions that
should apply without being asked for.

## Skills

Each skill in [`skills/`](skills/) is a directory with a `SKILL.md`, plus any
supporting files it links to. A skill's body loads only when you invoke it with
`/name` or Claude judges it relevant.

They are meant to be used together — `grilling` is the shared discussion
discipline and `codebase-design` the shared vocabulary, and the larger
skills delegate into both.

| Skill | What it does |
| --- | --- |
| [`grilling`](skills/grilling/SKILL.md) | Relentless one-question-at-a-time interview to stress-test an idea |
| [`planning`](skills/planning/SKILL.md) | Grill a vague goal into ordered steps, then write the plan to `z/` |
| [`codebase-design`](skills/codebase-design/SKILL.md) | Deep-module vocabulary: module, interface, depth, seam, adapter |
| [`architecture`](skills/architecture/SKILL.md) | Map the code's main flows as chains of steps, then expand each step into its own file |
| [`improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md) | Scan for deepening opportunities, report them visually, then grill |
| [`code-review`](skills/code-review/SKILL.md) | Two-axis review — Standards and Spec — in parallel sub-agents |
| [`blast-radius`](skills/blast-radius/SKILL.md) | What a change breaks outside its diff, with the one safety fact proven by running code |
| [`correct`](skills/correct/SKILL.md) | Turn mistakes agents keep repeating into architecture, types, lints, or tests |
| [`tdd`](skills/tdd/SKILL.md) | The red-green loop, and what makes a test worth keeping |
| [`testing`](skills/testing/SKILL.md) | Unit, testing-tool endpoint, and testing-tool flow tests for a feature, run until green |
| [`diagnosing-bugs`](skills/diagnosing-bugs/SKILL.md) | Six-phase loop for hard bugs; build the feedback loop first |
| [`explain`](skills/explain/SKILL.md) | Explain project code, or a general technical concept |
| [`interrogate`](skills/interrogate/SKILL.md) | Quiz you on your own diff — where a secret really lives, what the defaults are — so you understand what you changed |
| [`readme`](skills/readme/SKILL.md) | Keep a README a short entry point — what, install, one example, links — under 150 lines |
| [`pr-description`](skills/pr-description/SKILL.md) | Reviewer-friendly PR description from the branch diff |
| [`origin-sync`](skills/origin-sync/SKILL.md) | Rebase onto `origin/main` and force-push back safely |

## Principles

Principles sit between skills and rules. Like rules, you never invoke them — but
they are triggered by a **situation** ("about to declare done", "about to add a
layer"), not by a file path, so they ship as skills marked `user-invocable: false`:
hidden from the `/` menu, loaded when Claude judges the situation matches.

| Principle | Applies when |
| --- | --- |
| [`principle-prove-it-works`](skills/principle-prove-it-works/SKILL.md) | Before declaring done — verify the real artifact, not a proxy |
| [`principle-subtract-before-you-add`](skills/principle-subtract-before-you-add/SKILL.md) | Adding, refactoring, or sizing a diff — remove first, then build small |
| [`principle-encode-lessons-in-structure`](skills/principle-encode-lessons-in-structure/SKILL.md) | Writing the same instruction twice — make it a check instead |
| [`principle-model-the-domain`](skills/principle-model-the-domain/SKILL.md) | Writing stateful or branchy logic — encode the domain in a structure |
| [`principle-guard-the-edges`](skills/principle-guard-the-edges/SKILL.md) | Wiring validation or adapters — guard where data enters, trust types inside |

They install with the skills — the `ln -sfn` command below picks them up.

## Rules

Rules in [`rules/`](rules/) are conventions rather than procedures — you would never
think to invoke them by name, they should simply hold while the relevant code is being
written. Each is a markdown file whose `paths` frontmatter scopes it, so it enters
context only when Claude opens a matching file.

| Rule | Applies to |
| --- | --- |
| [`coding-style`](rules/coding-style.md) | Backend entry points — the chain is the function, nodes hold the detail |
| [`api-errors`](rules/api-errors.md) | Endpoints — use the project's error handling; otherwise one error shape and a fixed status-code map |
| [`data-access`](rules/data-access.md) | Database code — transactions, no N+1, parameterized queries, append-only migrations |
| [`api-security`](rules/api-security.md) | Endpoints and config — per-record authorization, secrets from config, nothing sensitive in logs |
| [`external-calls`](rules/external-calls.md) | Service clients — timeouts, safe retries, responses parsed at the edge |
| [`ui-copy`](rules/ui-copy.md) | Frontend components — explanations go in a tooltip, not on the screen |
| [`ui-states`](rules/ui-states.md) | Frontend components — loading, refreshing, empty, filtered-empty, and error all rendered |
| [`ui-forms`](rules/ui-forms.md) | Frontend components — submit stays usable, errors sit by their field, input is never lost |
| [`ui-components`](rules/ui-components.md) | Frontend components — reuse the project's components and tokens, keep them keyboard-operable |

Tune each rule's `paths` globs to the layout of the project you drop it into; a glob
that matches nothing means the rule never loads.

## Installing

Clone this repo, then symlink its files into `~/.claude/`, so edits here take effect
in every project. Run these from the repo root:

```bash
mkdir -p ~/.claude/skills ~/.claude/rules
ln -sfn "$PWD/skills"/* ~/.claude/skills/
ln -sfn "$PWD/rules"/* ~/.claude/rules/
ln -s "$PWD/global/CLAUDE.md" ~/.claude/CLAUDE.md
```

[`global/CLAUDE.md`](global/CLAUDE.md) holds the preferences that apply everywhere. The
last command stops if `~/.claude/CLAUDE.md` already exists: merge what you want to keep
into this one, move the old file away, and run it again.

To use a rule in one project only, copy it to that project's `.claude/rules/` instead.

### MCP servers

The skills and preferences use two local servers. Start each from its own repo, then
register it once for all projects:

| Server | Used for | Start it |
| --- | --- | --- |
| [testing-tool](https://github.com/YunYue1029/testing-tool) | Endpoint and flow tests in the `testing` skill | `npm run install:all`, then `npm run dev` |
| [flowmap](https://github.com/YunYue1029/flowmap) | Flowcharts of a project's features | `docker compose up -d --build` |

```bash
claude mcp add --transport http --scope user testing-tool http://localhost:8765/mcp
claude mcp add --transport http --scope user flowmap http://localhost:7630/mcp
```

### Updating

Run `git pull`. Linked files update by themselves; repeat the two `ln -sfn` commands
when a skill or rule was added. Pull flowmap and testing-tool in their own repos.

## Language

The skills and rules are written in English, and answer in English unless asked otherwise.
Artifacts that belong to a project — such as the PR description `pr-description` writes — follow
that project's language instead, so one install works across repos with different conventions.
