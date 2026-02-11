# Prompt: Refactor

## When to use
Use this to improve structure without changing behavior.

## Copy-paste prompt
```text
Refactor this code without changing user-facing behavior.

Scope:
- [files/modules]

Goals:
- [improve readability]
- [reduce duplication]
- [improve maintainability]

Non-Goals:
- [no feature changes]

Safety Requirements:
- Keep public interfaces stable.
- Preserve existing tests.

Validation:
- [tests/lint/build]

Deliverables:
- Refactor summary
- Before/after reasoning
- Risk notes
```
