---
name: pair-route
description: Route work to quick, standard, or deep.
---

# Pair Route

## Goal

Choose the lightest safe workflow.

## Route

- `quick`: bounded, low-risk, easy rollback, no architecture or migration work
- `standard`: multi-step or moderate risk, but still locally understandable
- `deep`: architecture/API/data/security/performance/migration or long-running work

## Artifact Rules

- `quick`: no file by default
- `standard`: keep `brief` and `plan` inline unless the work spans turns, handoffs, or checkpoints
- `deep`: durable `brief` and `plan` by default

## Budget Rules

- Do not upgrade to `standard` just because more than one file may change.
- Do not upgrade to `deep` just because the user asked for thoroughness.
- If the task can likely be finished in one execution loop with local verification, keep it `quick`.
- If the user is quota-sensitive, bias one level lighter unless risk clearly blocks that.

## Output Rules

- Obvious `quick`: route silently and continue.
- State the route explicitly only when it changes process, artifacts, or review level, or when the user asks.
- If requirements change materially, reroute instead of patching around the old path.

## Rules

- Prefer `quick` when it is safe.
- Do not manufacture a route note for tiny tasks.

## Handoff

- `quick` -> `pair-execute`
- `standard` -> `pair-brainstorm` -> `pair-plan` -> `pair-execute`
- `deep` -> `pair-brainstorm` -> `pair-plan` -> `pair-execute` by milestone
- If the right fix is unclear -> `pair-debug-verify`
- When work is done -> `pair-finish`
