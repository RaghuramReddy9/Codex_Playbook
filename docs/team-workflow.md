# Team Workflow (Single-Agent + Multi-Agent)

## Single-Agent Workflow (default)
Best for small to medium tasks.

1. Bootstrap context.
2. Execute one scoped request.
3. Validate changes.
4. Checkpoint state files.

## Multi-Agent Workflow (for larger work)
Use role-based handoffs.

1. `Planner`
- Writes scope, acceptance criteria, risks.
- Splits work into tasks.

2. `Implementer`
- Executes one task with constraints.
- Reports validation evidence.

3. `Reviewer`
- Focuses on bugs, regressions, test gaps.
- Approves or returns for revision.

4. `Release`
- Runs release checklist.
- Confirms rollout and rollback plan.

Detailed runbook:
- `docs/multiagent-playbook.md`
- `.codex/multiagent.md`

## Ownership model
- Assign owner per component or folder.
- Avoid overlapping edits in same files.
- Use handoff template every role change.

## CI/CD integration
- Add project commands in prompts (`test`, `lint`, `build`, `deploy`).
- Require green checks before release stage.

## MCP and Skills in Team Workflow
- Use MCP for trusted context (schemas, docs, metadata) when available.
- Use skills for repeated workflows to keep quality consistent.
- Validate all outputs before merge or deploy.

## Tilt deployment flow with Codex
1. Ask Codex to read `Tiltfile` + Kubernetes manifests.
2. Request change with rollout/rollback criteria.
3. Run local checks before `tilt up`.
4. Validate service health and logs.
5. Record deploy decision in `DECISIONS.md` and `SESSION_LOG.md`.
