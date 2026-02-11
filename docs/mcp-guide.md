# MCP Guide (Model Context Protocol)

This guide explains MCP in a practical way for real engineering work.

## What MCP is
MCP lets Codex connect to structured context sources.

Examples of context sources:
- repository files,
- internal docs,
- API schemas,
- databases,
- service metadata,
- environment-specific reference data.

MCP does not replace engineering judgment.
It gives better context, but you still must validate output.

## Why MCP matters in production
Without MCP:
- context is mostly prompt text and local files,
- answers can miss organization-specific facts,
- repeated copy-paste creates drift and mistakes.

With MCP:
- Codex can use trusted structured context,
- less manual prompt work,
- better consistency across tasks and sessions.

## MCP mental model
Think in layers:
1. Task prompt (what to do).
2. Repo context (what exists in code).
3. MCP context (external or structured facts).
4. Validation (prove result is correct).

If layer 3 is weak, quality drops.
If layer 4 is skipped, risk increases.

## MCP operating workflow

### Step 1: Define task and scope
Before MCP calls, define:
- goal,
- in-scope files,
- out-of-scope areas,
- acceptance criteria.

### Step 2: Identify required facts
List exactly what external facts are needed.
Examples:
- API schema version,
- service ownership,
- data contract,
- deployment environment settings.

### Step 3: Fetch minimum MCP context
Load only required MCP sources.
Avoid pulling large irrelevant context blocks.

### Step 4: State assumptions explicitly
If a required fact is missing, write assumption clearly.
Do not hide assumptions.

### Step 5: Implement with checks
Ask Codex to proceed only after context sufficiency is confirmed.

### Step 6: Validate output
Use lint/test/build/integration checks and manual verification where needed.

### Step 7: Record decisions
Store important context assumptions in:
- `.codex/state/DECISIONS.md` (if tracked in your project), or
- your maintenance log/change notes.

## MCP quality checklist
- [ ] Task scope is clear.
- [ ] Required facts are listed.
- [ ] Only relevant MCP context is loaded.
- [ ] Assumptions are explicit.
- [ ] Validation commands are executed.
- [ ] Risks and unknowns are documented.

## Common MCP mistakes
1. Loading too much context
- Symptom: noisy answers, mixed priorities.
- Fix: request minimal, task-specific MCP context.

2. Treating MCP context as final truth
- Symptom: wrong output when source data is stale.
- Fix: verify with runtime checks and current repo state.

3. Missing environment context
- Symptom: solution works in dev but fails in prod.
- Fix: include environment-specific constraints in prompt.

4. Forgetting schema/version checks
- Symptom: integration breaks.
- Fix: ask Codex to verify version compatibility explicitly.

## MCP security and compliance
- Never paste secrets into prompts.
- Do not store credentials in docs or state files.
- Sanitize logs if they include sensitive system data.
- Enforce principle of least privilege in connected systems.
- Validate legal/compliance requirements before production rollout.

## MCP for different project types

### Web
Use MCP for:
- API contracts,
- design system tokens,
- frontend-backend interface expectations.

### Backend
Use MCP for:
- service dependencies,
- request/response schemas,
- ownership/runbook references.

### ML/AI
Use MCP for:
- dataset schemas,
- model registry metadata,
- evaluation baseline definitions.

## MCP prompt to use
Use `prompts/mcp-context.md` when context quality is uncertain.

## Done criteria for MCP-enabled task
- Codex lists context sources used.
- Codex identifies missing context (if any).
- Change is validated by command output.
- Risk notes include context-related uncertainties.
