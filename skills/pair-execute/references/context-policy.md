# Context Policy

Use this file when execution starts feeling heavier than the task itself.

## Core Rules

- Keep only the current task and the minimum supporting context in focus.
- Read only the files needed for the current unit of work.
- Prefer short status notes over long restatements of the whole plan.
- Prefer one source of truth for each artifact:
  - `brief` answers what and why
  - `plan` answers how
  - execution notes answer what is happening now

## Mode Rules

- `quick`: keep everything in the conversation unless the user explicitly asks for a file.
- `standard`: write durable artifacts only if the work spans multiple turns or would benefit from handoff safety.
- `deep`: keep durable artifacts, but summarize them before each milestone instead of reloading the full text blindly.

## Anti-Bloat Rules

- Do not generate large specs when a compact brief is enough.
- Do not duplicate the plan in chat if the plan already exists on disk.
- Do not reread large documents unless the current step depends on them.
- Replace stale summaries instead of appending endless status prose.
