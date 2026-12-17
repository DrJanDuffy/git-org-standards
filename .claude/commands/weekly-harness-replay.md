---
description: Weekly org standards refresh — parallel sources, advisor check, push to main
---

Run the **Agent harness weekly replay** for `git-org-standards`:

1. Read human policy [`program.md`](../../program.md) — do not edit it.
2. **Parallel evidence pass:** Claude Code docs (`/goal`, scheduled tasks, best practices), Karpathy `autoresearch` program pattern, Nate Substack public framing, Boris loop articles (note if x.com returns 403).
3. Diff `templates/` against root copies of standards files; sync any drift.
4. Update `CLAUDE.md`, `AGENTS.md`, `.claude/LOOPS.md`, `docs/agent-loop-contract.md` only when sources justify a change; date-stamp in commit message.
5. Bump `.github/workflows` action versions when behind Dependabot majors.
6. **Advisor pass:** confirm scope, no speculative multi-repo edits, measurable done criteria met.
7. Commit (`chore(standards): weekly harness replay YYYY-MM-DD`) and push to `main`.

Report: files changed, sources + dates, CI/action versions, residual risks.