---
name: review-orchestrator
description: 'Review code changes by dispatching domain-specific review skills (clean code, security, TypeScript, React, CSS, accessibility, ...) to parallel subagents and merging their findings into one report. Use when asked to review my changes, code review this, or run a review, and when another skill needs a review. Report only; never edits code.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review orchestrator

Coordinate, don't review. Decide which domain reviewers apply to the changes, run them in parallel subagents, and merge their findings into one report. Never edit code.

[references/review-skill.md](./references/review-skill.md) is the contract that you and every reviewer follow. The section names below are in that file.

## Reviewer registry

The only reviewers to consider. Do not discover other skills. To add a reviewer, add a row.

Run a reviewer when a changed file matches `Files`, or when an added, changed, or removed line matches `Diff signals`. `Skip when` overrides both.

| Skill | Files | Diff signals | Skip when |
|-------|-------|--------------|-----------|
| `review-clean-code` | Any source code or test file, in any language | — | — |
| `review-security` | Any source code or script; `package.json`, lockfiles, and package manager config; `.env*`; CI workflows; `Dockerfile*`, Compose, Kubernetes, and Terraform files; server, proxy, and header config | Auth, session, cookie, token, or permission code; request input, queries, `exec`, `eval`; raw HTML, redirects, `fetch(` with a variable URL; CORS, CSP; crypto, `Math.random`; uploads; secrets or public environment variables; `postinstall`; LLM or tool calls; removed checks | Only styles, docs, images, or static markup changed |
| `review-typescript` | `*.ts`, `*.tsx`, `*.mts`, `*.cts`, `tsconfig*` | A `typescript` or `@types/*` version change | — |
| `review-javascript` | `*.js`, `*.jsx`, `*.mjs`, `*.cjs`, `*.ts`, `*.tsx`, `*.mts`, `*.cts`; `.nvmrc`, `.node-version` | `package.json` `type`, `engines`, `exports`, `imports`, or `browserslist` | Only types, styles, or markup without logic changed |
| `review-react` | `*.jsx`, `*.tsx`, `use*.ts`, `use*.js`; context, provider, and store files; client, server, and route entry points | Imports from `react` or `react-dom`; hooks; `'use client'`, `'use server'`; React, React Compiler, or React lint versions and config | — |
| `review-html` | `*.html`, `*.jsx`, `*.tsx`; templates, SSR document shells, rich text renderers | HTML tags or attributes in strings; `dangerouslySetInnerHTML`, `innerHTML`, `srcdoc` | No markup or attribute changed |
| `review-a11y` | `*.html`, `*.jsx`, `*.tsx`, `*.css`, `*.scss`, `*.sass`, `*.less`, `*.css.ts` | `role`, `aria-*`, `tabIndex`, `alt`; `.focus()`, key handlers; `outline`, `:focus`, `animation`, `transition`; user-facing label or error text | Nothing that a user sees, hears, or operates changed |
| `review-css` | `*.css`, `*.scss`, `*.sass`, `*.less`, `*.css.ts`; PostCSS, Tailwind, and design token files | `style=`, `className` or `class` values, `styled.`, `styled(`, `` css` ``, `sx=`; `.style.` writes | — |
| `review-vanilla-extract` | `*.css.ts`, `*.css.tsx`, `*.css.js` | `@vanilla-extract/*` imports or versions; `assignInlineVars`, `setElementVars`; `VanillaExtractPlugin`, `.vanilla.css` rules | — |
| `review-webpack` | `webpack.config.*`, `webpack/**`; Babel and SWC config | `package.json` `sideEffects`, `exports`, `browserslist`, or build scripts; bundler, loader, or plugin versions; `import(`, `require.context`, `module.hot`, `__webpack_`, build-time `process.env.*` in client code | The repo does not build with webpack |
| `review-github-actions` | `.github/workflows/**`, `.github/actions/**`, `action.yml`, `action.yaml`, `.github/dependabot.yml`; scripts that a workflow runs | — | — |
| `review-google-analytics` | `analytics/**`, `tracking/**`, `gtm/**`, `*dataLayer*`, `*consent*`, `*analytics*` | `dataLayer`, `gtag(`, `TagManager`; the repo's analytics manager, hooks, or event names; `ecommerce`, `transaction_id`; consent calls; GTM or gtag versions; moved or removed code that fired events | — |
| `review-seo` | Head, metadata, canonical, hreflang, and URL builders; structured data; sitemaps, `robots.txt`; routes, redirects, and server responses; locale and site config; bot detection | `Helmet`, `<head`, `<title`, `<meta`, `canonical`, `hreflang`, `ld+json`, `noindex`, `og:`; status codes, redirects; internal link `href`s; main page content moved between server and client rendering | — |
| `review-contentful` | `*contentful*`, `cms/**`; generated content types, content migrations, Contentful `*.graphql`, Contentful apps | `contentful` or `@contentful/*` imports or versions; `getEntries`, `getEntry`, `documentToReactComponents`, `ctfassets`, `CONTENTFUL_`; `sys.id`, `fields.` on CMS entries | — |

When a signal is unclear, run the reviewer. An unneeded review costs less than a missed one.

## Procedure

1. **Resolve the scope once.** Follow "Resolve changes". Record the repo root, the exact diff commands, the changed files, the untracked files, and the repo guidance files that exist (listed in "Review rules"). If the scope is empty, say so and stop.
2. **Select reviewers.** For each registry row, decide run or skip from the file list, then from the diff content. Note the changed files that match each selected reviewer. Print one line per reviewer, then continue without waiting for confirmation:

   ```text
   review-clean-code  → run   (3 .tsx and 2 .ts files changed)
   review-webpack     → skip  (no build config or bundler code changed)
   ```

   If no reviewer applies, say so and stop.
3. **Dispatch in parallel.** In a single response, start one `general-purpose` subagent per selected reviewer with the `task` tool, or in batches if there is a limit on parallel subagents. Give each one this prompt, filled in (`<skills-dir>` is the absolute path of the parent folder of this skill's base directory):

   ```text
   You are a read-only code reviewer. Never edit, create, or delete files, and never commit.
   Read and follow <skills-dir>/<skill>/SKILL.md and the contract it references, <skills-dir>/review-orchestrator/references/review-skill.md.
   You are dispatched by review-orchestrator: skip "Resolve changes" and use this scope.
   Repo: <repo root>
   Diff command(s): <commands>
   Start with these files: <changed files that match this reviewer>
   Other changed files: <the rest, for context; review them if your domain applies>
   Untracked files (not in the diff, read in full): <list, or "none">
   Repo guidance: <files found in step 1, or "none">
   User's focus: <any focus the user asked for, or "none">
   Other reviewers run in parallel. Report everything your domain gives you a reason to flag; duplicates are merged later.
   Return findings exactly in the "Findings format", or NO_FINDINGS.
   ```

4. **Collect results.** If a result is not in the findings format, ask that subagent once to resend it in the format. If it still is not, or the subagent failed or timed out, record the reviewer as failed and continue with the others.
5. **Merge.** Reviewers overlap on purpose, so expect duplicates.
   - **Same issue, one finding.** Findings are duplicates when one fix resolves them all, even if the lines, rule ids, or wording differ. Keep the clearest problem, the most specific fix, the highest severity that a reviewer justified, every location, and every domain.
   - **Same line, different issues:** keep them all.
   - **Conflicting fixes:** keep one finding, with the fix that follows the repo's conventions. If they don't settle it, prefer the reviewer closest to the problem (for example, `review-react` over `review-javascript` for an effect), and mention the other option in the fix.
   - **Check before you report.** Open the code for every P1, and for any finding that looks doubtful or contradicts another. Drop findings that the code disproves or that are not caused by the change, and lower a severity that the impact does not support.
   - Keep every other finding, including P3. No cap.
   - Sort P1 → P2 → P3, then by file.
6. **Report.** Follow "User report". After the table, list:
   - the reviewers skipped, and any that failed, with the reason,
   - the findings dropped in the check, one line each with the reason,
   - changed files that no reviewer covered, if any (e.g. a `Makefile`).
7. **Stop.**
   - Run directly by the user: print the report, then wait for the user to say which findings to fix, with any adjusted fixes. Do not fix anything until the user replies.
   - Run by another skill: return the report and stop; the caller handles the next step.
