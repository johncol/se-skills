---
name: review-orchestrator
description: 'Review code changes by dispatching domain-specific review skills (clean code, TypeScript, ...) to parallel subagents and merging their findings into one report. Use when asked to review my changes, code review this, or run a review, and when another skill needs a review. Report only; never edits code.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review orchestrator

Coordinate, don't review. Decide which domain reviewers apply to the changes, run them in parallel subagents, and merge their findings into one report. Never edit code.

## Reviewer registry

The only reviewers to consider. Do not discover other skills. To add a reviewer, add a row.

| Skill | Domain | Run when | Skip when |
|-------|--------|----------|-----------|
| `review-clean-code` | clean-code | Any source code file changed (any language). | Only docs, lockfiles, images, or plain config (JSON/YAML/env) changed. |
| `review-typescript` | typescript | Any `.ts`, `.tsx`, `.mts`, `.cts`, `.d.ts`, or `tsconfig*` file changed. | No TypeScript files or tsconfig changed. |
| `review-a11y` | a11y | Any `.tsx`, `.jsx`, `.html`, `.css`, or `.scss` file changed, or the diff touches interactive JSX elements, `role=`, `aria-*`, `tabIndex`, `alt=`, `<dialog>`, `onKeyDown`, `.focus()`, or CSS `outline`, `:focus`, `animation`, `@keyframes`. | Only non-UI code (server, config, build, tests, types, data utilities) changed, or refactors and renames that do not change rendered elements, attributes, or styles. |
| `review-css` | css | Any `.css`, `.scss`, `.sass`, `.less`, `.module.css`, `.module.scss`, or `.css.ts` file changed, or the diff touches `style={{`, `styled.`, `styled(`, `css\``, `sx=`, `@vanilla-extract`, Tailwind classes, or `className` together with style changes. | Only non-UI code (server, config, build, tests, types, data utilities) changed, or changes that do not touch styles, class names, or style props. |
| `review-vanilla-extract` | vanilla-extract | Any `.css.ts`, `.css.tsx`, or `.css.js` file changed, or the diff imports `@vanilla-extract/*`, or uses `assignInlineVars`, `setElementVars`, `recipe(`, `styleVariants`, `sprinkles`, `createTheme`, `createThemeContract`, `createVar`, `fallbackVar`, `globalStyle`, or `layer(`, or touches `VanillaExtractPlugin`/`vanillaExtractPlugin`, a `.vanilla.css` rule, or `@vanilla-extract/*` dependencies. | None of those files, imports, APIs, or config appear. |
| `review-html` | html | Any `.tsx`, `.jsx`, or `.html` file changed that adds or edits markup, including SSR document shells and rich-text renderer output, or the diff touches `<a`, `<button`, `<form`, `<input`, `<img`, `<picture`, `<video`, `<iframe`, `<dialog`, `<details`, `<table`, `<ul`, `<link`, `<script`, `target=`, `rel=`, `srcSet`, `sizes`, `loading=`, `fetchPriority`, `autoComplete`, `inputMode`, `popover`, or `dangerouslySetInnerHTML`. | No markup changed: only types, hooks, logic, or tests without JSX, or only styles, config, workflows, or docs. |
| `review-react` | react | Any `.tsx` or `.jsx` file changed, a `use*.ts` hook, a context, provider, or store file, or a React entry point (`ssr.*`, `client.*`, `routes.*`), or the diff imports `react` or `react-dom`, uses hooks, `lazy(`, `Suspense`, `createContext`, `forwardRef`, `createRoot`, or `hydrateRoot`, or changes `react` dependencies, React Compiler config, or React lint config. | No component, hook, or React entry code changed: only styles, `.css.ts`, workflows, build config, docs, or non-React logic. |
| `review-github-actions` | github-actions | Any file under `.github/workflows/` or `.github/actions/`, any `action.yml` or `action.yaml`, the `github-actions` entry of `.github/dependabot.yml`, or a script a workflow runs with secrets, or the diff adds `uses:`, `permissions:`, `secrets.`, `pull_request_target`, `workflow_run`, or `workflow_call`. | No workflow, action, or Dependabot actions config changed. |
| `review-webpack` | webpack | Any `webpack.config.*` or file under a `webpack/` folder, Babel, SWC, or TS loader config, `package.json` `sideEffects`, `exports`, `browserslist`, or build scripts, or a bundler or loader dependency changed, or the diff adds `import(` with `webpackChunkName`, `require.context`, `module.hot`, `__webpack_`, `DefinePlugin`, `splitChunks`, or `*-loader`. | No build config or bundler-specific code changed. |
| `review-google-analytics` | google-analytics | Any file under `analytics/`, `tracking/`, or `gtm/`, or named `*dataLayer*`, `*consent*`, or `*analytics*`, or the diff adds or changes `dataLayer`, `gtag(`, `TagManager`, the repo's analytics manager or event constants, `ecommerce`, `item_id`, `transaction_id`, or consent calls, or changes `react-gtm-module` or gtag dependencies. | No tracking, consent, or GTM bootstrap code changed. |
| `review-seo` | seo | Any SEO or head component, canonical, hreflang, or URL builder, JSON-LD or structured data, sitemap or `robots.txt` code, route, redirect, or status-code handling in SSR or server code, locale or site config, or bot detection and dynamic rendering, or the diff touches `Helmet`, `<head`, `<title`, `<meta`, `canonical`, `hreflang`, `ld+json`, `noindex`, `og:`, `res.status(`, `redirect(`, or internal link `href` builders. | No page, route, head, URL, locale, or server response code changed: only styles, tests, workflows, build config, or logic that does not reach rendered pages. |
| `review-contentful` | contentful | Any file named or under `*contentful*` or `cms/`, generated content types, migrations, `*.graphql`, Contentful app code or config, env or config files with Contentful settings, or `contentful` or `@contentful/*` dependencies, or the diff touches `createClient`, `getEntries`, `getEntry`, `documentToReactComponents`, `useContentfulLiveUpdates`, `ctfassets`, `@contentful/app-sdk`, or `CONTENTFUL_`. | No Contentful client, query, CMS component, content type, migration, or app code changed. |
| `review-javascript` | javascript | Any `.js`, `.jsx`, `.mjs`, or `.cjs` file changed, or a `.ts` or `.tsx` file whose logic changed (async code, array or object handling, error handling, modules, Node APIs), or `package.json` `type`, `engines`, `exports`, or `imports` changed, or the diff adds `await`, `Promise`, `fetch(`, `JSON.parse`, `catch`, `import(`, `require(`, `process.`, `child_process`, `Object.assign`, `structuredClone`, or `.then(`. | Only types (`.d.ts`, `interface` and `type` declarations), styles, markup without logic, docs, data, lockfiles, generated or vendored code, or formatting and renames. |

