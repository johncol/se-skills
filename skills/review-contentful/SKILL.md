---
name: review-contentful
description: 'Review code changes for Contentful: delivery, preview, and management tokens and hosts, query efficiency (content_type, select, include, limit, pagination), unresolved links and null safety, locales, generated types and content model changes, migrations, rich text rendering, Images API params, live preview, caching and webhooks, and custom Contentful apps (app-sdk). Use when asked to review Contentful in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: Contentful

Judge whether code reads and changes Contentful content safely and efficiently: the right token and host for each environment, lean queries, rendering that survives missing or unpublished links, content model changes made through code, and custom apps that use the App SDK correctly.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only Contentful code: clients and content stores, queries (`getEntries`, `getEntry`, `getAssets`, sync, GraphQL), CMS components and their content-type registry, generated content types, migrations and content scripts, rich text renderers, image URL builders (`ctfassets.net`), live preview wiring, webhooks and cache purges, Contentful app code (`@contentful/app-sdk`, `react-apps-toolkit`, app config JSON), and env or config files that hold Contentful space, environment, or token settings.
2. Check what the repo supports before suggesting anything:
   - Library versions per package (they can differ across apps in a monorepo): `contentful` (chain modifiers `withoutUnresolvableLinks`, `withAllLocales`, `withoutLinkResolution` and typed `EntrySkeletonType` need 10+), `contentful-management`, `contentful-migration`, `@contentful/rich-text-react-renderer` and `rich-text-types`, `@contentful/live-preview` (the GraphQL `query` option for `useContentfulLiveUpdates` needs 3.0+), `@contentful/app-sdk`, and the type generator. Never suggest APIs the installed version does not support.
   - Config: how the repo creates clients (a shared content store or client factory), which env variables select space, environment, host, and token, how CMS components are mapped to content types (for example a content-type to component registry), where generated types live and how they are regenerated, and where migrations live. Follow these patterns; do not suggest a new client or a parallel registry.
   - Lint: whether type generation, tests, or CI checks cover content types. Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `contentful` as the domain.

## Severity guide

- **P1:** leaks, outages, or broken pages from content. E.g. a Content Preview or Content Management token in client code, a client bundle, or a public env variable; a secret (API key, token) stored in Contentful app parameters that app locations can read in the browser; the preview host or a non-master environment wired into production; a link or asset field read without a null check, so an unpublished or deleted entry crashes the page; a query loop that calls `getEntry` per item (N+1) or fetches without `content_type` and `limit` on a hot path; a content model change made by hand or at runtime instead of a migration, or a migration that deletes or changes a field type without moving existing data; generated types edited by hand; a webhook handler that does not verify the signature or secret; a new content type rendered without a registry entry, so it silently renders nothing; a rich text `dangerouslySetInnerHTML` of unescaped content.
- **P2:** works, but slow, fragile, or hard to edit. E.g. `include` deeper than needed or missing so the page makes follow-up requests; no `select` on large entries where only a few fields are used; pagination that ignores `total` or uses a fixed `limit` that content will outgrow; locale passed inconsistently, or `withAllLocales` where one locale is needed; image URLs without `w`, `fm`, or `q` params; a rich text renderer without handlers for embedded entries, assets, or hyperlinks that the model allows; live preview wired without the inspector attributes or update hooks the repo uses; caching that never invalidates on publish; an app field editor that does not call `sdk.window.startAutoResizer()` or writes with `sdk.field.setValue` on every keystroke without need.
- **P3:** polish. E.g. a field ID used as an inline string where the generated type exposes it, a content-type ID repeated instead of a constant, a migration without a clear description, an app `README` or config that does not match the code, mock fixtures that do not match the generated type.

## Checklist

**Tokens, hosts, and environments**
- Delivery tokens are the only tokens in client code. Preview tokens stay on the server or behind preview-only routes. Management tokens never leave server scripts and CI.
- Space, environment, host (`cdn` vs `preview`), and tokens come from the repo's config, and production cannot point at preview or a sandbox environment.
- Contentful app parameters and installation config hold no secrets. Secrets live in `Secret` parameters read only by App Functions or a backend.

**Queries and efficiency**
- Queries go through the repo's shared client or store and set `content_type`, `limit`, and `select` where they fit. Related entries come from `include` or one `sys.id[in]` query, not per-item `getEntry` calls.
- Pagination reads `total` and loops, or uses the sync API for full exports (sitemaps, search indexes).
- GraphQL queries stay within complexity limits and request only used fields.
- Requests on hot paths are cached, and caches are purged on publish or have a short, deliberate TTL.

**Links, null safety, and locales**
- Every link, asset, and optional field is treated as possibly missing (unpublished, deleted, or unresolved) before it is read.
- The locale passed to queries matches the page locale, with fallback behaviour that matches the space's locale settings.
- Typed client modifiers or generated types reflect whether links are resolved.

**Content model, types, and migrations**
- Content model changes ship as migration scripts in the repo's migrations folder, are reversible or move existing data, and match the generated types.
- Generated types are regenerated with the repo's command, not edited by hand. New content types are added to the component registry.
- Field validations in the model match what the code assumes (required fields, allowed link types, enum values).

**Rendering: rich text and images**
- Rich text uses `documentToReactComponents` (or the repo's wrapper) with `renderNode` and `renderMark` handlers for every node type the model allows, including embedded entries, assets, and hyperlinks.
- Images use Images API params (`w`, `h`, `fit`, `fm=webp` or `avif`, `q`) and the asset's own `width`, `height`, and `description`.

**Live preview, webhooks, and apps**
- Live preview is enabled only in preview mode, with the repo's provider and inspector attributes, and the update hook receives the original entry.
- Webhook handlers verify the secret or signature, are idempotent, and respond fast.
- Custom apps use `@contentful/app-sdk` and `react-apps-toolkit` hooks for the right location (field, config screen, sidebar), save config through `onConfigure`, and keep the app definition config (`contentful-config.json` or similar) in sync with the code.

## Out of scope

- Markup and elements in rendered rich text → `review-html`. Which renderer handlers exist stays here.
- React structure of CMS components and where queries run (effect, loader, or server) → `review-react`.
- SEO meaning of content (titles, canonical, structured data, sitemap rules) → `review-seo`. Sitemap queries that fetch from Contentful stay here.
- Types beyond the generated content types → `review-typescript`.
- Promise, error, and built-in usage around client calls → `review-javascript`.
- Names and duplicated helper logic → `review-clean-code`.
- CI workflow mechanics that run migrations or cache purges → `review-github-actions`.
- Anything a configured linter or formatter (ESLint, Prettier) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- contentful.js (client, chain modifiers, link resolution): https://github.com/contentful/contentful.js/blob/master/ADVANCED.md
- Content Delivery API reference (query params, limits, include): https://www.contentful.com/developers/docs/references/content-delivery-api/
- Rich text React renderer: https://github.com/contentful/rich-text/tree/master/packages/rich-text-react-renderer
- App SDK reference: https://www.contentful.com/developers/docs/extensibility/app-framework/sdk/
