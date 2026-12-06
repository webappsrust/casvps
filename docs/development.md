# Development

Rust builds and tests run in the maintained `casjaysdev/rust:latest` Docker
toolchain. Do not run Cargo directly on the host.

## Build and test

```bash
make build
make test
```

`make test` runs formatting and Clippy checks, dependency advisory and license
checks, Rust unit tests with the 60% coverage gate, shell linting, and the basic
Docker binary smoke suite in `tests/run_tests.sh`. The Makefile keeps Cargo,
Rustup, sccache, and target artifacts in the stable project temporary
directory outside the checkout. Docker image definitions are under `docker/`;
CI uses explicit toolchain commands instead of Makefile targets.

## Source layout

- `src/config/`, `src/database/`, and `src/virtualization/` implement server
  configuration, persistence, and host integration.
- `src/web/api/` contains the HTTP API handlers.
- `src/web/ui/` contains server-rendered pages and templates.
- `docker/` contains image and Compose definitions.

Keep public documentation, route descriptions, and OpenAPI output synchronized
with behavior. Add regression coverage for new behavior before changing it.
