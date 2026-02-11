# Multi-Agent Workflow

Use this when work is too large for one clean session.

## Roles
- `Planner`: defines scope, acceptance criteria, risk, rollout.
- `Implementer`: executes scoped changes.
- `Reviewer`: checks correctness, regressions, and test gaps.
- `Release`: prepares deployment and rollback steps.

## Standard Flow
1. Planner creates spec and task split.
2. Implementer executes one task at a time.
3. Reviewer validates behavior and quality.
4. Release prepares deployment notes and release checklist.

## Handoff Rules
- Each role updates `.codex/state/HANDOFF.md`.
- Include exact files changed.
- Include commands run and results.
- Include unresolved risks and owner.

## Conflict Rules
- One owner per file area during active work.
- If conflict appears, Planner resolves scope.
- Never merge without Reviewer sign-off on critical paths.

## Production Notes
- For high-risk changes, require explicit rollback steps.
- For infra/deploy changes (including Tilt), require release dry-run notes.
