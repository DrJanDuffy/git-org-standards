# Agent loop contract (org-wide)

Last refreshed: 2026-12-17. Parent policy: [`program.md`](../program.md).

## Done contract (start every loop)

| Field | Content |
|-------|---------|
| Goal | One repetitive job or one measurable end state |
| Scope | Repo, branch, editable files, output destinations |
| Checks | Commands whose output appears in the transcript |
| Constraints | Security, fair housing, complexity budget, no-go actions |
| Budget | Turn/time/iteration/cost cap |
| Stop | Checks pass, cap reached, or capability missing |

## Scheduling (Claude Code + Cursor)

| Mechanism | When to use | Stops when |
|-----------|-------------|------------|
| **`/goal`** | Substantial work with verifiable end state in-session | Evaluator sees condition met/impossible, error, or turn cap in condition |
| **`/loop`** | Poll PRs, CI, deploys, queues while session is open | You cancel, work completes, or session ends |
| **Cursor Automation (cron)** | Durable weekly/org refresh without local machine | Run finishes per automation template |
| **Cloud/Desktop scheduled tasks** | Overnight or cross-session maintenance | Task definition + permission mode |

Evaluator models for `/goal` only read the **transcript** — write conditions like "`npm test` exits 0" not "tests pass" without a command.

## Boris Cherny (one job + verification)

1. **One repetitive job per loop** — one finish line, one schedule.
2. **Verification beats polish** — tests, build, browser, or app behavior; not lint-only theater.
3. **Encode fixes in CLAUDE.md/skills** when the same mistake repeats.
4. **Worktrees** for parallel agents on different branches.
5. **Auto mode** for unattended loops; keep human gates on destructive or live writes.

## Karpathy (autoresearch-shaped repos)

- Human edits **`program.md`** (policy); agent edits a **named surface** only.
- **Immutable eval** — metrics/tests the agent cannot change.
- **Fixed budget** per iteration; log attempts; keep improvements, revert failures.
- **Simplicity tie-breaker** — prefer deleting code when metrics hold.

## Nate (context engineering + prompting skills)

Long-running agents fail when the context **desk** fills with noise, not only when cross-session **library** memory is weak.

Four disciplines (2026 framing):

1. **Conversation** — chat-shaped Q&A (table stakes).
2. **Context engineering** — what enters the window each step (retrieve, chunk, summarize).
3. **Specification / intent** — what must not change; why the work exists.
4. **Evaluation** — observable pass/fail before accepting "done".

Use `.claude/commands/nate-situation-brief.md` before large agentic tasks.

## Maker / checker

Implementer runs checks; **checker** is separate: advisor review, subagent `/code-review`, or fresh session. Require **evidence** (command + output), not bare completion claims.