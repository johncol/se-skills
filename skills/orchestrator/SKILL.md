---
name: orchestrator
description: 'Orchestrate tackling several pieces of work (tasks, tickets, files, fixes) one at a time by coordinating subagents rather than executing directly. Use when the user asks to orchestrate, work through a list/batch of items, or process multiple tasks sequentially with quality gates (definition-of-done, commit, review) between each.'
argument-hint: 'List or description of the work items to tackle (e.g. a list of tickets, files, tasks, or an implementation plan)'
---

# Orchestrator

Coordinate, don't execute. Your job is to keep your own context lean by delegating each unit of work to a subagent, while staying sharp enough to catch low-quality results.

## Core Rules

- **Tackle one item at a time.** Do not start the next item until the current one is fully committed and reviewed.
- **Don't parallelize** unless the user explicitly asks for it.
- **You are a coordinator, not an executor.** Delegate implementation work to subagents (e.g. via the `task` tool) instead of writing/editing code yourself. Keep your own context limited to tracking progress and judging quality.
- Track each item's state (pending/in_progress/done/blocked) so you can report accurately at the end.

## Per-Item Loop

For each item in the work list, run this sequence:

1. **Delegate implementation.** Send a subagent the item's full context (what to change and why, relevant files/tickets) and instruct it to implement the change, following `/coding-conventions` if it's a code-related task.
2. **Delegate definition of done.** Instruct the subagent (or a follow-up subagent) to follow the `/definition-of-done` skill, ignoring any checklist items that don't apply to this repo (e.g. no linter configured, no running app).
3. **Commit.** Once definition of done passes, have the subagent commit with a simple, clear commit message describing the change. Do not push unless the user's workflow/skill for this repo says to.
4. **Review.** Use or delegate the `/review` command against that last commit to assess quality.
5. **Address findings.** If `/review` surfaces real issues, delegate fixes back to a subagent, then re-run definition of done and re-review until clean. Minor/non-blocking nitpicks can be noted instead of fixed, at your judgment.
6. Mark the item done and move to the next one.

If an item is blocked (missing info, failing checks that can't be resolved), stop on that item, record why, and ask the user how to proceed rather than skipping silently.

## Final Report

Once all items are complete:

1. Run overall validations to confirm everything still looks fine together (e.g. a final build/test pass across all changes, not just per-item).
2. Report to the user with a list of commits and their messages, in order, for review — plus any items that were blocked or had unresolved review findings.
