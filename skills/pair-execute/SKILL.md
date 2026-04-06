---
name: pair-execute
description: Do the next approved task with minimal ceremony.
---

# Pair Execute

## Goal

Execute the smallest meaningful next unit of work.

## Read References Only If Needed

- `references/context-policy.md` when managing scope, documents, or long sessions
- `references/quality-policy.md` when choosing test-first versus protection-first validation
- `references/delegation-policy.md` before any delegation
- `references/review-policy.md` when deciding whether to pause for review

## Workflow

1. If the next task is already clear, start without restating the whole plan.
2. Load only the files needed for the current unit.
3. Make the minimal coherent change.
4. Run the smallest falsifiable check.
5. Update the plan state only when something changed.

## Speed Rules

- Default to inline, single-threaded execution.
- Delegation is off unless the user asks for it or the gain is clearly worth the coordination cost.
- Do not stop for ceremony between every small step.
- Batch adjacent low-risk edits into one verified unit instead of many micro-cycles.
- Keep working until a blocker, a real decision point, or a verified completion point appears.
- Do not narrate phase transitions unless the user asks or the process changed materially.
- `deep`: execute by milestone and pause only at explicit gates.

## Rules

- Do not reopen brainstorming unless requirements changed materially.
- Minor local assumptions can be stated inline during execution; reopen planning only if scope, architecture, or sequencing changed.
- Do not widen scope because related cleanup would be nice.
- Do not apply TDD mechanically; use the quality policy.
- Do not delegate tightly coupled refactors, unclear debugging, or tasks on the critical path.
- Prefer one validated task over many half-done tasks.
