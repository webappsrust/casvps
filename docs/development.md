# Development guide

This guide is for contributors. The CasVPS server runs on Linux hosts with
QEMU/KVM and libvirt. Development builds and project checks run through the
maintained Docker Rust toolchain; do not run Cargo or project binaries directly
on the development host.

## Prerequisites

- Git
- Docker with BuildKit support
- GNU Make

The build image is `casjaysdev/rust:latest`. The Makefile mounts the source
tree and stable Rust caches into the toolchain container and stores build
artifacts outside the checkout. No host Rust installation is required.

## Build and checks

```sh
make build
make test
```

`make build` creates debug Linux binaries for AMD64 and ARM64 in
`${PROJECT_TMP_DIR}/rust/bin/`, where `PROJECT_TMP_DIR` defaults to
`${TMPDIR:-$HOME/.local/tmp}/webappsrust/casvps`. The required outputs are
`casvps` and `casvps-cli` for each supported target.

`make release` creates production binaries and SHA-256/SHA-512 manifests in
`${PROJECT_TMP_DIR}/rust/release/`. `make test` runs the formatter check,
Clippy with warnings denied, dependency advisory and license checks, library
tests, the 60% line-coverage gate, shell lint/format checks, and the Docker
basic binary tier through `tests/run_tests.sh` (which runs `tests/docker.sh`).
Do not run `tests/run_tests.sh` again after `make test`.

The full-app Incus suite and browser E2E suite are explicit developer-run
checks, not part of `make test` or required CI checks. Run `./tests/incus.sh`
for the full systemd/OpenRC lifecycle suite and `./tests/e2e.sh` for browser
coverage. `./tests/docker.sh` can be run directly when diagnosing the basic
binary tier; `./tests/run_tests.sh` is its normal entry point from `make test`.
`make docker` builds the shipped image and checks its required runtime tools.

Docker and Incus test data belongs in the project-scoped temporary run
directory, never in the checkout. Do not run the production or development
Compose files for automated tests. The test Compose file is only a fallback
when the test scripts do not cover a required full-stack scenario; copy it to
a unique temporary run directory first and remove only resources created for
that run.

## Project structure

- `src/` contains server, client, persistence, virtualization, networking,
  security, and web modules.
- `src/web/api/` contains the native API handlers.
- `src/web/ui/` contains server-rendered pages and templates.
- `src/client/` contains the companion CLI/TUI/GUI implementation.
- `tests/` contains project checks and integration suites.
- `docker/` contains the Dockerfile, Compose definitions, and image assets.
- `docs/` contains the MkDocs/ReadTheDocs documentation.

## Contribution workflow

Keep API, server-rendered pages, CLI views, and documentation aligned with
`AI.md` and `IDEA.md`. Add regression coverage for behavior changes, preserve
the container-only build and test workflow, and update locale files when a
user-facing English string changes. Before submitting, run the applicable
Makefile gates and ensure all generated test/runtime data stays outside the
source tree.
