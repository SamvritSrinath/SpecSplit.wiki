# `specsplit/workers/target` (Target Worker)

The Target Worker (the "Tortoise") runs the large model and verifies speculative
token trees using tree-attention.

It returns the longest accepted token prefix, plus an optional correction
token when draft tokens diverge from the target distribution.

## Entry points

- `specsplit/workers/target/engine.py`
  - `TargetEngine`
- `specsplit/workers/target/tree_attn.py`
  - tree-attention mask construction
- `specsplit/workers/target/kv_cache.py`
  - `StaticKVCache` rollback/compaction
- `specsplit/workers/target/service.py`
  - `TargetService` gRPC handlers

## Relevant tests

- `tests/unit/test_target_engine.py`
- `tests/unit/test_tree_attn.py`
- `tests/unit/test_verification.py` (verification math)

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/specsplit/workers/target/`

