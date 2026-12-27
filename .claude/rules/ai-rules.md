# AI Assistant Rules (PART 0, 1)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never edit AI.md; never guess, assume, skip a required check, or claim unverified completion.
- Never treat code, IDEA.md, comments, or memory as overriding AI.md; SPEC.md alone may override it.
- Never add features or project files that the specification does not authorize.
- Never leave a discovered defect only in conversation; fix it or track it in the specified owner file.

## CRITICAL - ALWAYS DO

- Read the complete relevant PART before acting and follow its cross-references.
- Read files before editing, search before creating, preserve existing changes, and report meaningful findings while fixing them.
- Before changing a topic or identifier, inventory and classify its names, synonyms, limits, and rule words across the working set; resolve every remaining match.
- Verify changes with the required checks; do not report completion while checks fail or remain unrun.
- Keep AI.md, IDEA.md, SPEC.md, source, tests, README, API descriptions, and docs aligned.

## Key rules

- IDEA.md describes product behavior; AI.md describes implementation; SPEC.md overrides AI.md only for explicit project-specific rules.
- Ask when a required product decision is absent or genuinely ambiguous. Do not invent behavior.
- Track unfinished implementation in TODO.AI.md. Explicit audits with more than five findings use AUDIT.AI.md, which is deleted when resolved.
- Keep optional PARTS 34–36 absent unless activated by SPEC.md; once activated, implement the full PART.

For complete details, see AI.md PART 0, 1.
