---
name: definition-of-done
description: 'Definition of done checklist for any coding task: type check, lint, tests, conventions, dead code, and manual validation in the running app. Use when finishing an implementation, before telling the user a task is complete, or when asked "is this done" or "are we done".'
---

# Definition of done

A coding task is done when every item below passes or has a stated reason to be skipped. Work through them in order.

## Checklist

1. **Types and build.** The project's type check or compile step reports no errors in the touched files.
2. **Lint.** The change adds no new violations or warnings. Existing ones don't block.
3. **Tests.** Changed and new behavior is covered, and the related tests pass. Use the `/unit-test` skill to write or update them, and include its results in your report.
   - Run every test file that exercises the changed modules. If you can't tell which ones quickly, run the closest ones and say which.
   - Update existing tests to match the new behavior.
   - If the changed code has no tests, add them only for what changed.
4. **Conventions.** The change follows the `/coding-conventions` skill.
5. **No dead code.** Remove code that your change left unused or unreachable.
6. **Manual app validation.** Start the app with the repo's start skill or dev command. Try the flow you changed and the flows right next to it, and confirm there are no console or server errors.
   - Skip it when the request says so, or when there is nothing to try in an app (docs, tests, or tooling changes, or a repo without an app).
   - If the app doesn't start, report the error and say that this item was not validated.

## When a check fails

- If your change caused it, fix the code and run the check again. Don't report the task as done while a check fails because of your change.
- If a test can only pass by changing the intended behavior, stop and report the conflict. Don't delete or weaken the test.
- If the project doesn't have the tool (compiler, linter, test runner), skip the check.

## Report

List the items that ran with their results, and the ones skipped with the reason.
