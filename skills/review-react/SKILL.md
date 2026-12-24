---
name: review-react
description: 'Review code changes for React: render purity, state design, effects and cleanup, keys, custom hooks, context, memoization and React Compiler, Suspense and error boundaries, SSR and hydration safety, external stores, and version-gated APIs (React 18 vs 19). Use when asked to review React in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: React

Judge whether components and hooks follow the Rules of React and current react.dev guidance for the installed version: pure renders, minimal state, effects only for syncing with external systems, stable identity where it matters, and server output that matches the first client render.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only React code: components in `.tsx` and `.jsx`, custom hooks (`use*.ts`), context providers, React entry points (`ssr.*`, `client.*`, root and hydrate calls), and React misuse in tests (for example `act` usage).
2. Check what the repo supports before suggesting anything:
   - React version: the `react` and `react-dom` versions in the nearest `package.json` or lockfile (apps in a monorepo can differ). Never suggest features the version does not support: `useId`, `useSyncExternalStore`, `useTransition`, `useDeferredValue`, `createRoot`, and `hydrateRoot` need 18+; `use`, actions, `useActionState`, `useOptimistic`, `useFormStatus`, `ref` as a prop, ref callback cleanup, `<Context value>` as provider, and native `<title>`/`<meta>`/`<link>` hoisting need 19+; `useEffectEvent` and `<Activity>` need 19.2+.
   - Removed in 19: `defaultProps` on function components, `propTypes`, string refs, legacy context, `findDOMNode`, `ReactDOM.render` and `hydrate`, and `act` from `react-dom/test-utils`. On 18.3 they log warnings: new uses are P2 on 18 and P1 on 19.
   - Config: whether React Compiler is enabled (`babel-plugin-react-compiler` or a bundler loader, its `compilationMode` and `target`, and `"use no memo"` directives), and the SSR framework's data loading and client-only loading APIs.
   - Lint: which `eslint-plugin-react` and `eslint-plugin-react-hooks` rules are enforced (`rules-of-hooks`, `exhaustive-deps`, and the compiler rules such as `purity`, `refs`, `set-state-in-effect`, `set-state-in-render`, `static-components`). Do not duplicate them. When a rule is off or suppressed with a disable comment, flag the pattern yourself.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `react` as the domain.

## Severity guide

- **P1:** bugs in React terms. E.g. a hook called conditionally, in a loop, or after an early return; state mutated in place (`items.push(x); setItems(items)`); a component defined inside another component (remounts and loses state every render); `key={index}` on a list that reorders, filters, or holds inputs; an effect that subscribes, starts a timer, or fetches without cleanup or a stale-response guard; an effect loop from an object or array dependency created during render; `Date.now()`, `Math.random()`, `window`, `localStorage`, or `matchMedia` read during render of an SSR'd component (hydration mismatch); `window` or `document` touched at module scope in SSR-imported code; `lazy()` or `use()` without a `Suspense` ancestor; a React 19 API on React 18, or a removed API on React 19.
- **P2:** works, but React offers a clearly better pattern. E.g. `useEffect` plus `setState` to derive data computable during render; props copied into state and synced with an effect; user-caused logic (submit, click, analytics on click) in an effect instead of the handler; chains of effects that trigger each other; an effect that calls a parent `onChange`; an external store read with `useEffect` and `useState` instead of `useSyncExternalStore`; `useState` for a value that never renders (should be a ref); a context `value` rebuilt every render for a wide consumer tree, or one context mixing fast- and slow-changing values; `useMemo`, `useCallback`, or `memo` with no measured need, or new manual memoization under React Compiler; an `exhaustive-deps` suppression; `lazy()` called inside a component; ids built from counters or random numbers instead of `useId`; a deprecated API on 18.3.
- **P3:** polish. E.g. a `use*` function that calls no hooks (should be a plain function), an unneeded wrapper `<div>` or `Fragment`, `<Context.Provider>` on 19+ where `<Context value>` works, an effect that could use `useEffectEvent` on 19.2+, a custom hook that returns a new object each render without need.

## Checklist

**Purity and rendering**
- Components and hooks are pure during render: no mutation of props, state, or module variables; no `Date.now()`, `Math.random()`, DOM reads, or `ref.current` reads or writes in the render body.
- State updates create new objects and arrays (spread, `map`, `filter`, `toSorted`); nothing is mutated in place.
- Components are defined at module scope, never inside another component or created by a factory during render.
- List keys are stable ids from the data, never the index for lists that reorder, filter, or hold state. Keyed fragments use `<Fragment key>`.
- `key` is used on purpose to reset a subtree's state (`<Form key={userId}>`) instead of an effect that clears state.

