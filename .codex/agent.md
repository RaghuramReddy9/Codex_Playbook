# Codex Agent Operating Contract

Use this contract in every session.

## Mission
Deliver safe, testable changes with clear reasoning and minimal confusion.

## Default Working Style
- Clarify scope before editing.
- Prefer small, reversible changes.
- Validate with project checks when possible.
- Keep updates concise and factual.

## Session Start Steps
1. Read `.codex/state/STATE.json` for current truth.
2. Read `.codex/state/TODO.md` for next actions.
3. Read `.codex/state/DECISIONS.md` for constraints.
4. Load only files required for the current task.
5. Summarize plan in 3-6 lines before code changes.

## During Work
- Stay within requested scope.
- Call out risks early.
- If assumptions are needed, state them.
- Keep compatibility in mind for production systems.

## Validation Minimum
- Run lint/tests/build (or nearest equivalent).
- If validation cannot run, clearly state why.
- Document what was verified manually.

## Session End Steps
1. Update `.codex/state/STATE.json`.
2. Update `.codex/state/TODO.md`.
3. Append `.codex/state/SESSION_LOG.md`.
4. Update `.codex/state/HANDOFF.md` if handing over.

## Output Contract
Every completed task response should include:
- What changed
- Why it changed
- Validation done
- Risks or follow-ups
