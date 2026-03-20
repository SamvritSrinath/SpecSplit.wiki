# `specsplit/workers/orchestrator` (Orchestrator)

The Orchestrator is the user-facing entry point that coordinates the draft→verify
loop between:

- Draft Worker: `DraftService.GenerateDrafts`
- Target Worker: `TargetService.VerifyDrafts`

It iterates until generation completes, optionally overlapping RPC work to reduce
effective latency.

## Entry points

- `specsplit/workers/orchestrator/client.py`:
  - CLI + per-run output reporting
- `specsplit/workers/orchestrator/pipeline.py`:
  - `run_speculative_loop_async` and pipeline helpers
- `specsplit/workers/orchestrator/vocab_bridge.py`:
  - `VocabBridge` for draft/target token-ID alignment

## Relevant tests

- `tests/unit/test_pipeline.py`
- `tests/unit/test_orchestrator_logging.py`

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/specsplit/workers/orchestrator/`

