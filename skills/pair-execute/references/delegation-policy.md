# Delegation Policy

Default stance: do not delegate.

## Delegate Only When

- The user explicitly asked for it, or there are at least two clearly independent chunks.
- The task boundary is clear.
- The write scope is disjoint or safely isolated.
- The output can be reviewed independently.
- The result is not needed for the next local decision immediately.

## Keep Local When Any Are True

- The task is small enough to finish directly.
- The task is tightly coupled to ongoing edits.
- The task is ambiguous or exploratory.
- The task is debugging with no confirmed root cause.
- The next local decision depends on the result immediately.

## Parallelism Rules

- Prefer one local worker over a slow coordination layer.
- Prefer a small number of meaningful parallel tasks over many tiny ones.
- Delegate execution, not architecture.
- Assign clear ownership, expected output, and verification target.
- Do not spawn agents just to look systematic.
