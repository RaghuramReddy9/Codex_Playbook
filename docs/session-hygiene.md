# Session Hygiene

Good Codex sessions are short, scoped, and traceable.

## Three core actions
- `bootstrap`: load core context before work.
- `checkpoint`: write state updates before ending.
- `clear`: reset context when discussion drifts.

## Bootstrap Checklist
- [ ] Load `.codex/agent.md`
- [ ] Load `.codex/state/STATE.json`
- [ ] Load `.codex/state/TODO.md`
- [ ] Load `.codex/state/DECISIONS.md`
- [ ] Confirm task scope and acceptance criteria

## Checkpoint Checklist
- [ ] Update `STATE.json`
- [ ] Update `TODO.md`
- [ ] Add session log entry
- [ ] Add handoff note if someone else continues

## Clear Checklist
- [ ] Restate current task
- [ ] Restate scope and constraints
- [ ] Restate validation commands
- [ ] Ignore unrelated prior discussion

## Anti-patterns
- Starting work without loading state files.
- Mixing multiple tasks in one prompt.
- Ending session without writing next action.

## Recovery
If session quality drops:
1. Run clear prompt.
2. Re-define scope and acceptance criteria.
3. Continue in small steps.
