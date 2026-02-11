# Troubleshooting Guide

## Fast Path If You Are Stuck
1. Open [`docs/when-stuck.md`](when-stuck.md).
2. Use [`prompts/stuck.md`](../prompts/stuck.md).
3. Run one scoped cycle: prompt -> change -> validate -> checkpoint.

## 1) Codex gives broad or vague output
Cause:
- Prompt too open-ended.

Fix:
- Use scoped prompt with in-scope files and acceptance criteria.

## 2) Codex forgets previous session context
Cause:
- State files were not loaded or updated.

Fix:
- Run bootstrap prompt and verify state file freshness.

## 3) Too many unrelated edits
Cause:
- Scope not constrained.

Fix:
- Add out-of-scope section and explicit file limits.

## 4) Release confidence is low
Cause:
- Validation incomplete.

Fix:
- Require test/lint/build output and release checklist.

## 5) Multi-agent conflicts
Cause:
- No clear ownership/handoff.

Fix:
- Assign component owners and enforce handoff template.

## 6) Tilt deploy issues
Cause:
- Mismatch between local config, manifests, and Tiltfile.

Fix:
1. Ask Codex to review `Tiltfile` and deployment manifests together.
2. Verify image tags, env vars, ports, and health probes.
3. Re-run with explicit rollout/rollback notes.

## 7) You are blocked after multiple attempts
Cause:
- Problem statement or scope is still unclear.

Fix:
1. Switch to [`prompts/stuck.md`](../prompts/stuck.md).
2. If two attempts fail, switch to multi-agent flow in [`docs/team-workflow.md`](team-workflow.md).
