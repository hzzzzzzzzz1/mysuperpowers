# Root Cause Loop

Use this loop when the right fix is not obvious.

1. State the symptom in concrete terms.
2. State the expected behavior.
3. Reproduce the issue or capture the strongest available evidence.
4. List the leading hypotheses.
5. Choose the smallest probe that distinguishes between them.
6. Run the probe and update the hypothesis ranking.
7. Repeat until one cause remains.
8. State the root cause in one plain sentence before changing code.

## Rules

- Prefer probes that falsify a theory quickly.
- Do not jump from symptom to rewrite.
- Do not treat correlation as root cause without evidence.
