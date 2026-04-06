---
name: pair-debug-verify
description: Diagnose bugs, uncertain fixes, regressions, or suspicious behavior using evidence, root-cause tracing, and explicit verification. Use whenever the correct change is not obvious or a claimed fix needs to be proven.
---

# Pair Debug Verify

## Goal

Explain the failure, change the real cause, and prove the issue is resolved.

## Hard Rules

- Do not make guess fixes.
- Do not combine multiple unrelated fixes in one attempt.
- Do not declare success without evidence.

## Workflow

1. Define the symptom and expected behavior.
2. Reproduce it or capture the strongest available evidence.
3. Read `references/root-cause-loop.md`.
4. Design the smallest discriminating probe.
5. Identify the root cause and state it plainly.
6. Implement the narrowest fix that addresses that cause.
7. Read `references/verification-checklist.md`.
8. Verify symptom resolution and regression coverage.

## When Reproduction Is Missing

- State the evidence gap.
- Propose the smallest next probe.
- Avoid speculative patches.
