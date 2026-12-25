---
name: review-javascript
description: 'Review code changes for JavaScript: async and promises, error handling, language semantics and built-ins, language-level security (injection, prototype pollution, SSRF, unsafe randomness), modules (ESM and CJS), Node and browser runtime use, and compatibility with the repo targets. Use when asked to review JavaScript in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: JavaScript

Judge whether JavaScript logic is correct at the language and runtime level: promises, errors, semantics, built-ins, modules, and security. Good code handles every failure, uses the built-ins its targets support, and never trusts outside input.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at the runtime logic in `.js`, `.jsx`, `.mjs`, `.cjs`, `.ts`, `.tsx`, `.mts`, and `.cts` files, and at `package.json` fields that change how code runs.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `browserslist`, `engines.node`, `.nvmrc` or `.node-version`, and the Node versions in CI. The lowest target decides what is allowed. Check release status at https://nodejs.org/en/about/previous-releases; Node 20 and older are end of life.
   - Gates (Node, Safari): `toSorted` 20, 16; `Object.groupBy` 21, 17.4; Set methods 22, 17; `Array.fromAsync` 22, 16.4; iterator helpers 22, 18.4; `Promise.try` 23, 18.2; `RegExp.escape` 24, 18.2; `using` 24, 27.3; `Temporal` 26, 27.3; `AbortSignal.any` 20.3, 17.4. Node only: `import.meta.dirname` 20.11; `require()` of ES modules 20.19 and 22.12; type stripping on by default 22.18 and 23.6. For anything else, check MDN.
   - Config: Babel or SWC targets and `core-js`. Syntax (`??`, `?.`) is transpiled, but APIs (`toSorted`, `Object.groupBy`) need a polyfill or they fail at runtime. Also `type` and `exports` in `package.json`, and `module` and `lib` in `tsconfig.json` or `jsconfig.json`.
   - Lint: which ESLint rules and plugins (`eslint-plugin-n`, `unicorn`, `promise`, type-aware `typescript-eslint`) are enforced.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** bugs, and security or data harm. E.g. a floating promise or `forEach(async …)` that loses failures; a `catch` that swallows an error and reports success; a read-modify-write race across `await`; prototype pollution through user keys; `eval`, or `exec` with interpolated input; a server request to an unchecked user-supplied URL; money as floats; an API the targets do not support, with no polyfill.
- **P2:** works, but fragile, slow, or outdated. E.g. sequential `await` over independent work; `new Promise` around something that already returns a promise; a rethrow that drops the cause; `||` for defaults where `0`, `''`, or `false` are valid; mutating a shared array with `sort`; `fetch` with no timeout; a listener that is never removed; a deprecated API.
- **P3:** polish. E.g. a `.then` chain that reads better as `async`/`await`; `hasOwnProperty.call` instead of `Object.hasOwn`; a manual loop instead of `Object.fromEntries`; `arr[arr.length - 1]` instead of `.at(-1)`.

## Checklist

**Async and promises**
- Every promise is awaited, returned, or handled with `.catch`, including fire-and-forget code.
- Independent awaits run with `Promise.all`, or `Promise.allSettled` when partial failure is fine. Large batches have a concurrency limit.
- No `async` callbacks in `forEach`, `filter`, or `reduce`. Use `for…of` or `Promise.all(items.map(…))`.
- No `new Promise` around an API that already returns a promise, and no `async` executor.
- Timeouts and cancellation use `AbortSignal.timeout()`, `AbortController`, and `AbortSignal.any()`, and the `signal` is passed down.
- `return await` is used inside `try` when the `catch` or `finally` must see the rejection.
- Shared state is not read, then written, across an `await` without a guard. A late response does not overwrite a newer one.
- Retries have a limit and backoff, and repeat only operations that are safe to repeat.
- Emitters and streams have `error` handlers. Streams use `pipeline` from `stream/promises`, not `.pipe`.

**Errors and control flow**
- Only `Error` instances are thrown. Rethrown errors keep context with `new Error(message, { cause })`.
- `catch` blocks are narrow, handle or rethrow, and are never empty without a reason. Caught values are treated as unknown.
- `fetch` calls check `res.ok`; `fetch` rejects only on network failure.
- External JSON is parsed inside `try/catch`, and its shape is validated before use.
- Cleanup runs in `finally` (or `using` when the targets allow it), not copied onto each path.

