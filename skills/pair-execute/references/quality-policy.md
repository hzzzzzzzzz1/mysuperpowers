# Quality Policy

Use this file to choose the right validation style for the current change.

## Principle

Always perform a falsifiable check.
Do not enforce one testing style for every task.

## Strategy Matrix

### New behavior or bug fix

- Prefer a failing test first when the behavior boundary is clear and the test is cheap.
- After the fix, run the targeted test and one nearby regression check when practical.

### Refactor, rename, extraction, or file moves

- Prefer protection-first validation.
- Use existing tests, snapshots, type checks, builds, or narrow regression checks before and after the change.
- Do not force fake TDD when the work is structural rather than behavioral.

### Exploratory or spike work

- Use probes to learn quickly.
- Treat spike code as disposable until the approach is proven.
- Before closure, replace guesswork with a real verification step.

### Tiny UI, content, config, or one-line fixes

- Use the smallest check that can still prove the change.
- State clearly if verification is manual rather than automated.

## Rules

- Match verification strength to risk, not ideology.
- Prefer targeted checks over expensive blanket suites when the risk is local.
- If strong automated checks are unavailable, use the best available surrogate and say so.
