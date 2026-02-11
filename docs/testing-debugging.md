# Testing and Debugging With Codex

Use this guide for everyday engineering quality.

## Testing strategy
- Unit tests: verify functions and small modules.
- Integration tests: verify service/module interactions.
- End-to-end tests: verify critical user flows.

## Debugging flow
1. Reproduce the issue reliably.
2. Capture error message, logs, and context.
3. Ask Codex for ranked root-cause hypotheses.
4. Apply the smallest fix first.
5. Re-run validation and regression checks.

## Prompt suggestions
- Stuck: `prompts/stuck.md`
- Bug fix: `prompts/bug-fix.md`
- Review: `prompts/review.md`

## Unit testing checklist
- [ ] New behavior has tests.
- [ ] Edge cases are covered.
- [ ] Failure paths are covered.
- [ ] Existing tests still pass.

## Debugging checklist
- [ ] Reproduction steps are documented.
- [ ] Scope is restricted to relevant files.
- [ ] Root cause is explained.
- [ ] Fix is validated by commands.
- [ ] Risk of regression is noted.
