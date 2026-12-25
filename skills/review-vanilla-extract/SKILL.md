---
name: review-vanilla-extract
description: 'Review code changes for vanilla-extract: .css.ts build-time rules and static extraction, choosing style vs styleVariants vs recipe vs sprinkles, composition, selectors and globalStyle limits, theme contracts and vars, runtime values with @vanilla-extract/dynamic, layers, containers, fonts, keyframes, and bundler plugin wiring. Use when asked to review vanilla-extract in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: vanilla-extract

Judge whether the change uses vanilla-extract the way it is designed to work. Good vanilla-extract code evaluates cleanly at build time, uses the right primitive for each job, references scoped names and variables instead of hand-written strings, and passes runtime values through CSS variables.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at `*.css.ts`, `*.css.tsx`, and `*.css.js` files, code that imports them or `@vanilla-extract/*`, and bundler config that registers a vanilla-extract plugin.
2. **Check what the repo uses** before suggesting anything:
   - Versions: each `@vanilla-extract/*` package in the nearest `package.json` or lockfile. Gates:
     - `css`: `createContainer` 1.8; `layer()` and `globalLayer()` 1.11; multi-rule `fontFace([...])` 1.12; `createViewTransition` 1.16; typed `createVar({ syntax, inherits, initialValue })`, `@layer` in `createTheme`, and `vars` in keyframes 1.17; `@starting-style` 1.18; `:is()` and `:where()` in `selectors` 1.20; `@scope` 1.21.
     - `css` bugs: nested composition arrays (`style([[a, b], {...}])`) break below 1.19.1, and composed classes used in selectors can be replaced wrongly below 1.21.1.
     - `sprinkles`: `@layer` in `defineProperties` 1.6; `@scope` in conditions 1.7. `recipes`: `recipe.variants()` 0.4. `dynamic`: `null` or `undefined` in `assignInlineVars` 2.1.
     - Plugins: `externals` is ignored below `webpack-plugin` 2.3.27 and `next-plugin` 2.5.2. `integration` below 8.0.11 does not escape file paths in generated code.
   - Config: the bundler plugin and its options (`identifiers`, `externals`, `processCss`). With webpack, the rule for the generated `.vanilla.css` files, and whether other CSS rules exclude it.
   - Lint: any vanilla-extract ESLint plugin, or `no-restricted-imports` rules for `.css.ts` files.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** breaks the build, extraction, or scoping. E.g. a `.css.ts` file that imports React or touches `window`; `style()` or `recipe()` called inside a component; a style value from props or state; a `selectors` key that does not target `&`; a theme that omits contract keys; `assignInlineVars` keyed by a `'--x'` string that does not match the scoped variable; an API the installed version lacks; two CSS rules that process the same `.vanilla.css` file.
- **P2:** works, but another vanilla-extract tool fits clearly better. E.g. class names picked with ternaries where `styleVariants` or `recipe` fits; a `recipe` with one variant; duplicated style objects instead of composition; inline `style` for a runtime value instead of a variable; themes with no shared contract; `var(--x, fallback)` written by hand; `globalStyle` where a scoped style works; sprinkles that generate far more classes than the app uses.
- **P3:** polish. E.g. variant prop types written by hand instead of `RecipeVariants`; a redundant `defaultVariants`; an unused contract key; a pseudo-class in `selectors` that could sit at the top level.

## Checklist

**`.css.ts` files and static extraction**
- A `.css.ts` file imports only vanilla-extract packages, other `.css.ts` files, and side-effect-free constants or helpers. No React, DOM or network access, or runtime `process.env`.
- Every style-producing call (`style`, `recipe`, `createTheme`, `createVar`, `keyframes`, `globalStyle`, ...) runs when the module loads, never inside a component or a function called at runtime.
- Style values are known at build time: nothing from props, state, `Date.now()`, or `Math.random()`.
- Exports are class names, variables, contracts, recipes, sprinkles, or plain serializable data. Other functions cannot be exported.
- Shared tokens live in plain data modules with no runtime dependencies.

**Choosing the primitive and composing**
- `style()` for one fixed set of rules; `styleVariants()` for a flat map of options; `recipe()` for several variant axes, with `compoundVariants` for combinations only.
- Components that take variants as props type them with `RecipeVariants<typeof recipe>`.
- Sprinkles is a shared atomic layer with a closed token set, not a tool for one-off styles. Its properties × values × conditions stay small, because each combination ships CSS.
- `defineProperties(...)` results are assigned to variables before `createSprinkles(...)`, because inlining breaks type inference.
- Styles compose with arrays (`style([base, {...}])`), not by joining class strings. A composed style can hold several class names, so code does not treat it as one (e.g. in `classList.add`).

**Selectors and global styles**
- Every `selectors` key targets `&`. Styling a child from its parent is written on the child (`` `${parent}:hover &` ``), or with `globalStyle` for elements without a class.
- Simple pseudo-classes and pseudo-elements sit at the top level of the style object.
- `globalStyle` is limited to resets, element selectors, and children of a scoped class. It has no `selectors` or pseudo keys.
- `@media`, `@supports`, `@container`, and `@layer` are keys of the style object, and precedence does not rely on their order next to plain properties (at-rules are emitted last).

**Variables, themes, and runtime values**
- Scoped variables come from `createVar()` and are set with the `vars` key. Raw `'--name'` strings appear only for variables that are global on purpose.
- Variables that animate or need a type use `createVar({ syntax, inherits, initialValue })` (1.17+).
- Optional variables are read with `fallbackVar(myVar, 'default')`.
- One `createThemeContract` (or `createGlobalThemeContract`) defines the tokens, and every theme provides every key.
- Runtime values (props, CMS data, measured sizes) use `assignInlineVars({ [myVar]: value })`, or `setElementVars` for imperative updates.
- `calc` from `@vanilla-extract/css-utils` combines variables instead of template strings.

**Layers, containers, fonts, animations**
- Layer order is declared once in one file with `layer()` or `globalLayer()`, imported before the styles that use it, and referenced as `'@layer': { [layerRef]: {...} }`.
- Container names come from `createContainer()`, font families from `fontFace`, animations from `keyframes`, and view transition names from `createViewTransition`. The `global*` versions are only for names that must be fixed.

**Bundler integration**
- Exactly one vanilla-extract plugin is registered per build target.
- With webpack, `.vanilla.css` is handled by exactly one CSS rule (for example `MiniCssExtractPlugin.loader` and `css-loader` with `url: false`), and the other CSS rules exclude it.
- Packages that export `.css.ts` files are processed by the consuming app's plugin, or ship compiled CSS.
- Server and client builds produce the same class names.

## Out of scope

- Plain CSS files, and styles from other CSS-in-JS libraries.

## Authoritative sources

Use only when unsure whether a rule applies:

- vanilla-extract documentation: https://vanilla-extract.style/documentation/getting-started/
- Changelogs (version gates), one per package: https://github.com/vanilla-extract-css/vanilla-extract/tree/master/packages
- Webpack integration: https://vanilla-extract.style/documentation/integrations/webpack/
