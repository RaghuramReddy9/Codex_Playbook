# Quickstart: Web Project

Use this for React, Next.js, Vue, Angular, or similar frontend projects.

## Start
1. Copy `.codex`, `prompts`, and `docs` into the project root.
2. Run bootstrap prompt from `.codex/templates/bootstrap.prompt.md`.
3. Set `project_type` to `web` in `.codex/state/STATE.json`.

## First prompt example
```text
Task: Fix navbar layout shift on mobile.
In Scope Files:
- src/components/Navbar.tsx
- src/styles/navbar.css
Constraints:
- Keep desktop layout unchanged.
Acceptance Criteria:
- No layout jump on mobile open/close.
Validation:
- npm run lint
- npm run test
- npm run build
```

## Production notes
- Always include browser/device acceptance criteria.
- Validate accessibility impact for UI changes.
- For web service deploy with Tilt, include frontend service health checks after `tilt up`.
