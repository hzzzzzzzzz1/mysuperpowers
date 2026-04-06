---
name: pair-plan
description: Turn an approved brief into a short executable plan.
---

# Pair Plan

## Goal

Produce one short plan that can drive execution.

## Plan Shape

Include:

- `goal`
- `scope / non-goals`
- `tasks` in priority order
- `dependencies / parallel groups` only when real
- `verification`
- `review gates` only when needed
- `cleanup or rollback notes` only for deep work

## Task Format

For each task, keep one line when possible:

- `id`
- `outcome`
- `files or areas touched`
- `dependencies` if any
- `verification`
- `execution mode`: `serial`, `parallel`, or `inline`

## Granularity Rules

- Target 3-7 tasks unless the user wants more detail.
- Break work into units that can be finished and checked independently.
- Mark parallel work only when the boundary is clean and the gain is real.
- Do not restate the full plan after every task.

## Persistence Rules

- `quick`: use a micro-plan in the conversation if needed.
- `standard`: keep it inline unless the work spans multiple turns, handoffs, or checkpoints.
- `deep`: persist the plan by default.

Default durable path:
`docs/workflow/plans/YYYY-MM-DD-<topic>.md`

## Rules

- Default execution is inline.
- Delegation is off by default.
- `standard` plans should usually fit in one short reply.
- Get user approval before execution only when the plan materially shapes scope or sequencing.
- Do not create a separate approval turn when the plan is obvious from the approved brief.
- If execution invalidates the plan, revise the plan instead of patching around it.
