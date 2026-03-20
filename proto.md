# `spec_decoding.proto` (gRPC Protocol)

The entire draft→verify loop is defined by the gRPC services and message schema
in `specsplit/proto/spec_decoding.proto`.

## Services

- `DraftService`
  - `GenerateDrafts(DraftRequest) -> DraftResponse`
  - `Ping(PingRequest) -> PingResponse`
- `TargetService`
  - `VerifyDrafts(VerifyRequest) -> VerifyResponse`
  - `EndSession(EndSessionRequest) -> EndSessionResponse`
  - `Ping(PingRequest) -> PingResponse`

## Key message

- `TokenNode`: a single node in the speculative token tree

## Relevant tests / CI

- CI job `proto-check` compiles `spec_decoding.proto` and verifies stub files exist.
- Unit tests validate the surrounding building blocks in `tests/unit/`.

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/proto/`

