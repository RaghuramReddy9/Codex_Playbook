# Deploy and Cloud Workflow With Codex

Use this for production deploy planning and execution.

## Pre-deploy checks
- Confirm release scope.
- Confirm validation commands pass.
- Confirm configuration changes (env vars, secrets, ports).
- Confirm rollback plan.

## Deployment flow
1. Ask Codex to inspect deploy configs (`Dockerfile`, `Tiltfile`, manifests, CI config).
2. Generate rollout steps with health checks.
3. Run deployment.
4. Run smoke checks.
5. Monitor metrics/logs/errors.

## Rollback flow
- Trigger rollback if health checks fail or error rate spikes.
- Confirm system stability after rollback.
- Record incident notes.

## Cloud checks by area
- Compute/runtime: image tags, replicas, readiness/liveness.
- Networking: service endpoints, ingress, timeouts.
- Security: secret references, least-privilege permissions.
- Observability: logs, metrics, alert rules.

## Prompt suggestions
- Release: `prompts/release.md`
- Deploy/Cloud: `prompts/deploy-cloud.md`
- Review: `prompts/review.md`
