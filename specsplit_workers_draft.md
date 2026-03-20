# `specsplit/workers/draft` (Draft Worker)

The Draft Worker (the "Hare") runs a small LLM and generates speculative token
trees of depth `K` (aka `gamma`), then returns them as protobuf `TokenNode`s.

## Responsibilities

- Load draft model + tokenizer
- Maintain per-session KV-cache state (`session_id`)
- Generate draft trees (autoregressive speculative expansion)

## Entry points

- `specsplit/workers/draft/engine.py`:
  - `DraftEngine`
  - in-memory `TokenNode`
- `specsplit/workers/draft/service.py`:
  - `DraftServiceServicer` (gRPC handlers)

## Relevant tests

- `tests/unit/test_draft_engine.py`

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/specsplit/workers/draft/`

