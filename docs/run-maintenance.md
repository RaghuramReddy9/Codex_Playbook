# Run Maintenance

Use this runbook when you want Codex to refresh this repo in one go.

## Step 1: Start with one prompt
Use `.codex/templates/maintenance-cycle.prompt.md`.

## Step 2: Let Codex complete the cycle
Expected actions:
- audit structure,
- update stale docs,
- tighten prompt quality,
- update checklist and maintenance log.

## Step 3: Review output
Make sure output includes:
- what changed,
- why,
- checks performed,
- open risks,
- next maintenance window.

## Step 4: Validate repo health
Run quick checks:

```bash
find . -maxdepth 4 -type f | sort
git status
```

## Step 5: Commit cleanly
Commit only intentional docs/template updates.

Example commit message:

```text
docs: run maintenance cycle for codex operating system
```
