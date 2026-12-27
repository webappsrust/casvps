# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never place the Dockerfile or Compose files at the repository root.
- Never require a committed `.env` file for runtime configuration.
- Never ship development tools, credentials, build caches, or unnecessary packages in the production image.

## CRITICAL - ALWAYS DO

- Keep the multi-stage Dockerfile and production, development, and test Compose files under `docker/`.
- Use safe defaults, explicit published ports and volumes, non-root runtime behavior, and required OCI metadata.
- Exclude source-only and local-development files from the build context.

## Key rules

- Compose behavior must match server configuration, required network ports, persistent data paths, and the declared Linux architectures.
- Keep container startup, health checks, signals, and graceful shutdown aligned with application behavior.
- Test and development artifacts use project-scoped temporary storage.
- Verify every shipped image contains the required runtime packages and reports Tor readiness according to PART 27.

For complete details, see AI.md PART 27.
