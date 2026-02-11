# Prompt: Deploy and Cloud

## When to use
Use this before or during deployment to cloud/Kubernetes/Tilt environments.

## Copy-paste prompt
```text
Prepare and review deployment for this change.

Scope:
- Change: [feature/fix]
- Environment: [dev/staging/prod]
- Deploy stack: [k8s/ecs/vm/other]

Inspect files:
- [Tiltfile/Dockerfile/manifests/CI config]

Deliver:
1) Pre-deploy checklist
2) Rollout plan
3) Rollback plan
4) Post-deploy health checks
5) Top deployment risks

Validation commands:
- [command]
- [command]
```
