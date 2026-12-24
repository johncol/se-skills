---
name: review-javascript
description: 'Review code changes for JavaScript: async and promises, error handling, language semantics and built-ins, modules (ESM and CJS), language-level security (prototype pollution, dynamic code, unsafe randomness), Node runtime usage, and compatibility with the repo targets. Use when asked to review JavaScript in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: JavaScript

Judge the language-level correctness of JavaScript logic: promises, errors, semantics, built-ins, modules, and runtime use. Good code handles every failure, uses the built-ins the targets support, and never leaves a promise or an error unhandled.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only JavaScript logic: `.js`, `.jsx`, `.mjs`, `.cjs` files, and the runtime logic (not the types) in `.ts` and `.tsx` files.
2. Check what the repo supports before suggesting anything:
   - Targets: `browserslist` in `package.json` or `.browserslistrc`, `engines.node`, `.nvmrc` or `.node-version`, and the Node versions in CI. Never suggest a feature the lowest target does not support (e.g. `toSorted` needs Node 20+ and Safari 16+).
   - Transpile and polyfills: Babel or SWC targets and `core-js`. Syntax (`??`, `?.`) is transpiled; APIs (`toSorted`, `Object.groupBy`) need a polyfill or they fail at runtime.
   - Modules: `type` and `exports` in `package.json`, and `module` and `lib` in `tsconfig.json` or `jsconfig.json`.
   - Lint: which ESLint rules and plugins (`eslint-plugin-n`, `unicorn`, `promise`) are already enforced. Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `javascript` as the domain.

## Severity guide

- **P1:** Bugs and security or data harm. A floating promise or `forEach(async …)` that loses failures. A `catch` that swallows an error and reports success. A read-modify-write race across `await`. Prototype pollution through `target[key] = value` or a recursive merge with user keys. `eval`, `new Function`, or `child_process.exec` with interpolated input. `Math.random` for tokens. Unvalidated `JSON.parse` of external data in a path that must not throw. Path traversal through `path.join(base, userInput)`. Money as floats. An ESM and CJS mismatch that breaks at runtime (`require` in a `"type": "module"` package, `__dirname` in ESM). A feature or API that the declared targets do not support, with no polyfill.
- **P2:** Sequential `await` over independent work in a loop. `new Promise` around something that already returns a promise. `throw` of a non-`Error`, or a rethrow that drops the cause. `JSON.parse(JSON.stringify(x))` for cloning. `||` for defaults where `0`, `''`, or `false` are valid. Mutating shared arrays with `sort`, `reverse`, or `splice`. `fetch` with no timeout or `res.ok` check. Sync fs calls in request paths. Timers or listeners that are never cleaned up. `new Date(string)` on free-form text. Deprecated or removed APIs (`new Buffer`, `url.parse`, `fs.exists`). Import-time side effects.
- **P3:** Polish. A trivial `.then` chain that reads better as `async`/`await`. `a && a.b && a.b.c` instead of `?.`. `hasOwnProperty.call` instead of `Object.hasOwn`. A manual loop instead of `Object.fromEntries`. A missing `node:` prefix. `arr[arr.length - 1]` instead of `.at(-1)` when the targets allow it.

## Checklist

**Async and promises**
- Every promise is awaited, returned, or handled with `.catch`. Fire-and-forget code has an explicit `.catch`.
- Independent awaits run with `Promise.all`, or `Promise.allSettled` when partial failure is fine. Sequential awaits exist only for a real dependency.
- No `async` callbacks in `forEach`, `filter`, or `reduce`. Use `for…of` or `Promise.all(items.map(…))`.
- Timeouts and cancellation use `AbortController` and `AbortSignal.timeout()`, and the `signal` is passed down to `fetch` and other APIs.
- `return await` is used inside `try` when the `catch` or `finally` must see the rejection.
- Shared state is not read, then written, across an `await` without a guard.
- Emitters and streams have `error` handlers. Streams use `pipeline` from `stream/promises`, not `.pipe`.

**Errors and control flow**
- Only `Error` instances are thrown. Rethrown errors keep context with `new Error(message, { cause })`.
- `catch` blocks are narrow, handle or rethrow, and are never empty without a reason. Caught values are treated as unknown (check `instanceof Error`).
- External JSON is parsed inside `try/catch` and its shape is validated before use.
- Cleanup runs in `finally` (or `using` when the targets allow it), not copied onto each path.

