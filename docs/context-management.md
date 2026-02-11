# Context Management and Multi-Session Memory

## Goal
Give Codex enough context to be accurate, but not so much that it gets noisy.

## Practical Rules
- Load high-signal files first (`STATE.json`, `TODO.md`, `DECISIONS.md`).
- Add only relevant code files for the active task.
- Keep prompts task-focused and short.
- Use acceptance criteria in every request.

## Multi-Session Memory Pattern
1. Start with bootstrap prompt.
2. Execute one scoped task.
3. Record decisions and results.
4. End with checkpoint and next action.

## What to store in each state file
- `STATE.json`: current truth (machine-readable).
- `TODO.md`: prioritized work queue.
- `DECISIONS.md`: why decisions were made.
- `SESSION_LOG.md`: what happened this session.
- `HANDOFF.md`: what next person/agent needs.

## Token discipline
- Do not paste long files unless necessary.
- Ask Codex to inspect only specific paths.
- Summarize large outputs before moving on.

## Production tips
- Record exact validation command outputs in logs.
- Record deployment assumptions and rollback options.
- Keep one active goal to avoid context split.
