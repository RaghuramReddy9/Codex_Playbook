# Quickstart: ML/AI Project

Use this for model training, inference APIs, and evaluation pipelines.

## Start
1. Copy `.codex`, `prompts`, and `docs` into project root.
2. Run bootstrap prompt.
3. Set `project_type` to `ml` in state file.

## First prompt example
```text
Task: Add dataset validation before training.
In Scope Files:
- training/data_loader.py
- training/validate.py
Constraints:
- Keep current model architecture unchanged.
Acceptance Criteria:
- Training fails fast on invalid schema.
- Validation report is logged.
Validation:
- pytest -q
- python train.py --dry-run
```

## Production notes
- Version datasets, model artifacts, and config separately.
- Record metric deltas for every change.
- For inference service on Kubernetes with Tilt:
  - Verify model artifact paths and env vars.
  - Validate startup/readiness probes.
  - Include rollback to previous model image/tag.
