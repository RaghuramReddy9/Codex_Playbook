# Skills Guide

This guide explains how to use Skills for consistent, repeatable Codex workflows.

## What a Skill is
A Skill is a reusable instruction package for Codex.

A skill usually contains:
- `SKILL.md` instructions,
- optional templates,
- optional scripts,
- optional references/examples.

Skills help teams avoid repeating process mistakes.

## Why Skills matter
Without skills:
- workflow quality depends on each prompt,
- process can drift across team members,
- repeated tasks become inconsistent.

With skills:
- workflow is standardized,
- output quality is more predictable,
- onboarding is faster.

## When to use a Skill
Use a skill when:
- task pattern repeats often,
- there is a known process with clear steps,
- handoff quality matters,
- compliance or quality gates are required.

Do not use a skill when:
- task is one-time and trivial,
- skill scope does not match task,
- skill instructions are stale or conflicting.

## Skill execution workflow

### Step 1: Match task to skill
Identify best matching skill by objective and scope.

### Step 2: Read skill contract
Read `SKILL.md` before doing work.
Load only referenced files needed for task.

### Step 3: Confirm boundaries
Define:
- what skill covers,
- what skill does not cover,
- what custom constraints apply.

### Step 4: Execute skill steps exactly
Do not improvise if skill has strict sequence.
If blocked, document where skill failed.

### Step 5: Validate
Run required checks from skill and project:
- lint,
- tests,
- build,
- deploy checks (if relevant).

### Step 6: Record output
Document:
- skill used,
- decisions made,
- commands run,
- risks/follow-ups.

## Skill quality checklist
- [ ] Skill objective is clear.
- [ ] Entry criteria are defined.
- [ ] Exit criteria are defined.
- [ ] Steps are ordered and testable.
- [ ] Examples are realistic.
- [ ] Failure handling is documented.

## Skill design best practices
- Keep skill focused on one workflow.
- Keep language action-oriented.
- Prefer checklists over paragraphs for execution steps.
- Include guardrails for risky operations.
- Version and review skills regularly.

## Common skill mistakes
1. Overloaded skill scope
- Symptom: vague or conflicting outputs.
- Fix: split into smaller skills.

2. Missing done criteria
- Symptom: unclear completion state.
- Fix: add measurable exit criteria.

3. Outdated examples
- Symptom: steps fail in current stack.
- Fix: refresh examples during maintenance cycle.

4. Ignoring project constraints
- Symptom: technically correct but non-compliant output.
- Fix: merge skill flow with repo-specific constraints.

## Skills in team workflow
- Planner can select skill and define fit.
- Implementer executes skill flow.
- Reviewer checks skill adherence and quality.
- Release verifies required checks were completed.

## Skills + MCP together
- Skill defines process.
- MCP provides trusted context.
- Prompt defines task-specific scope.
- Validation confirms correctness.

## Skill prompt to use
Use `prompts/skills-usage.md` to force explicit skill selection and reporting.

## Done criteria for skill-based task
- Skill name and reason are stated.
- Skill steps are followed.
- Validation evidence is included.
- Residual risks are listed.
