---
name: review-vanilla-extract
description: 'Review code changes for vanilla-extract usage: .css.ts build-time rules and static extraction, choosing style vs styleVariants vs recipe vs sprinkles, composition, selectors and globalStyle limits, theme contracts and vars, runtime values with @vanilla-extract/dynamic, layers, containers, fonts, keyframes, and bundler plugin wiring. Use when asked to review vanilla-extract in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: vanilla-extract

Judge whether the change uses vanilla-extract the way it is designed to work: `.css.ts` files that evaluate cleanly at build time, the right primitive for each job, scoped names and variables instead of hand-written strings, and runtime values passed through CSS variables. Which CSS properties and values are chosen is not judged here.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only `*.css.ts` (and `.css.tsx`, `.css.js`) files, code that imports `@vanilla-extract/*` (including `assignInlineVars` and `setElementVars` call sites in components), and bundler config that registers a vanilla-extract plugin.
2. Check what the repo supports before suggesting anything:
   - vanilla-extract version: the `@vanilla-extract/css`, `recipes`, `sprinkles`, `dynamic`, and `css-utils` versions in the nearest `package.json` or lockfile. Never suggest features the version does not support: `createContainer` needs css 1.8+, `layer()` and `globalLayer()` 1.11+, multi-rule `fontFace([...])` 1.12+, `createViewTransition` 1.16+, `createVar({ syntax, inherits, initialValue })` and the `@layer` key in `createTheme` 1.17+, `@starting-style` 1.18+, `:is()` and `:where()` in `selectors` 1.20+, `@scope` 1.21+, the `@layer` key in sprinkles `defineProperties` sprinkles 1.6+, `recipe.variants()` recipes 0.4+, `null` or `undefined` values in `assignInlineVars` dynamic 2.1+. Nested composition arrays (`style([[a, b], {...}])`) are buggy below css 1.19.1.
   - Config: the bundler plugin (`@vanilla-extract/webpack-plugin` `VanillaExtractPlugin`, `vite-plugin`, `esbuild-plugin`, `next-plugin`) and its options (`identifiers`, `externals`, `processCss`). With webpack, the generated `.vanilla.css` rule (`MiniCssExtractPlugin.loader` plus `css-loader` with `url: false`) and whether other CSS rules exclude it. `externals` is ignored below webpack-plugin 2.3.27 and next-plugin 2.5.2.
   - Lint: whether `eslint-plugin-vanilla-extract` or `no-restricted-imports` rules for `.css.ts` files are enforced. Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `vanilla-extract` as the domain.

## Severity guide

- **P1:** breaks the build, extraction, or scoping. E.g. a `.css.ts` file that imports React components, hooks, or a module that touches `window`, `document`, `fetch`, or runtime `process.env`; `style()`, `recipe()`, or `createTheme()` called inside a component, function, or loop; style values from props, state, `Date.now()`, or `Math.random()`; a `selectors` key that does not target `&` (`'& a'`, `` `& ${child}` ``); a `createTheme(contract, ...)` that omits contract keys; `assignInlineVars` keyed by a string `'--x'` instead of the `createVar` reference; a hand-written class name or `var(--...)` string that bypasses a scoped export; an API or option the installed version does not support; a webpack CSS rule that also processes `.vanilla.css`.
- **P2:** works, but a vanilla-extract tool fits clearly better. E.g. class names joined by hand or picked with ternaries where `styleVariants` or `recipe` fits; a `recipe` with one variant, or sprinkles used for one-off component styles; duplicated style objects where `style([base, {...}])` composition fits; inline `style={{ ... }}` for runtime values where `createVar` plus `assignInlineVars` fits; one `createTheme` per theme without a shared `createThemeContract`; `var(--x, fallback)` written by hand instead of `fallbackVar`; a literal container, font family, keyframes, or layer name instead of `createContainer`, `fontFace`, `keyframes`, or `layer`; `globalStyle` where a scoped style applies; a sprinkles config whose properties × values × conditions grow the stylesheet without need; hand-built `calc()` strings with vars where `calc` from `@vanilla-extract/css-utils` fits.
- **P3:** polish. E.g. a recipe consumed by components without an exported `RecipeVariants<typeof recipe>` type, redundant `defaultVariants`, unused contract or `vars` keys, `compoundVariants` that repeat single-variant styles, a layers file that does not export its `layer()` references, a pseudo-class nested in `selectors` that could sit at the top level of the style object.

## Checklist

