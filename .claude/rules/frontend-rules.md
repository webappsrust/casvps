# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never render user-provided HTML or Markdown without the specified sanitization policy.
- Never make a required action depend on JavaScript or omit CSRF protection from state-changing browser forms.
- Never add a page action without a matching protected handler and authorization check.

## CRITICAL - ALWAYS DO

- Keep pages responsive, accessible, theme-aware, and consistent with shared server-rendered components.
- Provide the required light and dark themes, keyboard behavior, error pages, and no-JavaScript flows.
- Keep templates free of inline CSS, style blocks, and event-handler attributes; use progressive enhancement only.
- Keep browser pages, API behavior, translations, route inventory, and operator docs synchronized.

## Key rules

- Admin setup and administration follow the complete PART 17 wizard and protected action contracts.
- Encode dynamic content for its output context and use the common page shell and navigation.
- Preserve form values and report validation errors without exposing internal details.

For complete details, see AI.md PART 16, 17.
