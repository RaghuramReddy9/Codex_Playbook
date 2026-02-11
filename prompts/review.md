# Prompt: Review

## When to use
Use this for code review, especially before merge or release.

## Copy-paste prompt
```text
Perform a review focused on risks and regressions.

Review Scope:
- [PR/files]

Priorities:
1) Correctness bugs
2) Behavioral regressions
3) Missing tests
4) Security/performance concerns

Output format:
- Findings by severity (high -> low)
- File references for each finding
- Open questions
- Residual risks

If no critical findings, state that clearly.
```
