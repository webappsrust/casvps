# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never invoke `make` from CI workflows.
- Never compile or run Rust tooling on the host.
- Never put generated binaries, caches, or test output into committed project paths.

## CRITICAL - ALWAYS DO

- Keep the Makefile's required targets, help output, Docker toolchain, and project-scoped temporary paths in sync.
- Run build, test, lint, and release commands inside the maintained Rust image.
- Keep command behavior and documentation synchronized when targets change.

## Key rules

- The Makefile has exactly six targets: build, test, release, docker, clean, and help.
- Use the exact target semantics and environment variables specified by PART 26.
- Makefile is for local development; CI uses explicit provider-native commands.

For complete details, see AI.md PART 26.
