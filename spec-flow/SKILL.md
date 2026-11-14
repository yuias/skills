---
name: spec-flow
description: Run large work through a written spec - spec-writer drafts an ordered task list, then each task is dispatched to implementer/analyzer, reviewed, and committed. Use without being asked when the work needs design decisions, touches many files or modules, starts a new project, or will not fit in one context; when unsure whether the work is that large, use it. Also holds the recovery steps for a delegated task that stalls or fails.
---

# Spec flow

## Steps

1. Make sure `.claude/` is git-ignored. `spec-writer` assumes it and cannot
   edit `.gitignore`.
2. Have `spec-writer` write the spec, passing any decisions already settled
   with the user.
3. For each task in order, dispatch the agent its `Agent:` field names.
   - `implementer`: then `reviewer` if the change is non-trivial, then
     `implementer` again to apply review fixes.
   - `analyzer`: write its findings into the spec (or pass them to the
     dependent task) so later tasks can use them.
4. Commit after each task with the `atomicity-commit` skill.

Track progress and deferred decisions in `./.claude/TASKS.md` as described
under "Long runs" in the user's CLAUDE.md.

## When a task does not converge

- A subagent stops without its final report (turn limit): count it as a
  failed attempt and pass whatever it left to the next dispatch.
- `analyzer` returns `Instrumentation needed`: have `implementer` add it,
  then rerun `analyzer`.
- `implementer` returns `BLOCKED` or `reviewer` returns `ESCALATE`: the spec
  is wrong. Have `spec-writer` revise it (or, without a spec, revise the task
  description yourself).
- `implementer` fails the same task twice: run `analyzer` once with both
  failure reports, then re-dispatch with its findings. If it still fails, the
  task is too large; have `spec-writer` split it.
