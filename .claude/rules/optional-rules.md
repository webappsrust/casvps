# Optional Feature Rules (PART 34–36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never implement PART 34, 35, or 36 unless activated as required by AI.md and SPEC.md.
- Never ship partial or disabled stubs, schemas, configuration, routes, or UI for an unused optional feature.
- Never activate organizations without multi-user support or custom domains without the required product behavior.

## CRITICAL - ALWAYS DO

- Declare activation of these optional PARTS in SPEC.md only.
- Once activated, implement the entire PART and its database, API, UI, security, and documentation requirements.
- Keep the active feature set consistent across code, IDEA.md, configuration, and docs.

## Key rules

- Multi-user, organizations, and custom domains are independently scoped by PARTS 34–36 and their dependency rules.
- SPEC.md marks PARTS 34, 35, and 36 REQUIRED for CasVPS; implement all three completely.
- Client-side theme/language preferences do not by themselves activate multi-user support.
- IDEA.md declares product behavior; it does not activate optional implementation PARTS.

For complete details, see AI.md PART 34–36.
