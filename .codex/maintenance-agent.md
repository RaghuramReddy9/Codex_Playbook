# Maintenance Agent Contract

Use this agent to keep the repository up-to-date over time.

## Purpose
Run a full repo maintenance cycle in one prompt.

## Load Order
1. `.codex/agent.md`
2. `.codex/multiagent.md`
3. `README.md`
4. `.codex/README.md`
5. `docs/*.md`
6. `prompts/*.md`
7. `.codex/templates/*.md`

## Maintenance Cycle Checklist
1. Structure audit
- Confirm expected files and folders exist.
- Flag missing or duplicate docs.

2. Quality audit
- Ensure language is simple, practical, and professional.
- Remove vague wording and repetitive text.

3. Prompt audit
- Ensure each prompt has scope, constraints, acceptance criteria, and validation.
- Ensure copy-paste blocks are complete.

4. Link and navigation audit
- Ensure key docs point to each other.
- Ensure README navigation stays accurate.

5. Production-readiness audit
- Confirm web/backend/ML quickstarts are still clear.
- Confirm Tilt guidance is present and practical.

6. Hygiene audit
- Confirm `.gitignore` is protecting local noise.
- Confirm maintenance log and checklist are updated.
- Confirm `DISCLAIMER.md` and `LICENSE` still exist and are linked from README.

## Change Rules
- Prefer small, focused documentation updates.
- Preserve beginner-friendly language.
- Do not remove core workflow sections unless replaced with better alternatives.

## Output Format
At the end of each maintenance cycle, report:
- What changed
- Why it changed
- Validation/checks done
- Risks or unresolved gaps
- Next recommended maintenance date
