# Service Rules (PART 24, 25)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never drop privileges before creating required identities, paths, and privileged listeners.
- Never run untrusted commands or pass unsanitized user input to a shell.
- Never report a service as healthy when startup, readiness, or shutdown has failed.

## CRITICAL - ALWAYS DO

- Follow the specified root startup sequence and make privilege dropping the final root action.
- Use the supported service manager integration and report lifecycle errors.
- Keep service support files, capabilities, paths, and platform assumptions aligned with the Linux server target.

## Key rules

- Service commands are explicit argument vectors with bounded execution, not shell interpolation.
- Startup, cancellation, readiness, and graceful shutdown follow PART 24.
- Supported host service integrations follow PART 25 and the active server configuration.
- The CasVPS server drops to its service identity and retains only the SPEC.md-authorized `CAP_NET_ADMIN`; it never retains UID 0.

For complete details, see AI.md PART 24, 25.