When a signal is unclear, run the reviewer. An unneeded review costs less than a missed one.

## Procedure

1. **Resolve the scope once.** Follow [references/review-skill.md](./references/review-skill.md) ("Resolve changes" section). Record:
   - the repo root path,
   - the exact diff command(s) (e.g. `git --no-pager diff <base>`),
   - the changed file list, including untracked files.
2. **Select reviewers.** For each registry row, decide run or skip from the file list and, if needed, the diff content. Print one line per reviewer, then continue without waiting for confirmation:

   ```text
   review-clean-code  → run   (3 .tsx and 2 .ts files changed)
   review-typescript  → skip  (no TypeScript files)
   ```

3. **Dispatch in parallel.** In a single response, start one `general-purpose` subagent per selected reviewer with the `task` tool. Give each subagent this prompt, filled in (`<skills-dir>` is the absolute path of the parent folder of this skill's base directory):

   ```text
   You are a read-only code reviewer. Never edit, create, or delete files, and never commit.
   Read and follow <skills-dir>/<skill>/SKILL.md, and the shared file it references.
   You are dispatched by review-orchestrator: skip "Resolve changes" and use this scope.
   Repo: <repo root>
   Diff command(s): <commands>
   Changed files: <file list>
   Return findings exactly in the "Findings format", or NO_FINDINGS.
   ```

4. **Collect results.** If a subagent fails, times out, or returns something that is not in the findings format, record the reviewer as failed and continue with the others.
5. **Merge.**
   - Remove duplicates: findings from different reviewers at the same location about the same issue. Keep the one with the higher severity and note both domains.
   - Sort P1 → P2 → P3, then by file.
   - Keep every finding, including P3. No cap.
6. **Report.** Follow [references/review-skill.md](./references/review-skill.md) ("User report" section). After the table, list the skipped reviewers and any failed reviewers with the reason.
7. **Stop.**
   - Run directly by the user: print the report, then wait for the user to say which findings to fix, with any adjusted fixes. Do not fix anything until the user replies.
   - Run by another skill: return the report and stop; the caller handles the next step.
