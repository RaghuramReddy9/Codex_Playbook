# Prompt: MCP Context Audit

## When to use
Use this to verify Codex is using MCP context correctly for a task.

## Copy-paste prompt
```text
Run an MCP context audit for this task.

Task:
[task]

Please do:
1) List which context came from repo files.
2) List which context came from MCP sources.
3) Identify missing context.
4) Propose minimal additional context needed.
5) Continue only after context is sufficient.

Constraints:
- Do not assume facts without source.
- Keep output concise and actionable.
```
