# Boris Cherny Loop Patterns

Inspired by [@bcherny](https://x.com/bcherny) — turn recurring workflows into `/loop` + skills.  
Org contract: [`docs/agent-loop-contract.md`](../docs/agent-loop-contract.md) · Human policy: [`program.md`](../program.md)

## Scheduling matrix (2026-12)

| Tool | Runs while | Needs machine on | Best for |
|------|------------|------------------|----------|
| `/loop 5m …` | Session open | Yes | PR/CI babysitting, deploy polling |
| `/goal …` | Session open | Yes | Migrate/fix until tests + lint green |
| Cursor Automation cron | Cloud | No | Weekly standards refresh (`sync-standards.yml` aligns Mon 9am UTC) |
| Claude Cloud scheduled task | Anthropic cloud | No | Cross-repo maintenance without local clone |

## Recommended Loops

Run these in Claude Code from the repo root:

```bash
# Shepherd PRs to production (every 5 min)
/loop 5m /babysit

# Address missed code review comments (Claude picks interval if omitted)
/loop /post-merge-sweeper

# Close stale PRs (hourly)
/loop 1h /pr-pruner

# Verify until green
/loop 30m /verify-loop

# SEO drift on real estate sites (daily)
/loop 1d /seo-audit-loop

# Goal-driven: transcript-verifiable (include turn cap in condition)
/goal all tests pass and lint is clean, or stop after 20 turns

# Situation brief before large work (Nate 4-level prompting)
# /nate-situation-brief  — run once before /goal or /loop fan-out
```

## Loop Design Principles

1. **One job** — One repetitive task, one exit check (Boris Cherny).
2. **Iteration > perfection** — Failed verification informs the next attempt.
3. **Verifiable exit** — `/goal` conditions must be provable from transcript output (test exit codes, `gh pr checks`, build logs).
4. **Safety nets** — Turn caps in `/goal` text; permission allowlists in `.claude/settings.json` for unattended `/loop`.
5. **Living docs** — Repeated mistakes → update `CLAUDE.md` or a skill, not one-off chat reminders.

## Karpathy-style repo loops

For research or migration sprints, add a repo-local `program.md`:

- Agent edits only named files (e.g. `train.py` equivalent).
- Eval scripts and fixtures are read-only.
- Fixed time/metric per iteration; log results; revert non-wins.

See [karpathy/autoresearch](https://github.com/karpathy/autoresearch/blob/master/program.md).

## Creating Custom Loops

1. Write a skill in `.claude/skills/<name>/SKILL.md` (optional)
2. Create a slash command in `.claude/commands/<name>.md`
3. Schedule with `/loop <interval> /<name>`

Example intervals: `5m`, `30m`, `1h`, `1d` (sub-minute rounded up to cron minutes per Claude Code docs).

## Hooks for Deterministic Behavior

Configure in `.claude/settings.json`:

| Hook | Use case |
|------|----------|
| `SessionStart` | Load context, run `git status` |
| `PreToolUse` | Log bash commands |
| `PostToolUse` | Auto-format after Write/Edit |
| `Stop` | Poke agent to continue if work incomplete |

See [Claude Code hooks docs](https://code.claude.com/docs/en/hooks).