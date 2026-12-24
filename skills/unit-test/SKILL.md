---
name: unit-test
description: Generate or update high-value unit tests for requested files, components, or functions in the current repo
argument-hint: Files/components/functions to test and any priority behaviors
---

Create or update unit tests for the files, components, or functions the user requested.

Before writing, read the repo's testing guidance (testing docs, `AGENTS.md`, instruction files), test config, and shared test helpers. Repo guidance, including any repo-specific testing skill, wins over this one.

Execution requirements:

1. Identify the exact targets from the user request and locate existing tests first.
2. Prefer extending existing test files/patterns over creating brand-new patterns.
3. Apply quality-first test design inspired by Koskela, Khorikov, and Osherove:

- Test behavior, not implementation details
- Optimize for confidence, readability, and maintainability
- Write deterministic tests with clear arrange/act/assert flow
- Prefer meaningful behavior slices over exhaustive combinatorics
- Avoid brittle tests tightly coupled to internals

4. Follow the 80-20 rule:

- Select the smallest high-value set of cases that covers the most important behavior paths
- Do not attempt comprehensive edge-case enumeration unless the user explicitly asks

5. Apply practical style rules:

- If constants and mock data can be placed at the bottom of the test file, place them there
- Do not mock every dependency; keep dependencies real when it better validates correctness
- Reuse the repo's test helpers before writing custom test scaffolding
- Apply DRY and KISS; avoid abstraction for single-use test code

6. For JavaScript, TypeScript, and React tests:

- Use accessibility-first queries
- Render real presentation components; mock them only for a proven blocker
- Keep mock ordering and hoisting safe (`jest.mock`, `vi.mock`)
- Watch barrel files: `jest.requireActual` or `vi.importActual` on a barrel loads everything it exports and can cause circular imports

7. Validate before finishing:

- Run linting for changed files or the smallest relevant scope and fix issues introduced by your changes
- Ensure TypeScript correctness for the affected scope (no new type errors from your edits)
- Run relevant tests and confirm they pass (at minimum the touched/related test files)
- If full-scope validation is too expensive, run targeted validation first and clearly report what was and was not run

Output requirements:

- Implement the test changes directly in the workspace when possible
- Briefly summarize what behaviors are now covered and why these are the highest-value tests
- List intentionally skipped lower-value cases (if any) so tradeoffs are explicit
- Report validation results for linting, type checking, and tests (pass/fail and scope)
- If blocked, state the blocker and propose the minimal next action
