# Prompt: Bug Fix

## When to use
Use this when something is broken and you need a safe, scoped fix.

## Copy-paste prompt
```text
Fix this bug with minimal change.

Bug Summary:
[describe bug]

Reproduction:
1) [step]
2) [step]
3) [step]

Scope:
- Edit only: [files]
- Do not change: [areas]

Acceptance Criteria:
- [criterion 1]
- [criterion 2]

Validation:
- Run: [command]
- Report exact result.

At the end:
- Explain root cause.
- Explain fix.
- List residual risks.
```

## Good example
- "Fix null crash in `api/user.ts` when `email` is missing."

## Weak example
- "Please improve code and fix stuff."
