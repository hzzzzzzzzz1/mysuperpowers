# Evaluation Loop

Use this loop when adjusting the framework.

1. Capture a real example where the framework helped or got in the way.
2. Identify the failing layer:
   - route
   - brainstorm
   - plan
   - execute
   - debug-verify
   - finish
   - shared policy
3. Propose the smallest change that fixes the failure.
4. Check whether the change increases metadata, body length, or trigger ambiguity.
5. Prefer the change only if the gain is larger than the added complexity.
6. Re-test on at least one `quick` and one `standard` scenario.
