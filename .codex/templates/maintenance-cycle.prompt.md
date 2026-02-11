# Maintenance Cycle Prompt

Copy-paste this prompt when you want a full repo refresh:

```text
Run a full maintenance cycle for this Codex Operating System repository.

Load first:
1) .codex/maintenance-agent.md
2) .codex/agent.md
3) README.md
4) .codex/README.md
5) docs/*.md
6) prompts/*.md
7) .codex/templates/*.md

Goals:
- Keep docs simple, professional, and beginner-friendly.
- Keep workflows practical for production.
- Keep navigation and links clean.
- Keep web/backend/ML + Tilt guidance current.

Do this:
1) Audit structure and consistency.
2) Update stale or unclear docs.
3) Improve prompt clarity where needed.
4) Update docs/repo-health-checklist.md status.
5) Append a new entry in docs/maintenance-log.md.

Output sections:
- Summary of updates
- Files changed
- Checks performed
- Risks/open items
- Next suggested maintenance window
```
