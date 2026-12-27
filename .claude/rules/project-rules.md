# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never omit third-party license attribution or redistribute a dependency with incompatible terms.
- Never put application Rust source outside `src/`, Docker files outside `docker/`, or generated output in the repository.
- Never encode platform-specific paths as assumptions shared across operating systems.

## CRITICAL - ALWAYS DO

- Keep the project license, Cargo metadata, README badge, embedded dependency notices, and container license metadata consistent.
- Use the prescribed project structure and platform-aware config, data, cache, and state paths.
- Preserve required notices, exact versions, SPDX identifiers, and copyright holders for shipped dependencies.

## Key rules

- Linux, macOS, Windows, and FreeBSD support follows PART 3, with project overrides only in SPEC.md.
- The server host is Linux AMD64/ARM64 per SPEC.md; that does not reduce the companion CLI target matrix.
- `LICENSE.md` is the root license file and includes complete third-party attribution.
- Source is MIT licensed; every shipped binary is GPL-3.0-or-later, with each dependency's required notices preserved.

For complete details, see AI.md PART 2, 3, 4.