**`.css.ts` files and static extraction**
- A `.css.ts` file imports only vanilla-extract packages, other `.css.ts` files, and side-effect-free constants or helpers. No React, hooks, DOM or network access, or runtime `process.env`.
- Every style-producing call (`style`, `styleVariants`, `recipe`, `createTheme`, `createVar`, `keyframes`, `fontFace`, `globalStyle`, `layer`, `createContainer`) runs at module top level, never inside a function, component, condition, or loop that runs at app runtime.
- Style values are statically known at build time. Runtime values go through CSS variables (see "Variables, themes, and runtime values").
- Exports are class names, vars, theme contracts, recipe functions, or sprinkles functions. App code imports them from the `.css.ts` module, not from a barrel that also re-exports runtime code.
- Shared tokens imported by `.css.ts` files live in plain data modules with no runtime dependencies.

**Choosing the primitive and composing**
- `style()` for one fixed set of rules; `styleVariants()` for a flat map of independent options (the mapping-function form for token-driven sets); `recipe()` for multi-axis variants with `base`, `variants`, `compoundVariants` (combinations only), and `defaultVariants`.
- Components that take recipe variants as props type them with `RecipeVariants<typeof recipe>` instead of repeating the variant names.
- Sprinkles is a shared atomic layer with a closed token set. `defineProperties(...)` results are assigned to variables before `createSprinkles(...)` (inlining breaks type inference), and `conditions`, `defaultCondition`, `responsiveArray`, and `shorthands` map to real needs.
- Styles compose with arrays (`style([base, other, {...}])`) or by passing recipe and sprinkles results into `style`. Class strings are not concatenated by hand.
- A composed style used as a selector target is referenced by its exported class (`` `${parent}:hover &` ``).

**Selectors and global styles**
- Every `selectors` key targets `&`. Styling a child from a parent is written on the child (`` `${parent}:focus-within &` ``), or with `globalStyle(`${parent} a`, ...)` for elements without their own class.
- Simple pseudo-classes and pseudo-elements sit at the top level of the style object, not in `selectors`.
- `globalStyle` is limited to resets, element selectors, and children of a scoped class, and contains no `selectors` or pseudo keys (they are not allowed there).
- `@media`, `@supports`, `@container`, and `@layer` are keys of the style object. Precedence does not rely on object key order (`@media` blocks are emitted last).

**Variables, themes, and runtime values**
- Scoped variables come from `createVar()` and are set with the `vars` key (`vars: { [gap]: '8px' }`). Raw `'--name'` strings appear only for intentionally global variables.
- Optional variables are read with `fallbackVar(myVar, 'default')`, not hand-written `var()`.
- A theme contract is defined once with `createThemeContract` (or `createGlobalThemeContract` for fixed names), and every theme uses `createTheme(contract, values)` and provides every key. Styles read `vars.color.brand`, never a stringified variable name.
- Runtime values (props, CMS data, measured sizes) are passed with `assignInlineVars({ [myVar]: value })` from `@vanilla-extract/dynamic`, or `setElementVars` for imperative updates, and the style references the variable. With a contract, all keys are assigned.
- `calc` from `@vanilla-extract/css-utils` combines vars instead of template strings.

**Layers, containers, fonts, animations**
- Layer order is declared once in one file with `layer()` or `globalLayer()`, exported, and used as `'@layer': { [layerRef]: {...} }`.
- Container names come from `createContainer()`, set with `containerName` on the container, and are interpolated in `'@container'` keys and sprinkles conditions.
- Font families come from `fontFace` (scoped), or `globalFontFace` only when a fixed name is needed. Animations use the name returned by `keyframes`; `globalKeyframes` only when the name must be global.

**Bundler integration**
- Exactly one vanilla-extract plugin is registered per build target, with documented options only.
- With webpack, `.vanilla.css` is handled by `MiniCssExtractPlugin.loader` and `css-loader` with `url: false`, and existing CSS rules exclude it.
- Packages that export `.css.ts` files are processed by the consuming app's plugin, or ship compiled CSS.

## Out of scope

- CSS property and value choices inside style objects (layout, units, specificity, tokens vs literals, responsive, animation, browser support) → `review-css`. Which vanilla-extract API carries them stays here.
- Names of exports, classes, variables, and tokens → `review-clean-code`.
- Type design of variant props and theme objects → `review-typescript`. Correct use of `RecipeVariants` and the sprinkles types stays here.
- Focus, contrast, and motion effects of styles → `review-a11y`.
- Component structure and re-renders around `assignInlineVars` → `review-react`.
- Webpack config beyond the vanilla-extract plugin and its `.vanilla.css` rule → `review-webpack`.
- Anything a configured linter or formatter (ESLint, Prettier, stylelint) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- vanilla-extract documentation (APIs, packages, integrations): https://vanilla-extract.style/documentation/
- `@vanilla-extract/css` changelog (version gates; sibling `packages/*` changelogs cover recipes, sprinkles, dynamic, and the plugins): https://github.com/vanilla-extract-css/vanilla-extract/blob/master/packages/css/CHANGELOG.md
- Webpack integration: https://vanilla-extract.style/documentation/integrations/webpack/
