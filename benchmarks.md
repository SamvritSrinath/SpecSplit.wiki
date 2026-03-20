# Benchmarks

Benchmarks run the end-to-end speculative decoding loop over a prompt dataset
and emit metrics for later analysis.

## Where to look

- `benchmarks/runner.py`: main benchmark harness (writes CSVs)
- `benchmarks/analyze_results.py`: plotting/tables from benchmark outputs

## Relevant tests

None at the moment in `tests/` (benchmarks are driven by runtime execution).

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/benchmarks/`

