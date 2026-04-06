---
name: pair-brainstorm
description: Align scope fast, mostly with yes/no questions, then approve a brief.
---

# Pair Brainstorm

## Goal

Align before non-trivial implementation.
Produce the smallest useful `brief`.

## Hard Gate

Do not start implementation before the brief is approved.

## Workflow

1. Inspect only enough existing context to ask intelligent questions.
2. Ask only the missing questions.
3. Prefer yes/no questions when they can narrow scope, constraints, risk, or validation.
4. Ask 2-4 tightly related questions in one turn when that reduces pointless back-and-forth.
5. Use a short open question only when yes/no cannot express the boundary that matters.
6. Stop as soon as the core boundary is clear.
7. Synthesize a compact brief.
8. Ask for approval or correction.
9. Hand off to `pair-plan`.

## Brief Structure

Keep it short and easy to re-read:

- `problem`
- `goal`
- `non-goals`
- `constraints`
- `chosen approach`
- `success checks`

## Persistence Rules

- `quick`: keep the brief in the conversation unless the user asks for a file.
- `standard`: keep it inline unless the work spans multiple turns, handoffs, or checkpoints.
- `deep`: persist the brief by default.

Default durable path:
`docs/workflow/briefs/YYYY-MM-DD-<topic>.md`

## Rules

- For `standard`, default to one clarification round; use a second only if the first changed the shape of the work.
- If the remaining ambiguity is small, state the assumption in the brief and ask for approve/correct instead of asking more questions.
- Reserve extended option analysis for `deep` work.
- Cap clarification to 1-2 rounds unless new ambiguity appears.
- Do not create a long spec unless the user explicitly wants one.
- Do not compare options unless there is a real decision.
- If the request is already clear enough for `quick`, use a micro-brief and move on.
