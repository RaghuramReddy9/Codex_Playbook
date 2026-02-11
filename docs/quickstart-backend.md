# Quickstart: Backend Project

Use this for APIs, services, microservices, and data backends.

## Start
1. Copy `.codex`, `prompts`, and `docs` into the backend repo.
2. Run bootstrap prompt.
3. Set `project_type` to `backend` in state file.

## First prompt example
```text
Task: Fix timeout handling in order service.
In Scope Files:
- services/order/handler.go
- services/order/client.go
Constraints:
- Keep API response schema unchanged.
Acceptance Criteria:
- Timeout returns controlled error code.
- No panic on upstream delay.
Validation:
- go test ./...
- golangci-lint run
```

## Production notes
- Always include backward compatibility constraints.
- Require observability checks (logs/metrics/traces).
- For Kubernetes/Tilt flows:
  - Ask Codex to inspect `Tiltfile` and deployment YAML.
  - Run local integration checks before merge.
  - Record rollback steps in release prompt.
