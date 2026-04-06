---
name: pair-improve-skill
description: Improve this workflow framework without adding bloat.
---

# Pair Improve Skill

## Goal

Improve the framework with minimal added complexity.

## Workflow

1. Start from a real failure, friction point, or transcript snippet.
2. Classify the problem as routing, artifact sprawl, execution drag, verification gap, review burden, or trigger confusion.
3. Prefer the smallest structural change that fixes the issue.
4. Prefer shorter `SKILL.md` bodies and more precise descriptions over extra framework prose.
5. Prefer references over new first-class skills unless a new trigger surface is genuinely needed.
6. Validate that the change improves `quick`, `standard`, and `deep` behavior, not just one edge case.
7. Update one skill or one policy at a time when possible.
8. Prefer human-facing docs in Chinese when they mainly serve the user; keep model-facing instructions short.
9. Optimize for fewer unnecessary large-model turns, not just shorter files.

## Read References As Needed

- `references/design-principles.md`
- `references/evaluation-loop.md`

## Rules

- Do not add a new skill if a description change or reference file is enough.
- Do not copy `superpowers` complexity back into this framework.
- Prefer removing explicit ceremony before adding a new artifact or phase.
- Protect the core invariants: route first, align before non-trivial code, plan before multi-step work, verify before finish.
