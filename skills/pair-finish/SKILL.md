---
name: pair-finish
description: Close work cleanly with only the checks that matter.
---

# Pair Finish

## Goal

Finish with a clean state and a clear next decision.

## Checklist

- Confirm relevant verification ran.
- Confirm the brief and plan state is updated.
- Summarize the user-visible outcome.
- List residual risks or follow-ups.
- Decide whether to keep, merge, or discard.
- Clean temporary artifacts only when safe.

## Review Rules

- `quick`: finish inline in the normal response.
- `standard`: inline closure is fine unless risk or the user asks for a review gate.
- `deep`: require a formal gate unless the user explicitly waives it.

## Rules

- Do not claim full test coverage if only targeted checks ran.
- Surface branch or worktree status only when it matters.
- If verification is incomplete, stop and say exactly what remains.
