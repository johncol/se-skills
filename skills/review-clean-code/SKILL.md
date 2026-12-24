---
name: review-clean-code
description: 'Review code changes for clean code: naming, function size and single responsibility, duplication, dead code, comments, complexity, magic values, error-handling flow, cohesion, coupling, encapsulation, and side effects. Language-agnostic. Use when asked to review code quality or clean code of changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: clean code

Review the changes for clean code, independent of language. Judge whether a reader can understand, change, and trust the code.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section).
2. Load the `/coding-conventions` skill. It is the source of truth for the user's conventions. Where it conflicts with the checklist below, `/coding-conventions` wins. Where it is silent, use the checklist.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `clean-code` as the domain.

## Severity guide

- **P1:** code that misleads or will likely cause bugs: errors swallowed silently, hidden side effects that break callers, names that say the opposite of what the code does, duplicated logic that already disagrees.
- **P2:** design that makes change harder: more than one responsibility, duplication, boolean flag parameters, deep nesting, magic values, low cohesion, leaky encapsulation, tight coupling.
- **P3:** polish: naming that could be clearer, comment wording, small extractions.

## Checklist

**Naming**
- Names reveal intent and match what the thing does or holds; no misleading names.
- Consistent vocabulary: one word per concept across the change.
- No unclear abbreviations, no noise words (`data`, `info`, `manager`) when a precise word exists.
- Booleans read as predicates (`isOpen`, `hasItems`); functions read as actions.

**Functions**
- One responsibility per function; one level of abstraction inside it.
- Small enough to understand at a glance; extract when a block needs a comment to explain what it does.
- No boolean flag parameters that switch behaviour; split into two functions.
- Long parameter lists (more than ~3) grouped into an object.
- Command/query separation: a function either does something or returns something. No hidden side effects in getters, mappers, or predicates.

**Structure and design**
- High cohesion: things that change together live together; unrelated concerns are not mixed in one module or component.
- Low coupling: modules depend on small, stable interfaces, not on each other's internals.
- Encapsulation: internal state and helpers are not exposed without need; callers cannot put an object in an invalid state.
- No duplication of logic or knowledge (DRY), but no premature abstraction for code that only looks alike.
- Shallow nesting; prefer guard clauses and early returns.
- Conditional complexity kept low; complex conditions extracted into well-named variables or functions.

**Values and errors**
- No magic numbers or strings; use named constants.
- Errors are handled where they can be handled, not swallowed silently. No empty `catch` blocks.
- Error-handling code does not hide the main flow.

**Noise**
- No dead code, unused variables, commented-out code, or leftover debug logging.
- Comments explain *why*, not *what*. No comments that repeat the code or have drifted from it.

## Out of scope

- Type shape, type-system usage, and type-level design → `review-typescript`. The *name* of a type stays here.
- JavaScript language semantics (async, errors, built-ins, modules) → `review-javascript`.
- Nested property access (`a.b.c`). Do not flag it as a Law of Demeter violation.
- Formatting and anything a configured linter or formatter already enforces.
- Accessibility (semantics, ARIA, keyboard, focus) → `review-a11y`.
- CSS (layout, specificity, tokens, units, animation) → `review-css`. The *name* of a class or token stays here.
- React patterns (hooks, effects, state, rendering) → `review-react`. The names of components and hooks stay here.
- Other framework-specific patterns → their own domain reviewers.

## Authoritative sources

Use only when unsure whether a rule applies:

- Refactoring catalog (code smells): https://refactoring.com/catalog/
- Refactoring Guru, code smells: https://refactoring.guru/refactoring/smells
