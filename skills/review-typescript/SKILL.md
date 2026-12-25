---
name: review-typescript
description: 'Review code changes for TypeScript: type-safety escapes (any, as, non-null), unvalidated I/O data, discriminated unions, derived types, narrowing and exhaustiveness, generics, inference and satisfies, module syntax, and tsconfig options, including TypeScript 6 and 7 changes. Use when asked to review TypeScript or types in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: TypeScript

Judge whether the change uses the right TypeScript tool for each job. Good types catch bugs, document intent, and stay easy to read and maintain.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at `.ts`, `.tsx`, `.mts`, `.cts`, and declaration files, and at `tsconfig*` files.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `typescript` in the nearest `package.json` or lockfile. The native compiler (7+) may be installed next to 6 under an alias, so check which one type-checks the code. Gates: `satisfies` 4.9; `const` type parameters and `verbatimModuleSyntax` 5.0; `using` 5.2; `NoInfer` 5.4; inferred type predicates and `isolatedDeclarations` 5.5; `rewriteRelativeImportExtensions` 5.7; `erasableSyntaxOnly` 5.8; `es2025` target and `Temporal` types 6.0.
   - Defaults that changed in 6.0: `strict` is `true`, `types` is `[]`, `module` is `esnext`, and `rootDir` is the folder of the `tsconfig.json`.
   - Deprecated in 6.0 and errors in 7.0: `target: es5`, `moduleResolution: node`, `node10`, or `classic`, `baseUrl`, `outFile`, `downlevelIteration`, `module: amd`, `umd`, or `systemjs`, `esModuleInterop: false`, and `module Foo {}` namespaces.
   - Config: the effective values in the nearest `tsconfig*.json` and its `extends`: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `isolatedModules`, `erasableSyntaxOnly`.
   - Lint: which `typescript-eslint` rules are enforced, and whether the type-aware ones run.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** types that hide a real mismatch or a possible runtime error. E.g. an `as` that asserts something false; `!` on a value that can be nullish; `any` or unvalidated data from I/O; a type predicate that returns `true` for the wrong type; a non-exhaustive union where a new member falls through silently; `strict` or one of its flags turned off; a `tsconfig` option the installed version rejects.
- **P2:** types weaker than they should be. E.g. a type duplicated instead of derived; optional fields instead of a discriminated union; `Function`, `object`, or `{}` where the shape is known; `@ts-ignore`; an unconstrained generic; `ignoreDeprecations` with no plan to remove it.
- **P3:** polish. E.g. a missing `import type`; `satisfies` or `as const` where it would help; an annotation that repeats the inferred type.

## Checklist

**Type safety escapes**
- No `any`. Use `unknown` and narrow, or a precise type.
- No `as` that hides a real mismatch, and no `as unknown as T`. Prefer narrowing, `satisfies`, or fixing the source type. `as const` is fine.
- No non-null `!` where the value can really be `null` or `undefined`.
- `@ts-expect-error` with a reason instead of `@ts-ignore`, and only when no type fix is possible.
- No `Function`, `Object`, `{}`, or `object` where a precise shape is known.

**Boundaries and external data**
- Data from I/O (fetch, storage, URL, `JSON.parse`, environment variables, third-party SDKs) is `unknown` until it is validated at runtime. It is not cast.
- Types come from the validation schema (e.g. `z.infer`) or from generated API types, not from a hand-written copy.
- Caught errors are `unknown` and narrowed before use.
- Exported types do not leak internal or third-party types that callers should not depend on.

**Modelling**
- Impossible states cannot be written: a discriminated union instead of several optional fields that only make sense together.
- Unions of string literals instead of `enum`, unless the repo uses enums. No `enum`, `namespace`, or parameter properties in code that Node runs directly by stripping types.
- Types derive from one source: `typeof`, `keyof`, indexed access, `ReturnType`, `Parameters`.
- Utility types (`Pick`, `Omit`, `Partial`, `Record`, `Readonly`, `NonNullable`) replace hand-written copies. `Omit` and `Pick` are not applied to a union directly, because they merge its members.
- `readonly` and `ReadonlyArray` mark data and parameters that must not be mutated.
- Optional (`x?: T`) and nullable (`x: T | undefined`) are used on purpose, not both by accident.
- Branded types for IDs or units where mixing them up is a real risk in the change.
- No type-level over-engineering: no deep conditional or mapped types where a simple type does the job.

**Narrowing and control flow**
- Narrowing uses `typeof`, `in`, `instanceof`, discriminants, or type predicates, not casts.
- Type predicates and assertion functions check everything they claim.
- A `switch` or `if` over a union is exhaustive, with a `never` check in the default branch.
- Array items and record keys that may be missing are handled, above all when `noUncheckedIndexedAccess` is off.
- `Object.keys()` results are not cast to `keyof T` when the object can hold extra keys.

**Inference and signatures**
- Local variables and simple returns are inferred. Exported functions have explicit signatures, as does anything where inference gives a wrong or wider type.
- `satisfies` checks an object against a type while keeping its literal type. `as const` is for literal tuples and lookup objects.
- Generics relate inputs to outputs and are constrained. No type parameter that is used once.
- `NoInfer` stops an argument from widening a generic, where that helps.
- Union parameters instead of overloads, unless the return type depends on the argument type.
- Functions passed where a `void` callback is expected do not return a promise that nobody handles.
- Template literal types only where they model a real string pattern.

**Modules and configuration**
- Type-only imports and exports use `import type` and `export type`.
- `module`, `moduleResolution`, `target`, and `lib` match where the code runs: `nodenext` for Node, `bundler` for bundled apps.
- On 6.0+, `types` lists the globals the code needs (e.g. `["node"]`), and `rootDir` is explicit when sources live elsewhere.
- Changes to `tsconfig` do not loosen checks or `exclude` files to make an error go away.
- Global augmentations (`declare global`, `declare module`) are narrow and live in one place.

## Out of scope

- Runtime behaviour that the types neither cause nor hide.

## Authoritative sources

Use only when unsure whether a rule applies:

- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- TypeScript release notes (version support): https://www.typescriptlang.org/docs/handbook/release-notes/overview.html
- TypeScript 6.0 and 7.0 announcements (defaults and removals): https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/ and https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
- TSConfig reference: https://www.typescriptlang.org/tsconfig/
- typescript-eslint rules: https://typescript-eslint.io/rules/
