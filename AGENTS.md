# AGENTS.md

Instructions for AI coding agents (Cursor, Claude Code, Codex, Copilot).

## Quick Reference

| Task | Command / Pattern |
|------|-------------------|
| Plan before code | Shift+Tab×2 (Plan mode) in Claude Code |
| Long-running task | `/goal <verifiable condition>` |
| Scheduled automation | `/loop 5m <skill or prompt>` or Cursor Automation cron |
| Weekly standards replay | `/weekly-harness-replay` (see `program.md`) |
| Large parallel migration | `/batch "<description>"` |
| Verify frontend work | Browser MCP or Chrome extension |
| Fresh session per task | New chat; don't mix unrelated work |

## Core Rules

1. Read `CLAUDE.md` before making changes.
2. Research existing patterns in the codebase before adding new ones.
3. Minimize diff scope — only change what's required.
4. Run tests/lint before marking work complete.
5. Never commit secrets or modify `.env` files.

## Verification Loop (Boris Cherny)

> The most important tip: give the agent a way to verify its output (run the app, not lint-only).

```
1. Implement change
2. Run verification (tests / build / browser / simulator per project skill)
3. If verification fails → fix → encode the check in a skill or CLAUDE.md → repeat until pass
4. Only then mark complete
```

Reference: [Anthropic — verification loops as skills](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills).

## Git Conventions

- Branch from `main`: `feature/short-description`, `fix/issue-description`
- Conventional Commits: `type(scope): imperative summary`
- PRs under 400 lines when possible
- Squash merge to `main`

## Prompting (Nate's four disciplines)

| Discipline | Agent habit |
|------------|-------------|
| Prompt craft | Short, testable instructions for this turn |
| Context engineering | Load only what the step needs (skills, files, tools) |
| Intent engineering | State goals, trade-offs, and what must not change |
| Specification engineering | Put repeatable rules in `CLAUDE.md`, skills, `program.md` |

**Verification (Boris):** command output or CI status as evidence — not bare "done."

**`/goal` vs `/loop`:** provable finish in transcript → `/goal` (+ turn cap); waiting on CI/deploy/review → `/loop`.

For complex work run `/nate-situation-brief` first. When stuck: "What command proves done? What is the turn budget?"
