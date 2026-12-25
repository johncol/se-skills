---
name: review-react
description: 'Review code changes for React: render purity, state design, effects and cleanup, keys, custom hooks, context, memoization and React Compiler, Suspense and error boundaries, SSR and hydration safety, Server Components and Server Functions, security, testing, and version-gated APIs (React 18 and 19). Use when asked to review React in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: React

Judge whether components and hooks follow the Rules of React and current react.dev guidance for the installed version. Good React code has pure renders, minimal state, effects only for syncing with external systems, and server output that matches the first client render.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at components, custom hooks (`use*`), context providers, stores that components read, client and server entry points, Server Components and Server Functions, and component tests.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `react` and `react-dom` in the nearest `package.json` or lockfile (apps in a monorepo can differ). Gates:
     - 18: `useId`, `useSyncExternalStore`, `useTransition`, `useDeferredValue`, `createRoot`, `hydrateRoot`.
     - 19: `use`, actions, `useActionState`, `useOptimistic`, `useFormStatus`, `ref` as a prop, ref callback cleanup, `<Context value>` as provider, `<title>`, `<meta>`, and `<link>` hoisting, and the root options `onCaughtError` and `onUncaughtError`.
     - 19.2: `useEffectEvent`, `<Activity>`.
     - 19.3: `<ViewTransition>`, refs on `<Fragment>`, `use(browser())` from `react-dom`.
   - Removed in 19: `defaultProps` on function components, `propTypes` (silently ignored), string refs, legacy context, `findDOMNode`, `ReactDOM.render`, `hydrate`, and `unmountComponentAtNode`, `react-dom/test-utils` (`act` comes from `react`), and `react-test-renderer/shallow`. New uses are P2 on 18 and P1 on 19. Deprecated in 19: `element.ref` and `react-test-renderer`. `forwardRef` still works on 19 but is no longer needed.
   - Security: Server Components have had critical remote code execution bugs. `react-server-dom-*` below 19.0.9, 19.1.10, 19.2.9, or 19.3.1 (for its minor line) is affected; check the GitHub advisories for newer ones. Frameworks may bundle their own copy, so check the framework's advisory too.
   - Config: whether React Compiler is on (`babel-plugin-react-compiler` or a bundler loader, its `compilationMode` and `target`, `"use no memo"`), and the framework's data loading and client-only APIs.
   - Lint: which `eslint-plugin-react` and `eslint-plugin-react-hooks` rules are enforced, including the compiler rules (`purity`, `refs`, `immutability`, `set-state-in-effect`, `set-state-in-render`, `static-components`). When a rule is off or disabled in a comment, flag the pattern yourself.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** bugs and security holes in React terms. E.g. a hook called conditionally, in a loop, or after an early return; state mutated in place; a component defined inside another component; `key={index}` on a list that reorders, filters, or holds inputs; an effect that subscribes or fetches without cleanup; browser-only or random values read during an SSR render; a Server Function that does not check who calls it; an API the installed version does not have.
- **P2:** works, but React offers a clearly better pattern. E.g. an effect that derives state; props copied into state; user-caused logic in an effect instead of the handler; an external store read with `useEffect` and `useState`; `useState` for a value that never renders; a context `value` rebuilt every render for a wide tree; manual memoization with no measured need; an `exhaustive-deps` suppression.
- **P3:** polish. E.g. a `use*` function that calls no hooks; an unneeded wrapper `<div>` or `Fragment`; `<Context.Provider>` on 19+; a custom hook that returns a new object each render without need.

## Checklist

**Purity and rendering**
- Hooks are called at the top level of a component or hook, never in a condition, loop, or callback, or after an early return. `use` is the exception: it may be conditional.
- Render is pure: no mutation of props, state, or module variables; no `Date.now()`, `Math.random()`, or DOM reads; no `ref.current` reads or writes.
- State updates create new objects and arrays; nothing is mutated in place. An update based on the previous state uses the updater form (`setCount(c => c + 1)`).
- Components are defined at module scope, never inside another component.
- List keys are stable ids from the data, never the index for lists that reorder, filter, or hold state.
- `key` resets a subtree's state on purpose (`<Form key={userId}>`) instead of an effect that clears it.
- Conditional rendering does not print stray values (`{count && <List />}` prints `0`).

