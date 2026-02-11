# Prompt: Session Ops

## Session Start (Bootstrap)
```text
Load:
- .codex/agent.md
- .codex/state/STATE.json
- .codex/state/TODO.md
- .codex/state/DECISIONS.md
Then summarize goal, top tasks, and risks.
```

## Mid-session Reset (Clear)
```text
Reset context to the current task only.
List in-scope files, out-of-scope files, acceptance criteria, and validation commands.
```

## Session End (Checkpoint)
```text
Update:
- .codex/state/STATE.json
- .codex/state/TODO.md
- .codex/state/SESSION_LOG.md
- .codex/state/HANDOFF.md (if needed)
Include: work done, validation, risks, next action.
```

## If Stuck (Rescue)
```text
I am blocked. Use prompts/stuck.md flow.
Give ranked root causes, minimal fix plan, and exact validation commands.
If still blocked after two tries, switch to multi-agent workflow.
```
