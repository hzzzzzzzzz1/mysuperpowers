# Review Policy

Use this file to decide how much review the current task needs.

## Review Intensity

### Quick

- Inline self-review is enough unless the user asks for more.

### Standard

- Inline closure is enough for most tasks.
- Add a light gate only for shared contracts, risky changes, or when the user asks.

### Deep

- Require a formal gate unless the user explicitly waives it.
- Review in two passes when useful:
  - plan compliance
  - code and regression risk

## Rules

- Use review as a risk gate, not a ritual.
- If review finds a real issue, return to execution or debug-verify.
- Do not inflate a tiny task into a formal review ceremony without a risk-based reason.