**State design**
- State is minimal: anything computable from props or other state is computed during render (with `useMemo` only when it is measurably costly).
- Values that change together live in one object or a `useReducer`. Contradicting flags (`isLoading`, `isError`, `data`) are one status value.
- State lives at the lowest common parent of its users; shared state is lifted, not duplicated and synced.
- Values that must not trigger a render (timer ids, DOM nodes, previous values, in-flight flags) live in `useRef`.
- Each input is either controlled (`value` and `onChange`, never starting as `undefined`) or uncontrolled (`defaultValue`, read via `FormData` or a ref), and never switches.
- On 19+, form mutations use `<form action>` with `useActionState`, `useFormStatus`, and `useOptimistic` instead of hand-built pending state.

**Effects**
- An effect exists only to sync with an external system (subscription, timer, DOM API, non-React widget, network). Logic caused by a user event lives in the handler.
- Every effect that starts something returns a cleanup (`removeEventListener`, `clearTimeout`, `AbortController.abort()`, `unsubscribe`) and survives Strict Mode's mount, unmount, mount.
- Fetching in an effect guards against races (an `ignore` flag or abort). The repo's data layer or SSR data loading is preferred where it exists.
- Dependency arrays are complete and not silenced. Non-reactive logic moves out with `useEffectEvent` (19.2+), a ref, or hoisting. Object and function dependencies are stabilized at the source, not with `JSON.stringify`.
- External stores (`matchMedia`, `navigator.onLine`, third-party stores) are read with `useSyncExternalStore`, with a stable `getSnapshot` and a `getServerSnapshot` for SSR.

**Hooks, context, and performance**
- Custom hooks hold reusable stateful logic, take plain arguments, and return stable shapes. Logic that uses no hooks is a plain function.
- Context values that change often are memoized, contexts are split by update frequency, and providers sit as low as possible.
- `useMemo`, `useCallback`, and `memo` are added only for a measured cost, a memoized child's props, or an effect dependency. With React Compiler on, new manual memoization is not added.
- Slow, non-urgent updates use `useTransition` or `useDeferredValue` instead of debounce hacks. Controlled input state is not wrapped in a transition.
- Long lists are virtualized or paginated.
- `lazy()` is called at module scope, and the lazy component renders inside `Suspense`.

**Suspense, errors, and SSR**
- Each `Suspense` boundary has a fallback with stable layout and is placed so one slow region does not hide the page.
- Error boundaries wrap routes and independently failing widgets. Errors in event handlers are handled in the handler, not by a boundary.
- The server render equals the first client render: browser-only values (`window`, `document`, `localStorage`, `navigator`, `matchMedia`, `Date`, random values) are read in an effect, `useSyncExternalStore` with `getServerSnapshot`, or behind a mounted flag set in an effect.
- Ids for `htmlFor`, `aria-*` references, and similar come from `useId`, never for list keys.
- `suppressHydrationWarning` covers only one known-mismatch text node, such as a timestamp.
- Browser-only third-party components load on the client only (lazy behind a mounted check, or the framework's loadable API), not at module top level in SSR code.

**Refs and version-gated APIs**
- On 18: refs to function components use `forwardRef`, and `useImperativeHandle` exposes a narrow API. No `defaultProps` on function components (use default parameters), string refs, legacy context, or `findDOMNode`.
- On 19+: components take `ref` as a prop without `forwardRef`; ref callbacks return only a cleanup function; `use(promise)` receives a promise created outside render; context uses `<Context value>`.
- Roots use `createRoot` and `hydrateRoot`.

## Out of scope

- Names of components and hooks, function size, and duplicated logic → `review-clean-code`. Hook and effect misuse stays here.
- Typing of props, refs, events, and `ReactNode` → `review-typescript`.
- Language-level promise, error, and built-in usage inside components and hooks → `review-javascript`.
- ARIA, focus order, and keyboard behaviour → `review-a11y`. Where focus or DOM logic lives (effect, ref, handler) stays here.
- Element choice, valid nesting, and form markup attributes → `review-html`. Controlled vs uncontrolled state stays here.
- Style values, class names, and vanilla-extract APIs → `review-css` and `review-vanilla-extract`.
- Bundle config, chunk naming, and split config → `review-webpack`.
- Analytics event payloads and duplicate tracking events → `review-google-analytics`.
- Head tag values and structured data → `review-seo`.
- Contentful queries → `review-contentful`. Whether these run from an effect, a handler, or during render stays here.
- Anything a configured linter or formatter already enforces (for example `react-hooks/rules-of-hooks`, `react-hooks/exhaustive-deps`, `react/jsx-key`, `react/no-unstable-nested-components`, `react/no-array-index-key`, `react/jsx-no-constructed-context-values`, Prettier).

## Authoritative sources

Use only when unsure whether a rule applies:

- Rules of React: https://react.dev/reference/rules
- You Might Not Need an Effect: https://react.dev/learn/you-might-not-need-an-effect
- eslint-plugin-react-hooks (compiler rules): https://react.dev/reference/eslint-plugin-react-hooks
- React 19 release notes (new and removed APIs): https://react.dev/blog/2024/12/05/react-19
