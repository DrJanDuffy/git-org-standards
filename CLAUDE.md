# CLAUDE.md

Project agent instructions. Claude Code reads this automatically each session.

## Behavioral Guidelines (Karpathy)

**Tradeoff:** Bias toward caution over speed. For trivial tasks, use judgment.

### Think Before Coding
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.

### Simplicity First
- Minimum code that solves the problem. Nothing speculative.
- No abstractions for single-use code.
- If you write 200 lines and it could be 50, rewrite it.

### Surgical Changes
- Touch only what you must. Match existing style.
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

### Goal-Driven Execution
Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"

For multi-step tasks, state a brief plan with verify checks per step.

## Boris Cherny Workflow (Claude Code)

1. **Plan mode first** — Use Plan mode (Shift+Tab×2) for harder tasks. Iterate on plan before executing.
2. **Verify output** — Give Claude a way to check its work (tests, browser, simulator — not lint alone). Prefer `.claude/skills/` verification loops when checks repeat ([guide](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills)). Ask for **evidence** (command + output), not "done."
3. **One job per loop** — Each `/loop` or routine handles one repetitive task with one exit check.
4. **One task per session** — Start fresh sessions for unrelated work. Use `/branch` or `--fork-session` to explore alternatives.
5. **CLAUDE.md is living docs** — Add anything Claude gets wrong repeatedly to this file (or a skill).
6. **Parallel worktrees** — Use `claude -w` for parallel sessions on different branches.
7. **Small PRs** — Target <400 lines changed. One logical change per PR.

### Scheduling (pick the simplest that fits)

- **`/goal`** — Verifiable end state in the current session; include turn/time cap in the condition ([docs](https://code.claude.com/docs/en/goal)).
- **`/loop`** — Recurring poll while the session stays open ([docs](https://code.claude.com/docs/en/scheduled-tasks)).
- **Cursor Automation / cloud tasks** — Durable schedules without a local machine; scope connectors and permissions tightly.

See [`docs/agent-loop-contract.md`](docs/agent-loop-contract.md) and human-owned [`program.md`](program.md) for org-wide replay rules.

## Git Workflow (2026 Best Practices)

- **Branching:** Trunk-based. Short-lived branches from `main`: `feature/`, `fix/`, `chore/`.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- **PRs:** Fill out the PR template. Squash merge to `main`. Delete branch after merge.
- **Never:** Force-push to `main`. Commit secrets (`.env`, credentials). Skip hooks unless explicitly asked.

## Nate's Prompting Patterns (Agentic Era)

**Context engineering > prompt polish.** Keep per-step context minimal; store durable decisions in repo docs, not bloated chat.

Four disciplines (2026): **prompt craft** · **context engineering** · **intent engineering** · **specification engineering**. Verification (tests/build/browser) is separate but mandatory. Use `/nate-situation-brief` before large work.

**Loop picker:** transcript-verifiable finish line → `/goal` with turn cap; external timetable (CI/deploy/review) → `/loop` (fixed interval or Claude-chosen delay).

When given ambiguous tasks, use goal-driven prompts:
```
Read this repo and session history. Analyze the exact intent and goals.
Write a /goal prompt with verifiable success criteria (transcript-checkable).
If unclear, ask clarifying questions before implementing.
```

For complex work, define success criteria upfront:
- What does "done" look like? (specific command exit codes, build artifacts, behavior checks)
- What should NOT change?
- What verification steps must pass?
- Who checks independently (advisor, subagent review, CI)?

## Project-Specific

<!-- Add repo-specific conventions below. Examples: -->
<!-- - Stack: Next.js 15, TypeScript, Tailwind -->
<!-- - Deploy: Vercel. Use `vercel build`, not `npm run build` -->
<!-- - Agent: Dr. Jan Duffy (never "Janet"). License S.0197614.LLC -->
