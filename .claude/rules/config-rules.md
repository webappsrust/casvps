# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never invent configuration keys, defaults, modes, or environment-variable behavior.
- Never expose secrets in logs, command output, generated config, or documentation examples.
- Never treat development or test behavior as production behavior without explicit specification.

## CRITICAL - ALWAYS DO

- Parse and validate configuration using the specified typed schema and preserve documented defaults.
- Keep configuration loading, precedence, paths, live reload, and mode behavior consistent with AI.md.
- Document every supported setting and environment variable where the spec requires it.

## Key rules

- YAML is the server configuration format; a missing, null, empty, or invalid value falls through to the next lower layer, with a warning for invalid input.
- Reject an unreadable or malformed configuration source as specified and preserve the last-known-good runtime configuration on a rejected reload.
- Production, development, and test modes each follow their specified startup and safety behavior.
- Project-specific configuration belongs in the documented namespace; do not add aliases without specification.

For complete details, see AI.md PART 5, 6, 12.
