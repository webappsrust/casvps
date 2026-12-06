# Project SPEC

Project: CasVPS
Role: Efficient loader for AI.md

⚠️ **THIS FILE IS AUTO-LOADED EVERY CONVERSATION. FOLLOW IT EXACTLY.** ⚠️

## Purpose

- This file is a short loader for the project rules.
- `AI.md` is the implementation source of truth.
- `IDEA.md` defines project behavior and scope.
- `SPEC.md` contains project-specific overrides and takes precedence over `AI.md`.
- Read the relevant parts of those files before implementing a change.

## First Turn

On every new conversation or after context compaction:

1. Read the relevant `.claude/rules/*.md` files for the current task.
2. Verify every implementation decision against the current spec files.
3. Check the current project and Git state before editing.

## Working Rules

- Continue implied implementation work without asking for permission to proceed.
- Ask only when a missing product decision materially changes behavior or safety.
- Read each file before editing it and preserve existing work.
- Keep code, server-rendered pages, tests, and documentation aligned with `AI.md`.
- Keep `TODO.AI.md` limited to unfinished work and remove completed tasks.
- Record contradictions within `AI.md` only in the designated external `TODO.SERVER.md`.
- Run builds, tests, formatters, and linters using the prescribed isolated toolchain.
- Verify the complete behavior required by the spec; compilation alone is insufficient.
- Keep the project on `main`; preserve local and user changes.
- Prepare `.git/COMMIT_MESS` and use the prescribed `gitcommit` workflow.

## Source Files

- `AI.md`: implementation requirements; never edit this project copy.
- `IDEA.md`: product scope, user flows, and business rules.
- `SPEC.md`: explicit project-specific rule overrides.
- `TODO.AI.md`: active implementation tasks only.

When instructions conflict, follow `SPEC.md`, then `AI.md`, then `IDEA.md`.
When a required behavior is unclear, read the relevant spec section before
choosing an implementation.
