# Agent loop contract (org-wide)

Last refreshed: 2026-12-28. Parent policy: [`program.md`](../program.md).

## Done contract (start every loop)

| Field | Content |
|-------|---------|
| Goal | One repetitive job or one measurable end state |
| Scope | Repo, branch, editable files, output destinations |
| Checks | Commands whose output appears in the transcript |
| Constraints | Security, fair housing, complexity budget, no-go actions |
| Budget | Turn/time/iteration/cost cap |
| Stop | Checks pass, cap reached, or capability missing |

## Four loop types (Anthropic delegation ladder)

| Type | Trigger | Stop | Primitive | Best for |
|------|---------|------|-----------|----------|
| Turn-based | User prompt | Agent judges done or blocked | Chat / agentic turn | Short, one-off work |
| Goal-based | `/goal` in session | Condition met, impossible, error, or turn cap in condition | `/goal` or Stop hook | Migrations, acceptance criteria, measurable finish lines |
| Time-based | Interval or schedule | You cancel or external job completes | `/loop`, cloud/desktop tasks | PR babysitting, deploy polls, recurring reports |
| Proactive | Event (webhook, inbox, monitor) | Handler completes or caps | Monitor, automations, GitHub Actions | Triage streams without a human in the loop |

Start with the simplest type; escalate only when the job repeats or needs unattended turns.

## Scheduling (Claude Code + Cursor)

| Mechanism | When to use | Stops when |
|-----------|-------------|------------|
| **`/goal`** | Substantial work with verifiable end state in-session | Evaluator sees condition met/impossible, error, `/goal clear`, or turn cap in condition |
| **`/loop`** | Poll PRs, CI, deploys, queues while session is open | You cancel (Esc), work completes, or session ends |
| **Stop hook** | Every session in hook scope; deterministic or model-evaluated checks | Your script/prompt decides whether another turn is required |
| **Cursor Automation (cron)** | Durable weekly/org refresh without local machine | Run finishes per automation template |
| **Cloud/Desktop scheduled tasks** | Overnight or cross-session maintenance without open session | Task definition + permission mode; cloud min interval often 1h |

**Picker (2026-12):** Finish line provable in the transcript → `/goal`. Something outside the session changes on its own timetable (CI, deploy, review) → `/loop` (fixed interval if timing matters; omit interval for Claude-chosen pacing). On supported builds, **Monitor** can replace polling for event-driven waits.

Evaluator models for `/goal` only read the **transcript** — write conditions like "`npm test` exits 0" not "tests pass" without a command. Include constraints that must hold on the way ("no changes outside `src/foo`"). Bound runtime with "or stop after N turns" in the condition text.

## Boris Cherny (one job + verification)

1. **One repetitive job per loop** — one finish line, one schedule.
2. **Verification beats polish** — run the product (simulator, browser, Docker), not lint-only theater; encode manual QA as [verification skills](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills) (standalone, embedded, or chained).
3. **Encode fixes in CLAUDE.md/skills** when Claude errs — do not re-prompt the same correction in chat.
4. **Worktrees** for parallel agents on different branches.
5. **Auto mode** for unattended loops; keep human gates on destructive or live writes.
6. **Talk to routines** — `/loop` + slash commands/skills carry prompts; the human defines the loop, not every turn.

## Karpathy (autoresearch-shaped repos)

- Human edits **`program.md`** (policy); agent edits a **named surface** only.
- **Immutable eval** — metrics/tests the agent cannot change.
- **Fixed budget** per iteration; log attempts; keep improvements, revert failures.
- **Simplicity tie-breaker** — prefer deleting code when metrics hold.

## Nate (four prompting disciplines + verification)

Long-running agents fail when the per-step context window fills with noise; durable **library** memory (repo docs, skills, `program.md`) carries what the chat cannot.

Four disciplines ([public Nate framing](https://www.natebjones.com/videos/prompting-four-skills), 2026):

1. **Prompt craft** — synchronous session instructions; iterate on wording when output is wrong.
2. **Context engineering** — curate tokens each step: system prompts, tools, retrieved docs, history (the other ~99% of what the model sees).
3. **Intent engineering** — encode goals, trade-offs, and decision boundaries so agents act on purpose, not vibes.
4. **Specification engineering** — durable specs (commands, `program.md`, skills) that survive across sessions.

**Evaluation** (Boris / Anthropic) sits across all four: tests, build, browser, or hooks — observable pass/fail before "done."

Use `.claude/commands/nate-situation-brief.md` before large agentic tasks.

## Maker / checker

Implementer runs checks; **checker** is separate: advisor review, subagent `/code-review`, or fresh session. Require **evidence** (command + output), not bare completion claims.