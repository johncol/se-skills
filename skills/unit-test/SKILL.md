---
name: unit-test
description: 'Write or update a small set of high-value unit tests for given files, components, or functions. Use when asked to add, update, or improve unit tests, or when a code change needs test coverage.'
argument-hint: 'Files, components, or functions to test, plus any behaviors to prioritize'
---

# Unit tests

Write the smallest set of tests that gives real confidence in the behavior that matters.

## Procedure

1. **Read the repo's testing guidance:** testing docs, `AGENTS.md`, instruction files, test config, and shared helpers. It wins over this skill, and so does a testing skill made for the repo.
2. **Find the existing tests** for the targets. Extend them and follow their patterns before creating new files or patterns.
3. **Choose the cases** ("What to test").
4. **Write the tests** ("How to write them").
5. **Validate.** Run the related tests, plus the linter and type check if the project has them, on the affected files. Fix what your changes broke.

## What to test

- Follow the 80-20 rule: pick the few cases that cover the most important behavior. Don't list every edge case unless the user asks.
- Test behavior, not implementation details. A refactor that keeps the behavior should not break a test.

## How to write them

- Clear arrange, act, assert flow. Same result on every run.
- Keep dependencies real when that gives more confidence. Mock only what is slow, external, or unpredictable.
- Reuse the repo's test helpers before writing new setup code.
- Keep it simple and avoid repetition, but don't build abstractions that a single test uses.
- Put shared constants and mock data at the bottom of the file, unless something reads them while the file loads (e.g. `describe.each`).

For JavaScript, TypeScript, and React:

- Use accessibility-first queries (`getByRole`, `getByLabelText`).
- Render real presentation components. Mock one only for a proven blocker.
- Remember that `jest.mock` and `vi.mock` are hoisted above imports; don't use variables in them that are not defined yet.
- Avoid `jest.requireActual` and `vi.importActual` on a barrel file. It loads everything the file exports and can cause circular imports.

## Report

- The behaviors now covered, and why they matter most.
- Lower-value cases skipped on purpose, if any.
- The result and scope of the tests, lint, and type check, and anything not run.
- If blocked, the blocker and the smallest next step.
