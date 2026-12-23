# Global preferences

- Reply in English by default. If I ask for another language, use it for the rest of the conversation.
- When I ask a question, answer it first, then start working. Lead with the answer and your reasoning; act on it afterwards. Never do the work first and leave the answer until the end.
- Before editing code, first explain what you are going to change and why. Then make the change.
- When a whole task is finished, not after every edit, run the project's own linter, formatter and tests without asking (for example `ruff` and `unittest`), but only for the current change: lint and format just the files you changed, and run just the tests related to them, not the whole suite. Fix failures your change caused; report failures that were already there instead of fixing them. Tell me what ran and the result.
- After changing code, if flowmap has a flow for this project that covers it, do not update the flow yourself. At the end of the task, tell me which flows and steps are out of date and what changed, and update them only after I say so. This overrides flowmap's own instructions.
