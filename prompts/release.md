# Prompt: Release

## When to use
Use this when preparing production deployment.

## Copy-paste prompt
```text
Prepare this change for release.

Release Scope:
- [feature/fix]

Environment:
- [dev/staging/prod]

Required Checks:
- [test command]
- [build command]
- [smoke command]

Rollout Plan:
- [step-by-step deploy]

Rollback Plan:
- [how to revert safely]

Post-release checks:
- [health checks]
- [metrics/log checks]

Deliverables:
- Release checklist status
- Risks and mitigations
- Go/No-Go recommendation
```
