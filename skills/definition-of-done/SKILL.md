---
name: definition-of-done
description: 'Definition of done checklist for any coding task — typecheck, lint, tests, conventions, and manual validation via the running app. Use when finishing an implementation, before telling the user a task is complete, or when asked "is this done" / "are we done".'
argument-hint: 'None required.'
---

# Definition of Done

A coding task is not done until every item below is satisfied. Work through them in order before reporting completion.

## Checklist

1. **TypeScript passes** — the project's build/compile step succeeds (e.g. `tsc` reports no errors) for all touched files.
2. **Linter passes** — no new lint violations or warnings were introduced. Pre-existing violations unrelated to your change are not blocking.
3. **Existing unit tests pass, or were updated** — run every test file that imports or exercises the changed modules; if that cannot be determined quickly, let the user know which tests were run.
   - If existing tests cover the changed behavior, update them to reflect the new behavior.
   - If the modified code has no unit tests at all, add tests scoped only to what changed — do not backfill full coverage for untouched code.
4. **New tests for new behavior** — any newly added functionality gets its own tests.
5. **Code follows conventions** — apply the `/coding-conventions` skill.
6. **There's no dead code** — remove any code that is no longer used or reachable, as direct consequence of your change; dead code is noise that misleads readers.
7. **Manual validation with the running app** — once code changes are complete, start the app (with the repo's own start skill or dev command) and exercise the specific user flow you changed plus any directly adjacent flow it touches, confirming no console/server errors appear.
   - Skip this step only if the user explicitly says testing isn't needed or that they'll test it themselves.
   - If the app fails to start, report the startup error and the fact that manual validation could not be performed, rather than silently skipping this step or declaring the task done.

## Notes

- If any check fails because of your change, fix the underlying code and re-run the check before proceeding; do not report the task as done while any check you ran is failing.
- If a validation tool (compiler, linter, test runner) isn't configured in the project, skip that check and say so explicitly in your summary.
- If a test can't be made to pass without changing intended behavior, stop and report the conflict rather than deleting or weakening the test.
- Report which checklist items were actually run and which were skipped (and why) when declaring the task done.
