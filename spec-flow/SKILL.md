---
name: spec-flow
description: Run large work through a written spec - spec-writer drafts an ordered task list, then each task is dispatched to implementer/analyzer, reviewed, and committed. Use without being asked when the work needs four or more implementation tasks, design decisions that span modules, starts a new project, or will not fit in one context; do smaller work directly, without a spec. Also holds the recovery steps for a delegated task that stalls or fails.
---

# Spec flow

## Steps

1. Make sure `.claude/` is git-ignored. `spec-writer` assumes it and cannot
   edit `.gitignore`.
2. Have `spec-writer` write the spec, passing any decisions already settled
   with the user.
3. For each task in order, dispatch the agent its `Agent:` field names.
   - `implementer`: then `reviewer` if the change is non-trivial, then
     `implementer` again to apply review fixes. Do the task yourself instead
     when it is a few edits in one file: a dispatch costs a fresh context and
     several minutes, which is more than such an edit takes.
   - `analyzer`: write its findings into the spec (or pass them to the
     dependent task) so later tasks can use them. If it left a probe patch
     that a later task needs, name the patch in that task's prompt.
4. Commit after each task with the `atomicity-commit` skill.

Track progress and deferred decisions in `./.claude/TASKS.md` as described
under "Long runs" in the user's CLAUDE.md.

## When a task does not converge

- A subagent stops without its final report (turn limit): count it as a
  failed attempt and pass whatever it left to the next dispatch.
- `analyzer` reports a `Tree:` line that differs from the start: restore the
  tree before the next dispatch.
- `implementer` returns `BLOCKED` or `reviewer` returns `ESCALATE`: the spec
  is wrong. Have `spec-writer` revise it (or, without a spec, revise the task
  description yourself).
- `implementer` fails the same task twice: run `analyzer` once with both
  failure reports, then re-dispatch with its findings. If it still fails, the
  task is too large; have `spec-writer` split it.
