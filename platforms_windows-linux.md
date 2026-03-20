# Platforms (Windows + Linux/Unix)

This project runs natively on Linux/macOS, and on Windows via WSL2 (or via
Docker).

## Docker + compose

- `docker-compose.yml` provides CPU-only local simulation

Usage:

```bash
docker compose up --build
```

## Proto generation note

`make proto` applies a post-generation patch to the gRPC stub imports.
If native Windows tooling behaves differently, prefer WSL2 for a consistent
toolchain.

## Persistent MkDocs site

`https://samvritsrinath.github.io/SpecSplit/platforms/`