**State design**
- State is minimal: anything computable from props or other state is computed during render.
- Values that change together live in one object or a `useReducer`. Contradicting flags (`isLoading`, `isError`) are one status value.
- State lives at the lowest common parent of its users, and is not duplicated and synced. State that a user would share or reload lives in the URL.
- Values that must not trigger a render (timer ids, DOM nodes, in-flight flags) live in `useRef`.
- Each input is either controlled (its `value` never starts as `undefined`) or uncontrolled, and never switches.
- On 19+, form mutations use `<form action>` with `useActionState`, `useFormStatus`, and `useOptimistic` instead of hand-built pending state.

**Effects**
- An effect exists only to sync with an external system (subscription, timer, DOM API, non-React widget, network). Logic caused by a user event lives in the handler.
- Effects do not chain (one sets state that triggers the next) or call a parent's `onChange`.
- Every effect that starts something returns a cleanup, and survives Strict Mode's mount, unmount, mount.
- Fetching in an effect guards against races (an `ignore` flag or abort). The repo's data layer is preferred where it exists.
- Dependency arrays are complete and not silenced. Non-reactive logic moves out with `useEffectEvent` (19.2+) or a ref. Object and function dependencies are stabilized at the source, so they do not loop.
- External stores and browser state (`matchMedia`, `navigator.onLine`) are read with `useSyncExternalStore`, with a stable `getSnapshot` and a `getServerSnapshot` for SSR.
- `useLayoutEffect` is only for measuring or changing layout before paint.

**Hooks, context, and performance**
- Custom hooks hold reusable stateful logic, take plain arguments, and return stable shapes. Logic that uses no hooks is a plain function.
- Fast- and slow-changing context values are split, values are stable, and providers sit as low as possible.
- `useMemo`, `useCallback`, and `memo` are added only for a measured cost, a memoized child's props, or an effect dependency. With React Compiler on, no new manual memoization.
- Slow, non-urgent updates use `useTransition` or `useDeferredValue`. The state of a controlled input is not updated inside a transition.
- Long lists are virtualized or paginated.
- `lazy()` is called at module scope, for routes and heavy features that are not needed at first paint.

**Suspense, errors, SSR, and hydration**
- `lazy` components and `use(promise)` have a `Suspense` ancestor. Its fallback keeps the layout stable, and one slow region does not hide the page.
- `use(promise)` gets a cached promise or one from a Server Component, not one created during a client render.
- Data requests start in parallel or on the server, not in a waterfall of nested components.
- Error boundaries wrap routes and independently failing widgets. Errors in event handlers are handled there; boundaries do not catch them.
- The server render equals the first client render: browser-only values (`window`, `localStorage`, `matchMedia`), dates, locale formatting, and random values are read in an effect or through `useSyncExternalStore` with `getServerSnapshot`.
- `window` and `document` are not touched at module scope in code that the server imports. Browser-only components load on the client only.
- Ids for `htmlFor` and `aria-*` come from `useId`, which is never used for list keys.
- `suppressHydrationWarning` covers only one known text mismatch, such as a timestamp.

**Server Components and security**
- `'use client'` sits as low in the tree as possible. Client files import no server-only code or secrets.
- Props passed from server to client are serializable and hold only the fields the client needs.
- Every `'use server'` function is treated as a public endpoint: it checks authentication and authorization, and validates its arguments.
- `dangerouslySetInnerHTML` gets sanitized HTML only. User-supplied `href` and `src` values are checked for unsafe schemes.

**Refs and version-gated APIs**
- On 18, refs to function components use `forwardRef`. On 19+, `ref` is a plain prop, and ref callbacks return only a cleanup function. `useImperativeHandle` exposes a narrow API.
- Defaults use default parameters, not `defaultProps`. Roots use `createRoot` and `hydrateRoot`.

**Tests**
- Tests query by role, label, or text, and act through `user-event`. They assert what the user sees, not state or internals.
- Async updates are awaited (`findBy*`, `waitFor`), and `act` is imported from `react`.

## Out of scope

- Code that does not run in, or feed, a React component.

## Authoritative sources

Use only when unsure whether a rule applies:

- Rules of React: https://react.dev/reference/rules
- You Might Not Need an Effect: https://react.dev/learn/you-might-not-need-an-effect
- eslint-plugin-react-hooks (compiler rules): https://react.dev/reference/eslint-plugin-react-hooks
- React changelog (version gates): https://github.com/facebook/react/blob/main/CHANGELOG.md
- Server Functions: https://react.dev/reference/rsc/use-server