**Semantics and built-ins**
- Defaults and null checks use `??`, `??=`, and `?.`; `||` appears only where falsy coercion is intended.
- Shared or received arrays are not mutated: use `toSorted`, `toReversed`, `toSpliced`, `with`, or copy first.
- `sort` on numbers has a comparator. User-visible strings use `localeCompare` or `Intl.Collator`.
- Deep copies use `structuredClone` (it throws on functions and drops class prototypes), not a JSON round trip.
- Dynamic keys and membership tests use `Map` or `Set`; user-keyed dictionaries use `Map` or `Object.create(null)`. Hand-rolled grouping and set algebra use `Object.groupBy`, `Map.groupBy`, and Set methods when the targets allow it.
- Money uses integer minor units. IDs above 2^53 use strings or `BigInt`. `Number(x)` and `parseInt` do not silently turn `''`, `null`, or junk into valid values.
- Dates come from ISO 8601 strings. Formatting uses `Intl.DateTimeFormat` and `Intl.NumberFormat`.
- Regular expressions use named groups and the `u` or `v` flag. Escaping uses `RegExp.escape` when the targets allow it. No nested unbounded quantifiers on user input.
- Closures in loops, `this` in callbacks, and shared mutable default values behave as intended.

**Security (language level)**
- Merge, set, and path-assign helpers reject `__proto__`, `constructor`, and `prototype`, and check own keys with `Object.hasOwn`.
- No `eval`, `new Function`, or string timers with dynamic input. `child_process` uses `execFile` or `spawn` with an args array.
- Tokens and IDs use `crypto.randomUUID()` or `crypto.getRandomValues`, never `Math.random`.
- Paths built from input are resolved and checked to stay inside the base directory.
- Secrets are not logged or put in error messages.

**Modules**
- One module system per package, matching `type` in `package.json`. ESM uses `import.meta.dirname` or `import.meta.url`, not `__dirname`.
- Built-ins use the `node:` prefix. Node ESM imports include file extensions. JSON imports use `with { type: 'json' }`.
- Modules have no import-time side effects (network calls, env reads, timers). Dynamic `import()` is for real lazy loading, not to hide a circular dependency.
- Top-level `await` appears only in entry points. Imported bindings are never reassigned.

**Runtime and compatibility**
- Server code uses `fs/promises` and streams for large data, not sync fs, in request paths.
- `process.env` is validated and parsed once at startup; its values are strings (`'false'` is truthy).
- Global `fetch` calls check `res.ok`. Basic requests do not add a client library when the Node baseline has `fetch`.
- Servers handle `SIGTERM` and `SIGINT`, and do not call `process.exit()` before pending work flushes. Timers are cleared or `unref`'d; DOM listeners use `{ once: true }` or `{ signal }`.
- Syntax and APIs match the declared targets, or the repo polyfills or transpiles them. Feature detection replaces user-agent sniffing.
- No deprecated or removed APIs: `new Buffer`, `url.parse`, `fs.exists`, `escape`, `unescape`, `arguments.callee`, `with`.

## Out of scope

- Names, function size, duplication, dead code, comments, and complexity → `review-clean-code`.
- Type shapes, generics, `any`, and casts → `review-typescript`.
- Hooks, rendering, state, effects, and keys → `review-react`. Promise and error handling inside an effect or handler stays here.
- Bundler config, chunking, `sideEffects`, tree shaking, and loader config → `review-webpack`. Reading `browserslist`, `engines`, and Babel targets to judge feature use stays here; changing them belongs to `review-webpack`.
- Element choice and markup → `review-html`.
- Focus, ARIA, and keyboard behaviour → `review-a11y`.
- Styles → `review-css` and `review-vanilla-extract`.
- `dataLayer` and tracking payloads → `review-google-analytics`.
- Head tags and structured data → `review-seo`.
- Contentful client calls and queries → `review-contentful`.
- Workflow YAML and its inline scripts → `review-github-actions`.
- Performance beyond language level (bundle size, Core Web Vitals, caching) → their own domain reviewers.
- Anything a configured linter or formatter already enforces (for example `eqeqeq`, `no-var`, `prefer-const`, `no-undef`, `no-floating-promises`, Prettier).

## Authoritative sources

Use only when unsure whether a rule applies:

- MDN JavaScript reference and compatibility tables: https://developer.mozilla.org/en-US/docs/Web/JavaScript
- ECMAScript specification and finished proposals: https://tc39.es/ecma262/ and https://github.com/tc39/proposals/blob/main/finished-proposals.md
- Node.js documentation and release schedule: https://nodejs.org/docs/latest/api/ and https://nodejs.org/en/about/previous-releases
- Node.js feature support by version: https://node.green
