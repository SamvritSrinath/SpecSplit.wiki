# Tests

The test suite uses `pytest` and splits fast unit tests from heavier integration
tests.

## Layout

- `tests/unit/`: CPU-friendly unit tests (CI fast gate)
- `tests/integration/`: end-to-end tests (model downloads / GPU), if enabled

## Relevant tests by component

- Core: `tests/unit/test_config.py`, `tests/unit/test_serialization.py`,
  `tests/unit/test_telemetry.py`, `tests/unit/test_verification.py`
- Draft: `tests/unit/test_draft_engine.py`
- Target: `tests/unit/test_target_engine.py`, `tests/unit/test_tree_attn.py`
- Orchestrator: `tests/unit/test_pipeline.py`, `tests/unit/test_orchestrator_logging.py`

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/tests/`

