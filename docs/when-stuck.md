# When You Are Stuck

If you are stuck in your development journey, use this page first.

This works for:
- frontend,
- backend,
- ML/AI,
- infrastructure,
- fine-tuning and model integration.

## What "stuck" usually means
- You are not sure where to start.
- You tried fixes but the issue keeps returning.
- You cannot find root cause.
- You are unsure what to ask Codex.

## 5-Step Recovery Flow
1. Define the problem in one sentence.
2. Define scope (which files/modules are relevant).
3. Define success criteria (what should be true after fix).
4. Ask Codex using the stuck prompt.
5. Validate with commands and record outcome.

## One-Prompt Stuck Rescue
Use [`prompts/stuck.md`](../prompts/stuck.md).

## Practical examples
### Example A: Frontend bug
- Problem: mobile navbar jumps when opening menu.
- Scope: `Navbar.tsx`, `navbar.css`.
- Success: no layout shift on mobile.

### Example B: Backend timeout
- Problem: API hangs on upstream timeout.
- Scope: service handler + client.
- Success: controlled error response, no panic.

### Example C: ML training issue
- Problem: training crashes on bad dataset rows.
- Scope: data loader + validator.
- Success: fail fast with clear validation error.

## Escalation rule
If two iterations fail:
1. Switch to multi-agent flow in [`docs/team-workflow.md`](team-workflow.md).
2. Use `Planner` to create a tighter spec.
3. Use `Reviewer` to check for hidden regressions.

## Do and Don't
Do:
- keep one task per prompt,
- add acceptance criteria,
- run validation commands,
- checkpoint after each attempt.

Don't:
- ask for broad fixes across unrelated systems,
- skip reproduction steps,
- skip validation.
