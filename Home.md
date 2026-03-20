# SpecSplit (Wiki Home)

SpecSplit is a research framework for disaggregated speculative decoding: a small
Draft Worker generates speculative token trees, and a large Target Worker verifies
them using tree-attention. An Orchestrator coordinates the draft→verify loop.

## Pages

- Overview / Core: [specsplit/core](specsplit_core.md)
- Protocol: [spec_decoding.proto](proto.md)
- Draft Worker: [specsplit/workers/draft](specsplit_workers_draft.md)
- Target Worker: [specsplit/workers/target](specsplit_workers_target.md)
- Orchestrator: [specsplit/workers/orchestrator](specsplit_workers_orchestrator.md)
- Benchmarks: [benchmarks](benchmarks.md)
- Tests: [tests](tests.md)
- Platforms (Windows + Linux/Unix): [platforms](platforms_windows-linux.md)

## GitHub Wiki

Wiki repository: https://github.com/SamvritSrinath/SpecSplit.wiki.git

## Persistent MkDocs site
`https://samvritsrinath.github.io/SpecSplit/`

