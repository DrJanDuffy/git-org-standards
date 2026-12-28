# Boris Cherny Loop Patterns

Inspired by [@bcherny](https://x.com/bcherny) — turn recurring workflows into `/loop` + skills.  
Org contract: [`docs/agent-loop-contract.md`](../docs/agent-loop-contract.md) · Human policy: [`program.md`](../program.md)

## Four loop types (Anthropic, 2026)

| Type | When | Tooling |
|------|------|---------|
| Turn-based | You steer each prompt | Chat / plan mode |
| Goal-based | Verifiable done in transcript | `/goal` + turn cap |
| Time-based | Recurring or external clocks | `/loop`, scheduled tasks |
| Proactive | Event-driven triage | Monitor, webhooks, Cursor cron |

See [Getting started with loops](https://claude.com/resources/articles/getting-started-with-loops).

## Scheduling matrix (2026-12-28)

| Tool | Runs while | Needs machine on | Best for |
|------|------------|------------------|----------|
| `/loop 5m …` | Session open | Yes | PR/CI babysitting, deploy polling |
| `/loop` (no interval) | Session open | Yes | Claude picks 1m–1h delay from observed state |
| `/goal …` | Session open | Yes | Migrate/fix until transcript shows checks pass |
| Stop hook | Every turn in scope | Yes | Repo-wide guardrails; complements `/goal` |
| Cursor Automation cron | Cloud | No | Weekly standards refresh (`sync-standards.yml` aligns Mon 9am UTC) |
| Claude Cloud scheduled task | Anthropic cloud | No | Cross-repo maintenance without local clone |

### `/goal` vs `/loop` (quick pick)

- **Transcript-verifiable done** (tests exit 0, `git status` clean, Lighthouse score in log) → `/goal` with "or stop after N turns."
- **External clock** (CI, deploy, human review) → `/loop` with interval, or omit interval for dynamic pacing.
- **Durable without open session** → cloud/desktop scheduled task or Cursor Automation — not `/loop` alone.

When Monitor is available, prefer it over tight `/loop` polling for long-running external jobs (fewer wasted turns).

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
6. **Verification skills** — Hand-check steps become `.claude/skills/` or `/verify`; see [Anthropic verification loops guide](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills).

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