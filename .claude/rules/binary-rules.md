# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never rename standard CLI flags, commands, output formats, or defaults.
- Never build or run project binaries directly on the host.
- Never publish a client artifact with an ambiguous platform name or without its required integrity metadata.

## CRITICAL - ALWAYS DO

- Implement the required server and `casvps-cli` binaries with the specified metadata and command behavior.
- Keep `--help`, `--version`, configuration flags, maintenance commands, and docs synchronized.
- Build and publish client artifacts for all seven required target triples; server runtime remains Linux AMD64/ARM64 only under SPEC.md.

## Key rules

- Only `-h` and `-v` use short forms where PART 8 specifies them.
- The CLI follows the connected server's published update channel and verifies downloads before replacement.
- The companion CLI is mandatory; IDEA.md enables the agent component for this project.

For complete details, see AI.md PART 7, 8, 33.
