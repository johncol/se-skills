---
name: review-clean-code
description: 'Review code changes for clean code: naming, function size and single responsibility, duplication, cohesion and coupling, simplicity, error handling and logging, compatibility of public contracts, testability and test quality, dead code, and comments. Language-agnostic. Use when asked to review code quality or clean code in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: clean code

Judge whether a reader can understand, change, and trust the code, in any language. Good code says what it does, does one thing at a time, and is as simple as the problem allows.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at source code and tests in any language, including scripts.
2. **Check what the repo uses** before suggesting anything:
   - Conventions: read the `coding-conventions` skill. It holds the user's conventions, so it wins where it conflicts with the checklist. Use only its rules for code; skip its steps for finishing a task, because you are read-only.
   - Config: existing helpers, constants, error types, and folder structure near the change. Suggest reusing them before writing new ones.
   - Lint: complexity, unused code, magic number, and naming rules already enforced.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** code that misleads or will likely cause bugs. E.g. an error swallowed silently; a hidden side effect that breaks callers; a name that says the opposite of what the code does; duplicated logic that already disagrees; a breaking change to a public contract with no migration; secrets or personal data in logs.
- **P2:** design that makes change harder. E.g. more than one responsibility; duplicated logic; a boolean flag parameter; deep nesting; a magic value; leaky encapsulation; an abstraction nobody needs yet; new behaviour with no test.
- **P3:** polish. E.g. a name that could be clearer; comment wording; a small extraction; a `TODO` with no owner or ticket.

## Checklist

**Naming**
- Names reveal intent and match what the thing does or holds. No misleading names.
- One word per concept across the change, matching the words the codebase already uses.
- No unclear abbreviations, and no noise words (`data`, `info`, `manager`) when a precise word exists.
- Booleans read as positive predicates (`isOpen`, `hasItems`). Functions read as actions.
- Units and formats are in the name or type when they are easy to confuse (`timeoutMs`, `priceInCents`).

**Functions**
- One responsibility per function, and one level of abstraction inside it.
- Small enough to understand at a glance. A block that needs a comment to say what it does is extracted.
- No boolean parameters that switch behaviour; split into two functions.
- More than about three parameters are grouped into an object.
- A function either does something or returns something. No hidden side effects in getters, mappers, or predicates.
- Inputs are not mutated unless the name says so.

**Structure and design**
- High cohesion: things that change together live together, and unrelated concerns are not mixed in one module or component.
- Low coupling: modules depend on small, stable interfaces, not on each other's internals. Dependencies point one way, with no cycles.
- Encapsulation: internal state and helpers are not exposed without need, and callers cannot put an object in an invalid state.
- No duplicated logic or knowledge, and no reimplementation of a helper the repo already has. Code that only looks alike is not merged early.
- No hidden call order (`init()` must run before `use()`) that the API does not enforce.
- The change fits the patterns that sibling modules use.

**Simplicity**
- Shallow nesting, with guard clauses and early returns. Complex conditions are extracted into well-named variables or functions.
- No speculative parameters, options, layers, or abstractions added for later.
- No clever code where plain code does the job.
- No magic numbers or strings; use named constants.

**Errors and logging**
- Errors are handled where something useful can be done, and never swallowed silently.
- Errors carry context: the operation, the identifiers, and the original cause.
- Each failure is logged once, not logged and rethrown at every level. Logs hold no secrets or personal data.
- Error handling does not hide the main flow.

**Compatibility**
- Changes to public APIs, events, config, and stored data stay backward compatible, or the break is explicit and every caller is updated.
- Feature flags and temporary shims have a clear removal condition.

**Tests and testability**
- New or changed behaviour has tests, and a bug fix has a test that would fail without it.
- Tests assert outcomes, not implementation details. Each covers one behaviour, says so in its name, and shares no hidden state.
- Clock, randomness, network, and file access can be replaced in tests.

**Noise**
- No dead code, unused variables, commented-out code, or leftover debug logging.
- Comments explain why, not what. They match the code, and workarounds link to the issue they work around.
- New `TODO` and `FIXME` comments name an owner or ticket.

## Out of scope

- Nested property access (`a.b.c`). Do not flag it as a Law of Demeter violation.
- Formatting.

## Authoritative sources

Use only when unsure whether a rule applies:

- Refactoring catalog: https://refactoring.com/catalog/
- Refactoring Guru, code smells: https://refactoring.guru/refactoring/smells
- Google engineering practices, what to look for in a review: https://google.github.io/eng-practices/review/reviewer/looking-for.html
- OWASP Logging Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
