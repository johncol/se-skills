---
name: review-typescript
description: 'Review TypeScript changes for idiomatic, type-safe use of the type system: any/as/non-null, narrowing, discriminated unions, satisfies, generics, utility types, derived types, exhaustiveness, unknown at I/O boundaries, and more. Use when asked to review TypeScript or types in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: TypeScript

Review the changes for how well they use TypeScript. The goal is the right TypeScript tool or syntax for each job, so the types catch bugs, document intent, and stay easy to maintain.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only `.ts`, `.tsx`, `.mts`, `.cts`, `.d.ts`, and `tsconfig*` files.
2. Check what the repo supports before suggesting anything:
   - TypeScript version: the `typescript` version in the nearest `package.json` or lockfile. Never suggest syntax the version does not support (e.g. `satisfies` needs 4.9+, `NoInfer` needs 5.4+, `const` type parameters need 5.0+).
   - Compiler options in the nearest `tsconfig*.json` (and its `extends`): `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `isolatedModules`.
   - ESLint config: which `@typescript-eslint` rules are already enforced. Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `typescript` as the domain.

## Severity guide

- **P1:** types that hide a real mismatch or a possible runtime error: unsafe `as`, `!` on a value that can be nullish, `any` or unvalidated data from I/O, a non-exhaustive union where a new member silently falls through.
- **P2:** types weaker than they should be: duplicated instead of derived types, optional fields instead of a discriminated union, loose types, `@ts-ignore`, generics with no constraint.
- **P3:** polish: `import type`, `satisfies` or `as const` where they help, annotating vs inferring.

## Checklist

**Type safety escapes**
- No `any`. Use `unknown` and narrow, or a precise type.
- No unsafe `as` assertions that hide a real mismatch. Prefer narrowing, `satisfies`, or fixing the source type. `as const` is fine.
- No non-null `!` where the value can really be `null`/`undefined`. Narrow or handle the case.
- `@ts-expect-error` with a reason instead of `@ts-ignore`. No suppression when a type fix is possible.
- No loose types: `Function`, `Object`, `{}`, or `object` where a precise shape is known.

**Modelling**
- Make impossible states impossible: a discriminated union instead of several optional fields that only make sense together.
- Unions of string literals instead of `enum`, unless the repo uses enums.
- Derive types from a single source instead of duplicating them: `typeof`, `keyof`, indexed access, `ReturnType`, `Parameters`, `z.infer`, etc.
- Utility types (`Pick`, `Omit`, `Partial`, `Record`, `Readonly`, `NonNullable`, ...) where they express intent better than a hand-written copy.
- `readonly` / `ReadonlyArray` for data and parameters that must not be mutated.
- Branded types for IDs or values that must not be mixed up, when mixing them is a real risk in the change.

**Narrowing and control flow**
- Narrow with `typeof`, `in`, `instanceof`, discriminants, or type predicates (`x is T`), not with casts.
- Assertion functions (`asserts x is T`) for validation that throws.
- Exhaustive `switch`/`if` over unions, with a `never` check in the default branch.
- Data from I/O (fetch, storage, URL, `JSON.parse`, third-party SDKs) typed as `unknown` and validated at runtime before use, not cast.
- Safe index access: handle possibly missing array items and record keys, especially when `noUncheckedIndexedAccess` is off.

**Inference and signatures**
- Let TypeScript infer local variables and simple returns; annotate exported/public function signatures and anything where inference gives a wider or wrong type.
- `satisfies` to check an object against a type while keeping its literal type.
- `as const` for literal tuples and lookup objects.
- Generics only when they relate inputs to outputs; constrain them (`T extends ...`). No generic that is used once.
- `NoInfer` to stop an argument from widening a generic, where it helps.
- Union parameters instead of overloads, unless the return type depends on the argument type.
- Template literal types where they model a real string pattern.

**Modules**
- `import type` / `export type` for type-only imports and exports (required with `verbatimModuleSyntax`).

**Restraint**
- No type-level over-engineering: avoid deep conditional/mapped types when a simple type does the job. Types must stay readable.

## Out of scope

- Names of types, variables, and functions → `review-clean-code`. The *shape* of a type stays here.
- General code structure, duplication of logic, and complexity → `review-clean-code`.
- Framework behaviour (React hooks rules, rendering) → `review-react`. Typing of framework APIs (props, refs, event types) stays here.
- Accessibility behaviour of ARIA and event props → `review-a11y`. Their typing stays here.
- Runtime JavaScript semantics (async, errors, built-ins, modules) → `review-javascript`. Their typing stays here.
- Anything the repo's `@typescript-eslint` config already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- TypeScript release notes (version support): https://www.typescriptlang.org/docs/handbook/release-notes/overview.html
- typescript-eslint `strict-type-checked` rules: https://typescript-eslint.io/users/configs#strict-type-checked
