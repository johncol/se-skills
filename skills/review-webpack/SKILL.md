---
name: review-webpack
description: 'Review code changes for webpack build config: mode and target split across client and server builds, DefinePlugin and env leaks, output hashing and long-term caching, code splitting and chunk naming, tree shaking and sideEffects, source maps, resolve and aliases, loaders and plugins, dev server and HMR guards, and version-gated options. Use when asked to review webpack in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: Webpack

Judge whether build config produces correct, safe, and lean bundles: each build target gets the right mode, target, and modules; no secrets or server code reach the client; output names allow long-term caching; and code splitting, tree shaking, and source maps work as intended.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only webpack config (`webpack.config.*`, `webpack/**`, custom resolver and override plugins), Babel, SWC, or TypeScript loader config, `package.json` fields that change bundling (`sideEffects`, `exports`, `module`, `browser`, `browserslist`, build scripts), and app code that uses bundler features (`import()` with magic comments, `require.context`, `module.hot`, `__webpack_*` globals, `process.env.*` replaced at build time).
2. Check what the repo supports before suggesting anything:
   - Webpack version: the installed `webpack` (often brought in by a framework; check `node_modules/webpack/package.json` or the lockfile) and the loader and plugin versions. Never suggest options the version does not support: `cache: { type: 'filesystem' }` and asset modules need 5.0+, `output.clean` 5.20+, `experiments.lazyCompilation` 5.49+, `experiments.css` is experimental (unverified before about 5.87), and `experiments.outputModule` gave way to `output.module` in recent 5.x releases (check the changelog before suggesting either).
   - Config: how the repo builds the config. A framework base config that is extended or overridden, multiple named configs (client, server, SSR), env-driven branches, and the plugins already in use (for example `@loadable/webpack-plugin`, `MiniCssExtractPlugin`, `CssMinimizerPlugin`, React Refresh). Follow the existing extension pattern; do not suggest replacing the framework config.
   - Lint: whether ESLint, a bundle-size check, or a build step in CI covers the config. Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `webpack` as the domain.

## Severity guide

- **P1:** breaks the build, leaks data, or ships the wrong code. E.g. `DefinePlugin` or `EnvironmentPlugin` that injects all of `process.env`, a secret, or a server-only value into a client build; `eval` or full inline source maps in production, or public `.map` files that expose source the repo keeps private; `mode` hard-coded to `development` in a production path; server-only modules (`fs`, DB clients, secrets) reachable from the client entry, or browser-only code in the server build; production client output without `[contenthash]` (stale caches after deploy); `sideEffects: false` on a package whose modules import CSS or patch globals; a loader `include` or `exclude` that skips app code or processes `node_modules` that must not be transformed; an option the installed version does not support; a change applied to one named config that the other configs also need.
- **P2:** works, but slower, bigger, or fragile. E.g. no persistent `cache` or a cache without `buildDependencies.config`; `splitChunks` changes that put a large vendor into the initial chunk, or a `cacheGroups` name that merges unrelated code; a static import of a heavy, rarely used module where `import()` fits; `import()` without a chunk name where the repo names chunks; a whole library imported where a subpath or ESM build tree-shakes; duplicate copies of a dependency without `resolve.alias` or dedupe; `devtool` that is slow in development without need; `module.hot` code without an `if (module.hot)` guard; a plugin added to all configs that only one needs.
- **P3:** polish. E.g. an unused alias, loader, or plugin; a config branch that repeats another with one value changed; a magic chunk name that does not match the route or feature; a missing comment on a non-obvious override of the framework base config.

## Checklist

**Targets, modes, and environment**
- Each named config has the right `mode`, `target`, and `entry`, and environment branches read one clear flag (for example `NODE_ENV` or a framework mode), not several overlapping ones.
- `DefinePlugin` and `EnvironmentPlugin` replace only named, public values on client builds. Secrets and server config stay on the server.
- Server-only and browser-only modules are kept apart with `resolve.alias` to `false`, `externals`, `fallback`, or separate entries, not by hoping tree shaking drops them.
- Changes to one named config are checked against the others (client, server, SSR, worker).

**Output and long-term caching**
- Client JS and CSS file names use `[contenthash]` in production, with stable module and chunk IDs (`moduleIds: 'deterministic'`, the webpack 5 default).
- The runtime chunk and manifest setup keep vendor hashes stable when app code changes.
- `publicPath` matches how assets are served (CDN or bundle path), and asset modules (`asset/resource`, `asset/inline`) replace old `file-loader` and `url-loader` rules.
- Persistent `cache: { type: 'filesystem' }` lists config files in `buildDependencies` so cache is invalidated when config changes.

**Code splitting and size**
- Routes and heavy, rarely used features load with `import()` (or the repo's loadable wrapper), with chunk names that follow the repo's pattern.
- `splitChunks` and `cacheGroups` keep the initial chunk small and avoid one giant vendor chunk that changes often.
- `optimization.sideEffects` and package `sideEffects` fields are correct, so CSS and polyfill imports survive and unused modules are dropped.
- Imports use ESM builds or subpaths of large libraries. Duplicate packages are deduped with `resolve.alias` when versions are compatible.

**Source maps**
- Production uses `source-map` or `hidden-source-map` (uploaded to error tracking) per repo policy, never `eval*` variants. Development uses a fast `eval-*` variant.

**Resolve, loaders, and plugins**
- `resolve.extensions`, `alias`, `modules`, and `mainFields` are minimal and match the TypeScript paths config.
- Loader rules target the right files with `test`, `include`, and `exclude`. Transpiling `node_modules` is limited to the packages that need it.
- CSS loaders use `MiniCssExtractPlugin.loader` in production builds and `style-loader` only in development, consistent with the existing rules.
- Each plugin is registered only in the configs that need it, with options the installed version supports.

**Dev server and HMR**
- HMR and React Refresh are enabled only in development, and `module.hot` code is guarded.
- Dev-only plugins (bundle analyzer, speed measure, notifier) are off by default or behind an explicit flag.

## Out of scope

- CSS property choices, and vanilla-extract plugin wiring and its `.vanilla.css` rule → `review-css` and `review-vanilla-extract`.
- React code-splitting boundaries inside components (where `lazy` and `Suspense` go) → `review-react`. Chunk naming and split config stay here.
- Names of config helpers and duplicated helper logic → `review-clean-code`.
- Types in TypeScript config files → `review-typescript`.
- JavaScript language semantics in app code, and feature use judged against `browserslist` and Babel targets → `review-javascript`. Authoring those targets stays here.
- CI steps that run the build → `review-github-actions`.
- Anything a configured linter or formatter (ESLint, Prettier) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- Configuration reference (cache, output, optimization, devtool, resolve): https://webpack.js.org/configuration/
- Caching guide: https://webpack.js.org/guides/caching/
- SplitChunksPlugin: https://webpack.js.org/plugins/split-chunks-plugin/
- Releases and changelog (version gates): https://github.com/webpack/webpack/releases
