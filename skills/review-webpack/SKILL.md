---
name: review-webpack
description: 'Review code changes for webpack: mode and target split across client and server builds, DefinePlugin and env leaks, dev server exposure, output hashing and long-term caching, code splitting and chunk naming, tree shaking and sideEffects, source maps, resolve and aliases, loaders and plugins, native CSS, Module Federation, and version-gated options. Use when asked to review webpack in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: webpack

Judge whether build config produces correct, safe, and lean bundles. Good config gives each target the right mode and modules, keeps secrets and server code out of the client, names files for long-term caching, and ships only the code a page needs.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at webpack config and custom plugins, Babel, SWC, or TypeScript loader config, `package.json` fields that change bundling (`sideEffects`, `exports`, `module`, `browser`, `browserslist`, build scripts), and app code that uses bundler features (`import()`, `require.context`, `module.hot`, `__webpack_*`, build-time `process.env.*`).
2. **Check what the repo uses** before suggesting anything:
   - Versions: the installed `webpack` (often brought in by a framework, so check the lockfile), loaders, and plugins. Gates: filesystem `cache` and asset modules 5.0; `experiments.lazyCompilation` 5.17; `output.clean` 5.20; `output.trustedTypes` 5.37.
     - Native CSS (`experiments.css`) is stable and on by default from 5.109, unless a rule already matches `.css`. The docs now call `css-loader`, `style-loader`, and `mini-css-extract-plugin` deprecated; existing setups still work.
     - `experiments.outputModule` was removed in 5.111; use `output.module`.
     - Security: 5.94.0 fixes a cross-site scripting bug with `publicPath: 'auto'`, and 5.104.1 fixes `buildHttp` allow-list bypasses. `webpack-dev-server` has had several source-theft bugs; use 5.2.7+ or 6.1.0+, and check the advisories.
   - Config: how the config is built (a framework base that is extended, several named configs, environment branches) and the plugins in use. Follow the existing extension pattern; do not suggest replacing the framework config.
   - Lint: any bundle-size check or build step in CI.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** breaks the build, leaks data, or ships the wrong code. E.g. a secret or all of `process.env` injected into a client build; public source maps for private code; `mode: 'development'` on a production path; server-only modules reachable from the client entry; production files without `[contenthash]`; `sideEffects: false` on a package that imports CSS or polyfills; an option the installed version rejects; a fix applied to one named config that the others also need.
- **P2:** works, but slower, bigger, or fragile. E.g. a cache that does not track its config files; a `cacheGroups` rule that puts a large vendor in the initial chunk; a static import of a heavy, rarely used module; a whole library imported where a subpath works; duplicate copies of a package; `module.hot` code without a guard; a plugin added to configs that do not need it.
- **P3:** polish. E.g. an unused alias, loader, or plugin; a chunk name that does not match its feature; no comment on a non-obvious override of the framework config.

## Checklist

**Targets, modes, and environment**
- Each named config has the right `mode`, `target`, and `entry`, and environment branches read one clear flag.
- A change to one named config is checked against the others (client, server, SSR, worker).
- `DefinePlugin` and `EnvironmentPlugin` replace only named, public values in client builds, and `DefinePlugin` strings go through `JSON.stringify`.
- Server-only and browser-only modules are kept apart with `resolve.alias` to `false`, `fallback`, `externals`, or separate entries, not by hoping tree shaking drops them.
- The `browserslist` or loader targets match the browsers the product supports, and are not widened or narrowed by accident.

**Security**
- The dev server does not use `allowedHosts: 'all'` or open CORS headers, and listens on `0.0.0.0` only on purpose.
- Production source maps are `hidden-source-map` or are not served, unless the repo publishes its source.
- `publicPath: 'auto'` is used only on 5.94+; an explicit path is safer.
- `experiments.buildHttp` is off, or has a strict `allowedUris`, `frozen`, and a committed lockfile.
- Scripts from another origin set `output.crossOriginLoading`. Under a Trusted Types policy, `output.trustedTypes` is set.
- New loaders and plugins are maintained and come from a known source, because they run with full access during the build.

**Output, source maps, and caching**
- Client JS and CSS names use `[contenthash]` in production, with deterministic module and chunk ids and `realContentHash` on (the production defaults).
- The runtime chunk and manifest keep vendor hashes stable when app code changes.
- `publicPath` matches where assets are served. Asset modules replace `file-loader`, `url-loader`, and `raw-loader`.
- Filesystem `cache` lists config files in `buildDependencies`, and its name or version changes with the environment values that affect output.
- Production never uses `eval*` or inline maps. Maps are uploaded to error tracking when the repo does that. Development uses a fast `eval-*` variant.

**Code splitting and size**
- Routes and heavy, rarely used features load with `import()` or the repo's loadable wrapper, with chunk names that follow the repo's pattern.
- `splitChunks` keeps the initial chunk small, avoids one giant vendor chunk, and does not merge unrelated code under one `name`.
- `sideEffects` fields are correct, so CSS and polyfill imports survive and unused modules are dropped.
- Imports use ESM builds or subpaths of large libraries, and barrel files do not pull in whole folders. Babel or TypeScript does not turn ESM into CommonJS before webpack sees it.
- Duplicate packages are deduped when their versions are compatible.
- `performance` budgets are on and match the repo's policy; they are not raised to hide growth.

**Resolve, loaders, and plugins**
- `resolve.extensions`, `alias`, and `mainFields` are minimal and match the TypeScript `paths`.
- Loader rules target the right files with `test`, `include`, and `exclude`. Only the `node_modules` packages that need it are transpiled.
- One CSS pipeline per file type: either the existing loader rules, with extraction in production, or native CSS on 5.109+, not both.
- Each plugin is registered only where it is needed, with options its installed version supports.
- Module Federation `shared` entries set `singleton`, `requiredVersion`, and `eager` on purpose. Remotes load from trusted origins and have a fallback when they fail.

**Dev server and HMR**
- HMR, React Refresh, and `lazyCompilation` run only in development, and `module.hot` code is guarded.
- Dev-only plugins (bundle analyzer, speed measure) are off by default or behind a flag.

## Out of scope

- App code that does not affect how the bundle is built or split.

## Authoritative sources

Use only when unsure whether a rule applies:

- Configuration reference: https://webpack.js.org/configuration/
- Caching guide: https://webpack.js.org/guides/caching/
- Native CSS guide: https://webpack.js.org/guides/native-css/
- Releases (version gates): https://github.com/webpack/webpack/releases
- Dev server security advisories: https://github.com/webpack/webpack-dev-server/security/advisories
