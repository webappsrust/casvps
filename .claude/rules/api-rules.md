# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never change standard health, version, API envelope, error, or pagination contracts.
- Never expose a route without its required authentication, authorization, validation, and documentation.
- Never accept insecure TLS settings or bypass certificate verification for convenience.

## CRITICAL - ALWAYS DO

- Keep health and version endpoints, versioned project APIs, and compatibility routes distinct as specified.
- Use the PART 14 RouteRegistry as the only API, PAGE, and INTERNAL mount source; derive route inventory, OpenAPI, GraphQL parity, MCP tools, and docs from its metadata.
- Document every endpoint in the route inventory and generated API description; keep handler and route behavior aligned.
- Validate certificate material and renewal ownership before serving or replacing it.

## Key rules

- API paths and responses follow PART 14; only declared compatibility paths may be unversioned.
- TLS and ACME configuration follow PART 15 and the server's configured listener behavior.
- Health output is machine-readable and reports the specified readiness and degradation state.

For complete details, see AI.md PART 13, 14, 15.
