---
name: review-contentful
description: 'Review code changes for Contentful: delivery, preview, and management tokens and hosts, query efficiency (content_type, select, include, limit, pagination), rate limits, unresolved links and null safety, locales, generated types and content model changes, migrations, rich text rendering, Images API params, live preview, caching and webhooks, and custom Contentful apps (app-sdk). Use when asked to review Contentful in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: Contentful

Judge whether code reads and changes Contentful content safely and efficiently. Good code uses the right token and host for each environment, keeps queries lean, survives missing or unpublished links, and changes the content model through migrations.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at Contentful clients, queries (REST, GraphQL, sync), CMS components and their content-type registry, generated types, migrations and content scripts, rich text renderers, image URL builders, live preview, webhooks and cache purges, Contentful apps, and config that holds space, environment, or token settings.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `contentful`, `contentful-management`, `contentful-migration`, the rich text packages, `@contentful/live-preview`, `@contentful/app-sdk`, and the type generator. They can differ across apps in a monorepo. Gates: `contentful` 10 for the chain modifiers (`withoutUnresolvableLinks`, `withAllLocales`, `withoutLinkResolution`) and `EntrySkeletonType`; before 10, use `resolveLinks` and `removeUnresolved`. `@contentful/live-preview` 4 encodes `contentful` responses by itself and drops `encodeCPAResponse`. Check the changelog for anything else.
   - Config: how the repo creates clients, which variables select space, environment, host, and token, how components map to content types, how generated types are rebuilt, and where migrations live. Follow these patterns; do not suggest a second client or registry.
   - Lint: tests or CI checks that already cover content types or generated files.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** leaks, outages, or broken pages. E.g. a preview or management token in client code; production pointed at the preview host or a sandbox environment; a link read without a null check, so an unpublished entry crashes the page; one `getEntry` call per item on a hot path; a migration that deletes or changes a field and loses data; a webhook handler that does not verify the request; a new content type with no component, so it silently renders nothing.
- **P2:** works, but slow, fragile, or hard to edit. E.g. `include` deeper than needed; no `select` on large entries; a fixed `limit` that content will outgrow; a locale passed inconsistently; image URLs with no size or format; a rich text renderer that misses a node type the model allows; a cache that never updates on publish; no handling of rate limit errors.
- **P3:** polish. E.g. a content-type id repeated instead of a constant; a migration with no description; mock data that does not match the generated type.

## Checklist

**Tokens, hosts, and environments**
- Only delivery tokens appear in client code. Preview tokens stay on the server or behind preview-only routes. Management tokens never leave server scripts and CI.
- Space, environment, host, and token come from the repo's config. Production cannot point at preview or a sandbox.
- App parameters hold no secrets, unless they are installation parameters of type `Secret`, read only by App Functions or a backend.
- Preview routes check a secret before they turn on draft content, and preview responses are not cached or indexed.

**Links, null safety, and locales**
- Every link, asset, and optional field is treated as possibly missing (unpublished, deleted, archived, or beyond the `include` depth) before it is read. Required fields can be empty in preview.
- One broken entry does not take down the whole page.
- Client modifiers and generated types reflect whether links are resolved. Circular links do not cause endless loops or serialization errors.
- The locale in queries matches the page locale, and fallback behaviour matches the space's settings.

**Queries and efficiency**
- Queries go through the repo's shared client and set `content_type`, `limit`, and `select` where they fit.
- Related entries come from `include` (default 1, maximum 10) or one `sys.id[in]` query, not one call per item.
- Lists have an explicit `order`, so pages do not overlap. Pagination handles more than one page (the default limit is 100, the maximum 1,000). Full exports use cursor pagination or the sync API.
- GraphQL queries set `limit` on nested collections, and stay under 11,000 complexity points and the 8 KB query size.
- Responses stay under 7 MB. Lower the `include` depth or `limit`, or use `select`.
- Clients back off and retry on 429 errors.
- Hot paths are cached, and caches are purged on publish or have a short TTL chosen on purpose.

**Content model, types, and migrations**
- Model changes ship as migration scripts, not by hand or at runtime, and are tested in a sandbox environment first.
- Migrations keep existing data: add the new field, move the data, then remove the old one. Code that is live during the change works with both.
- Generated types are rebuilt with the repo's command, not edited by hand. New content types are added to the component registry.
- Validations in the model match what the code assumes (required fields, allowed link types, enum values), and code has a safe default for unknown values.
- New fields have help text that editors can understand.

**Rendering: rich text and images**
- Rich text uses `documentToReactComponents` or the repo's wrapper, with a handler for every node type the model allows, including embedded entries, assets, and hyperlinks.
- Content is not rendered as raw HTML without sanitizing. URLs entered by editors are checked for unsafe schemes.
- Images use Images API params (`w`, `h`, `fit`, `fm`, `q`), the asset's own `width` and `height`, and its `description` or a field for alt text.

**Live preview, webhooks, and apps**
- Live preview runs only in preview mode, with the repo's provider and inspector attributes. The update hook receives the original, unchanged entry.
- Webhook handlers verify the signature against the raw body, reject old timestamps, are safe to run twice, and respond fast.
- Management scripts respect rate limits, handle version conflicts, and can be run again safely.
- Custom apps use `@contentful/app-sdk` for the right location (field, config screen, sidebar), save settings through `onConfigure`, call `startAutoResizer()` in field editors, and do not call `setValue` on every keystroke without need.
- The app definition config matches the code.

## Out of scope

- The content itself, and editorial choices.

## Authoritative sources

Use only when unsure whether a rule applies:

- contentful.js (client, chain modifiers, link resolution): https://github.com/contentful/contentful.js/blob/master/ADVANCED.md
- Content Delivery API reference: https://www.contentful.com/developers/docs/references/content-delivery-api/
- Technical limits (rate, size, complexity): https://www.contentful.com/developers/docs/platform/technical-limits/
- Webhook request verification: https://www.contentful.com/developers/docs/extensibility/webhooks/request-verification/
- App SDK reference: https://www.contentful.com/developers/docs/extensibility/app-framework/sdk/
