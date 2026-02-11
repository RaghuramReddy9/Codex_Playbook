# Local State Folder

This folder contains session memory files for Codex workflow.

By default in this repository, core state files are ignored in git:
- `STATE.json`
- `TODO.md`
- `DECISIONS.md`
- `SESSION_LOG.md`
- `HANDOFF.md`

Reason:
- Keep personal operational memory local.
- Keep GitHub commits clean and focused on reusable workflow docs.

If you want team-shared state, remove those ignore rules in `.gitignore`.
