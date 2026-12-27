# Backend Rules (PART 9, 10, 11, 32)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never ignore errors, leak secrets, or accept unvalidated untrusted input.
- Never issue unparameterized SQL or store raw authentication tokens.
- Never introduce dynamic system-library linkage that breaks the required static musl build.
- Never enable optional overlay services or trust forwarded client identity without the specified configuration.

## CRITICAL - ALWAYS DO

- Use typed errors, structured logging, bounded caches, and explicit cleanup as required by the relevant PART.
- Enforce database ownership, migrations, cluster consistency, and transaction boundaries.
- Hash stored tokens, use the specified password hashing and cryptographic primitives, and apply authorization at every protected boundary.
- Keep Tor and I2P behavior aligned with PART 32 and project settings.

## Key rules

- Database drivers, cache backends, and cluster behavior must match the declared configuration and supported aliases.
- Sanitize or escape user-controlled content before rendering; keep security events and logs free of credentials.
- Treat proxy headers as untrusted unless the peer is an explicitly trusted proxy.
- Keep ownership, encryption, retention, and restore boundaries distinct for server data and user data.

For complete details, see AI.md PART 9, 10, 11, 32.
