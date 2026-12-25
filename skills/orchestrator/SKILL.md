---
name: orchestrator
description: 'Work through several pieces of work (tasks, tickets, files, fixes) one at a time by delegating each to a subagent, with quality gates between them: definition of done, commit, and review. Use when asked to orchestrate, to work through a list or batch of items, or to process several tasks in sequence with checks between them.'
argument-hint: 'The work items (tickets, files, tasks, or an implementation plan), plus any rules for all of them'
---

# Orchestrator

Coordinate, don't implement. Subagents do the work, so your own context stays small and you can judge the results.

## Rules

- **One item at a time.** Finish every step for an item before starting the next. Work in parallel only if the user asks for it.
- **Delegate all edits,** including small fixes.
- **Track each item** as pending, in progress, done, or blocked.
- **The request wins.** Rules that come with the request override the steps below, e.g. how to commit, which checks to skip, or no review. Pass them on to every subagent they affect.
- **Commit locally, never push,** unless the request says otherwise. If the request or the repo's guidance says not to commit, leave the changes in the working tree. Use changed files in place of commits below, and tell each subagent which changes were already there.

## For each item

1. **Implement.** Start a `general-purpose` subagent with the `task` tool. It can't see this conversation, so give it the full context: what to change and why, the relevant files or tickets, and the rules that apply. For code, tell it to:
   - follow the `/coding-conventions` skill,
   - run the `/definition-of-done` skill when finished,
   - commit once that passes, with a message that follows the `/writing-style` skill ("Commit messages"),
   - return the commit hash, the checks it ran with their results, and anything it left undone.
2. **Check the result.** Read the diff and confirm that it matches the item and that the reported checks passed. If not, send it back once to the same subagent with what is missing. If it still falls short, treat the item as blocked.
3. **Review.** Start a `code-review` subagent with the item's intent and its commit.
4. **Fix once.** If the review found bugs or clear quality problems, send them to the implementing subagent to fix, run `/definition-of-done`, and commit as a new commit. Then review the fix once. Don't start another round; keep what is left, including nitpicks, for the report.
5. **Close the item** and move to the next one.

If an item is blocked (missing information, or a check that can't be fixed), stop, say why, and ask the user how to proceed.

## Report

When every item is closed, run the build and tests once over all the changes together. Then list:

- the commits in order, with their messages,
- the result of that final run,
- blocked items and review findings left open.
