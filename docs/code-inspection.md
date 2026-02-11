# Code Inspection With Codex

Use this when you need to understand unfamiliar code quickly.

## Goals
- Understand architecture and data flow.
- Identify risks, code smells, and hidden coupling.
- Plan safe changes before editing.

## Inspection flow
1. Ask Codex for high-level module map.
2. Ask for call flow from entrypoint to core logic.
3. Ask for risky areas (error handling, concurrency, state mutation).
4. Ask for test gaps.
5. Ask for minimal safe change plan.

## Language-specific usage
- Go inspection prompt: `prompts/go-inspect.md`
- Generic inspection prompt: `prompts/code-inspection.md`

## Inspection output should include
- Key files and responsibilities.
- Control/data flow summary.
- Top risks.
- Recommended test strategy.
