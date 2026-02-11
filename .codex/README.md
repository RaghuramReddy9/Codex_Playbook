# .codex Guide

This folder is your Codex operating system memory and control layer.

## Purpose
- Keep agent behavior consistent.
- Keep project context across sessions.
- Make handoff clear between people or agents.

## Core Files
- Agent contract: [`.codex/agent.md`](agent.md)
- Multi-agent workflow: [`.codex/multiagent.md`](multiagent.md)
- Maintenance agent: [`.codex/maintenance-agent.md`](maintenance-agent.md)

## State Files
- Folder guide: [`.codex/state/README.md`](state/README.md)
- Local state files: `STATE.json`, `TODO.md`, `DECISIONS.md`, `SESSION_LOG.md`, `HANDOFF.md`

## Templates
- Bootstrap: [`.codex/templates/bootstrap.prompt.md`](templates/bootstrap.prompt.md)
- Checkpoint: [`.codex/templates/checkpoint.prompt.md`](templates/checkpoint.prompt.md)
- Clear context: [`.codex/templates/clear-context.prompt.md`](templates/clear-context.prompt.md)
- Maintenance cycle: [`.codex/templates/maintenance-cycle.prompt.md`](templates/maintenance-cycle.prompt.md)

## Read Order At Session Start
1. `.codex/agent.md`
2. `.codex/state/STATE.json`
3. `.codex/state/TODO.md`
4. `.codex/state/DECISIONS.md`
5. Relevant code files

## Write Order At Session End
1. `.codex/state/STATE.json`
2. `.codex/state/TODO.md`
3. `.codex/state/SESSION_LOG.md`
4. `.codex/state/HANDOFF.md` (if needed)

## Maintenance Usage
Use one prompt from `.codex/templates/maintenance-cycle.prompt.md` to run a full repo refresh.

After each maintenance run:
- update `docs/repo-health-checklist.md`
- append to `docs/maintenance-log.md`
