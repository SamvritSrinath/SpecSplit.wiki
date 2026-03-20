# `specsplit/core` (Shared Utilities)

Everything shared across Draft/Target/Orchestrator lives in `specsplit/core/`.

## What’s in this folder

- `config.py`: Pydantic settings with `SPECSPLIT_` env var overrides
- `serialization.py`: tensor <-> list conversion for gRPC boundaries
- `telemetry.py`: timing + JSON span metadata
- `verification.py`: greedy and stochastic token-tree verification math
- `model_loading.py`: model/tokenizer load helpers and device placement glue
- `cache_utils.py`: small cache manipulation helpers used by the Target engine

## Relevant tests

- `tests/unit/test_config.py`
- `tests/unit/test_serialization.py`
- `tests/unit/test_telemetry.py`
- `tests/unit/test_verification.py`

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/specsplit/core/`

