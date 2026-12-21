---
description: Nate four disciplines — situation brief before complex agentic work
---

Produce a situation brief before implementing. Map each section to a discipline:

## Situation (context engineering)
- Repo/project, trigger (bug, feature, maintenance), deploy/compliance constraints
- What files, skills, or docs should load for *this step only* (minimal window)

## Intent (intent engineering)
- Outcome the user actually wants; trade-offs if goals conflict
- What must NOT change (scope fence)

## Specification (specification engineering)
- Repeatable rules already in `CLAUDE.md`, skills, or `program.md` that apply
- Gaps → note what should be encoded after this task (living docs)

## Success criteria (verification — Boris)
- [ ] Check 1: command + expected exit/output (e.g. `vercel build` exits 0)
- [ ] Check 2: behavior or artifact (e.g. page renders, schema validates)
- [ ] Turn/time budget if using `/goal`

## Prompt craft (this session)
- One-sentence task statement for the implementer
- Open questions — ask before coding if answers change approach

## Recommended next step
Single best action: `plan-then-build`, `/verify-loop`, `/goal …`, or surgical fix.

Do not implement until success criteria are agreed.
