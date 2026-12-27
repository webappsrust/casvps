# Testing Rules (PART 29, 30, 31)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never claim tests, builds, browser checks, or docs rendering passed unless actually run and observed.
- Never leave user-facing text untranslated or let locale files drift in key coverage.
- Never treat rendered documentation as current without checking it against the application.

## CRITICAL - ALWAYS DO

- Use the isolated maintained Rust toolchain and the project-defined test, lint, coverage, and container workflows.
- Keep ReadTheDocs configuration/navigation aligned with actual docs files and project behavior.
- Add and maintain the required tests for application, route, container, browser, and localization behavior.

## Key rules

- PART 29 defines test classes, coverage, fixtures, and development commands.
- The default Rust line-coverage gate is 60%; do not lower it or exclude source files to pass.
- PART 30 defines MkDocs/ReadTheDocs structure and required docs.
- PART 31 defines locale resolution, complete locale parity, accessible behavior, and translation workflow.

For complete details, see AI.md PART 29, 30, 31.
