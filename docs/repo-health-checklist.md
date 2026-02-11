# Repo Health Checklist

Use this for a quick manual quality check.

## Structure
- [ ] Core folders exist: `.codex/`, `docs/`, `prompts/`
- [ ] Core files exist: `README.md`, `.codex/agent.md`, `.codex/multiagent.md`, `.codex/maintenance-agent.md`
- [ ] Templates exist under `.codex/templates/`

## Documentation Quality
- [ ] Language is simple and professional.
- [ ] Steps are actionable and not vague.
- [ ] Quickstarts are present for web/backend/ML.
- [ ] Stuck playbook is present (`docs/when-stuck.md`).
- [ ] Testing/debugging guide is present (`docs/testing-debugging.md`).
- [ ] Deploy/cloud guide is present (`docs/deploy-cloud.md`).
- [ ] Code inspection guide is present (`docs/code-inspection.md`).
- [ ] Multi-agent playbook is present (`docs/multiagent-playbook.md`).
- [ ] MCP guide is present (`docs/mcp-guide.md`).
- [ ] Skills guide is present (`docs/skills-guide.md`).
- [ ] Legal disclaimer is present (`DISCLAIMER.md`).
- [ ] License file is present (`LICENSE`).
- [ ] Tilt deployment guidance is present.

## Prompt Quality
- [ ] Bug/feature/refactor/review/release prompts exist.
- [ ] Stuck prompt exists.
- [ ] Deploy/cloud prompt exists.
- [ ] Code-inspection prompt exists.
- [ ] Go-inspection prompt exists.
- [ ] MCP context prompt exists.
- [ ] Skills usage prompt exists.
- [ ] Prompts include scope + constraints + acceptance + validation.
- [ ] Session operations prompt includes bootstrap, clear, checkpoint, rescue.

## Navigation and Links
- [ ] Root README links to key docs and prompts.
- [ ] `.codex/README.md` links to maintenance assets.
- [ ] No stale references after updates.

## Git Hygiene
- [ ] `.gitignore` excludes local runtime noise.
- [ ] Local state files are not staged by default.
- [ ] Only intentional documentation changes are committed.

## Current Status
- Date Checked:
- Checked By:
- Result:
- Notes:
