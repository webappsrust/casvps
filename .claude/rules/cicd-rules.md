# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never use `make` in CI, expose write credentials to untrusted pull requests, or use unpinned third-party actions.
- Never publish a release unless build, test, security, checksum, SBOM, and required provenance steps succeed.
- Never let provider workflows diverge in release behavior or client/server target responsibilities.

## CRITICAL - ALWAYS DO

- Maintain workflows for GitHub, GitLab, Gitea, Forgejo, and Jenkins; the hosting provider runs its native workflow.
- Build and test what exists in the repository using the maintained toolchain and explicit commands.
- Use least-privilege permissions, fail-closed security jobs, and real expanded release metadata.

## Key rules

- Server artifacts follow SPEC.md Linux-only support; CLI and agent artifacts follow all seven AI.md targets: Linux amd64/arm64, Darwin amd64/arm64, Windows amd64/arm64, and FreeBSD amd64.
- Release channels, immutable tags, rolling devel behavior, checksums, SBOM, and release notes follow PART 28.
- GitHub Pages documentation builds use the GitHub-only `docs.yml`; it builds on documentation changes even when Pages deployment is disabled.
- Verify workflow changes with the required provider gate in the primary session.

For complete details, see AI.md PART 28.
