# Git Org Standards

Centralized Git/GitHub best practices for **DrJanDuffy** repositories.

Based on:
- **Boris Cherny** ([@bcherny](https://x.com/bcherny)) — Claude Code loops, hooks, parallel worktrees, Plan mode
- **Andrej Karpathy** — Surgical changes, goal-driven execution, verifiable success criteria
- **Nate B. Jones** ([Substack](https://natesnewsletter.substack.com/)) — Production-grade prompting patterns
- **2026 Git workflow** — Trunk-based dev, Conventional Commits, GitHub Flow, small PRs

## What's Included

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Agent instructions (Karpathy + Boris + Nate patterns) |
| `AGENTS.md` | Cursor/Codex/Copilot agent reference |
| `CONTRIBUTING.md` | Branch naming, commits, PR workflow |
| `.github/workflows/ci.yml` | Lint, test, standards validation |
| `.github/pull_request_template.md` | PR checklist |
| `.claude/commands/` | Boris-style loops: `/babysit`, `/pr-pruner`, etc. |
| `.claude/LOOPS.md` | Loop design guide |
| `program.md` | Human-owned Karpathy-style policy (weekly replay) |
| `docs/agent-loop-contract.md` | Org-wide loop + verification contract |
| `.pre-commit-config.yaml` | Secret detection, commitlint, formatting |
| `commitlint.config.mjs` | Conventional Commits enforcement |

## Apply to All Repos

```powershell
# Dry run (safe — no pushes)
.\scripts\apply-standards.ps1 -DryRun

# Apply to all repos (additive only, no branch rename)
.\scripts\apply-standards.ps1

# Single repo
.\scripts\apply-standards.ps1 -Repo centennialhillshomesforsale

# Use local clones instead of temp dir
.\scripts\apply-standards.ps1 -LocalRoot C:\Users\geneb\projects

# DANGER: rename master→main (update Vercel prod branch first!)
.\scripts\apply-standards.ps1 -RenameBranches
```

## Global Git Config

```powershell
# Safe settings (default branch, fetch prune, aliases)
.\scripts\setup-global-git.ps1

# Verify GPG signing before enabling
.\scripts\verify-gpg-signing.ps1
.\scripts\setup-global-git.ps1 -EnableSigning
```

## Boris Cherny Loops (Claude Code)

```bash
/loop 5m /babysit              # Shepherd PRs to production
/loop /post-merge-sweeper      # Fix missed review comments
/loop 1h /pr-pruner            # Close stale PRs
/goal all tests pass and lint is clean
```

## Customize Per Repo

After applying, edit the `## Project-Specific` section in each repo's `CLAUDE.md`.

## Weekly harness replay

Cursor automation **Agent harness weekly replay** (Mondays 09:00 UTC) refreshes this repo via `program.md` + `/weekly-harness-replay`. Aligned GitHub schedule: `.github/workflows/sync-standards.yml`.

## Sources

Last parallel refresh: **2026-12-28** (Claude Code docs, Anthropic loops + verification-skills articles, Karpathy `autoresearch`, Nate four-disciplines excerpts; direct `x.com` profile fetch may 403 — use indexed links below).

- [Claude Code `/goal`](https://code.claude.com/docs/en/goal) · [scheduled tasks / `/loop`](https://code.claude.com/docs/en/scheduled-tasks) · [best practices](https://code.claude.com/docs/en/best-practices)
- [Getting started with loops (Anthropic)](https://claude.com/resources/articles/getting-started-with-loops)
- [Building verification loops with skills (Anthropic)](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills)
- [Boris Cherny 15 tips (Mar 2026)](https://x.com/bcherny/status/2038454336355999749)
- [Karpathy autoresearch program.md](https://github.com/karpathy/autoresearch/blob/master/program.md)
- [Karpathy Guidelines](https://github.com/forrestchang/andrej-karpathy-skills)
- [Karpathy LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Nate four disciplines (Substack, Feb 2026)](https://natesnewsletter.substack.com/p/prompting-just-split-into-4-different) · [video](https://www.natebjones.com/videos/prompting-four-skills)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
