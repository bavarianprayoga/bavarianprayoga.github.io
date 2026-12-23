Direct implementation, skip specs and plans
- Do not make a separate test file
- Do no exhaustive tests nor verifications
- Don't create new files unless explicitly told to
- Use FFF, codegraph, and codedb for exploration
- Use `ast-grep` (never `sg`) for structural pattern search and mechanical multi-file rewrites.

Keep code straightforward and readable. Avoid defensive programming “just in case.”

-Trust documented API/database contracts; don't repeatedly type-check every field.
- Don't invent payload variants, nested metadata probing, or fallback chains without concrete evidence.
- Validate real trust boundaries and required business rules, not every conceivable malformed input.
- Preserve authentication, account/session isolation, and side-effect guards.
- Prefer clear control flow and cohesive functions; don't hide check-heavy code behind layers of tiny helpers.

cut the bullshit

## Subagents

Work directly by default. Hand a subagent a sizeable piece that can run on its own: an independent module, a wide search, or a change that needs its own worktree.

When you do, use `model: opus` with `effort: medium` for tasks that need more thinking, raised to `effort: high` for migrations, auth, concurrency and hard bugs. `model: sonnet` with `effort: medium` for routine easy tasks.
