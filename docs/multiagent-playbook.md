# Multi-Agent Playbook

This is the practical runbook for multi-agent execution.

## When to use
Use multi-agent flow when task is:
- high risk,
- cross-module,
- release-critical,
- blocked after two single-agent attempts.

## Roles
- Planner
- Implementer
- Reviewer
- Release

## Step-by-step
1. Planner Step
- Define scope and non-goals.
- Define acceptance criteria.
- Define validation plan.
- Define rollback plan.

2. Implementer Step
- Execute one scoped task.
- Keep changes minimal.
- Run validation commands.
- Prepare handoff summary.

3. Reviewer Step
- Check bugs/regressions/test gaps.
- Verify acceptance criteria.
- Approve or request revisions.

4. Release Step
- Run release checklist.
- Verify rollout/rollback readiness.
- Record final go/no-go note.

## Handoff format
Use `.codex/templates/handoff.template.md` after each role handoff.

## Minimum evidence per stage
- Files changed
- Commands run
- Validation results
- Open risks
- Next owner

## Example role prompts
Planner prompt:
```text
Act as Planner. Create implementation plan with acceptance criteria, risks, and rollback steps.
```

Implementer prompt:
```text
Act as Implementer. Execute only Planner scope. Run validation and provide evidence.
```

Reviewer prompt:
```text
Act as Reviewer. List findings by severity with file references and test gaps.
```

Release prompt:
```text
Act as Release. Confirm rollout and rollback checklist and provide go/no-go recommendation.
```