**Security**
- No `eval`, `new Function`, or string timers with dynamic input. `child_process` uses `execFile` or `spawn` with an args array and no `shell: true`.
- Merge, set, and path-assign helpers reject `__proto__`, `constructor`, and `prototype`.
- User input is not written to the DOM as HTML (`innerHTML`, `insertAdjacentHTML`, `document.write`) without sanitizing.
- Server requests to user-supplied URLs check the host against an allow-list, including after redirects. User-supplied redirect targets are checked too.
- Database queries use parameters, not string building.
- Paths built from input are resolved and checked to stay inside the base directory.
- Tokens and IDs use `crypto.randomUUID()` or `crypto.getRandomValues()`, never `Math.random()`.
- User input in `new RegExp()` is escaped (`RegExp.escape` when the targets allow it). No nested unbounded quantifiers on user input.
- `postMessage` handlers check `event.origin`, and senders set a specific target origin.
- Secrets are not logged, put in error messages, or sent to the client.

**Semantics and built-ins**
- Defaults and null checks use `??`, `??=`, and `?.`. `||` appears only where falsy coercion is intended.
- Shared or received arrays are not mutated: use `toSorted`, `toReversed`, `toSpliced`, `with`, or copy first.
- `sort` on numbers has a comparator. User-visible strings use `localeCompare` or `Intl.Collator`.
- Deep copies use `structuredClone` (it throws on functions and drops class prototypes), not a JSON round trip.
- Dynamic keys and membership tests use `Map` or `Set`. Grouping and set algebra use `Object.groupBy`, `Map.groupBy`, and Set methods when the targets allow it.
- Money uses integer minor units. IDs above 2^53 use strings or `BigInt`. `Number(x)` and `parseInt` do not silently turn `''`, `null`, or junk into valid values.
- Dates are parsed from ISO 8601 strings. Date arithmetic is time zone safe and uses `Temporal` or the repo's library. Formatting uses `Intl` with an explicit locale, and a time zone on the server.
- Regular expressions use named groups and the `u` or `v` flag. A shared regex with the `g` or `y` flag does not carry `lastIndex` between calls.
- `this` in callbacks and shared mutable default values behave as intended.

**Modules**
- One module system per package, matching `type` in `package.json`. ES modules use `import.meta.dirname` or `import.meta.url`, not `__dirname` or `require`.
- `require()` of an ES module only where the Node version allows it, and never for a module with top-level `await`.
- Built-ins use the `node:` prefix. Node ESM imports include file extensions. JSON imports use `with { type: 'json' }`, not `assert`.
- No import-time side effects (network calls, timers). Top-level `await` appears only in entry points.
- No circular imports, and no dynamic `import()` used only to hide one.

**Runtime and compatibility**
- Syntax and APIs match the declared targets, or the repo polyfills or transpiles them. Feature detection replaces user-agent sniffing.
- `engines.node` and CI use a supported Node release line.
- Request paths use `fs/promises` and streams, not sync fs or long CPU work that blocks the event loop.
- Request data is not kept in module-level variables on the server. In-memory caches have a size limit or expiry.
- `process.env` is validated and parsed once at startup; its values are strings (`'false'` is truthy).
- Servers handle `SIGTERM`, and do not call `process.exit()` before pending work flushes.
- Timers, observers, and listeners are cleaned up (`{ once: true }` or `{ signal }` for DOM listeners). Frequent events are throttled, and scroll and touch listeners are passive.
- No deprecated or legacy APIs: `new Buffer`, `url.parse`, `fs.exists`, `escape`, `unescape`, `arguments.callee`, `with`.
- New dependencies are needed, maintained, and not a replacement for a built-in the targets support.

## Out of scope

- Styles and static markup with no logic.

## Authoritative sources

Use only when unsure whether a rule applies:

- MDN JavaScript reference and compatibility tables: https://developer.mozilla.org/en-US/docs/Web/JavaScript
- ECMAScript finished proposals: https://github.com/tc39/proposals/blob/main/finished-proposals.md
- Node.js documentation (each API lists its version history): https://nodejs.org/docs/latest/api/
- Node.js release schedule: https://nodejs.org/en/about/previous-releases
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
