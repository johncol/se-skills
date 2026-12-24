---
name: review-seo
description: 'Review code changes for technical SEO on the web: canonical tags and URL hygiene, hreflang and locale alternates, JSON-LD structured data, robots meta and head tags, Open Graph, HTTP status codes and redirects, sitemaps, crawlable links, and parity between what crawlers and users get (SSR and dynamic rendering). Use when asked to review SEO in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: SEO

Judge whether search engines can crawl, understand, and index each page the way the business intends: one canonical URL per page, correct locale alternates, valid structured data that matches the visible content, intended robots directives, correct status codes, accurate sitemaps, and the same content for crawlers and users.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only code that changes what crawlers get: SEO and head components (`Helmet`, `<head>` tags), canonical, hreflang, and URL builders, JSON-LD and structured data, sitemap and `robots.txt` generation, routes, redirects, and status codes in SSR or server handlers, locale and site config, internal link markup, and bot detection or dynamic rendering logic.
2. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section). Read the repo's existing SEO helpers (for example `seo/`, `seo-*.ts` utils, sitemap scripts) first, and judge new code against how they build URLs, locales, and structured data.
3. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `seo` as the domain.

## Severity guide

- **P1:** pages drop out of the index, rank for the wrong URL, or show the wrong locale. E.g. a canonical that points to another page, a non-200 URL, a different host or locale, or a URL with tracking, sort, or session params; two canonicals on one page; `noindex` or a `robots.txt` `Disallow` added to pages meant to rank (or removed from pages that must not); hreflang alternates that are not reciprocal, use invalid codes (`en-UK`), point to non-canonical or redirected URLs, or miss the self-reference; a missing page that returns 200 (soft 404), or a permanent move served as 302 or by client-side redirect; JSON-LD that is invalid JSON, breaks out of the `<script>` tag (unescaped `<`), or states prices, availability, or ratings that differ from the page; a sitemap listing redirected, `noindex`, or non-canonical URLs; content, links, or head tags that differ between the crawler render and the user render beyond what dynamic rendering allows; head tags or JSON-LD rendered only on the client when the crawler render depends on SSR.
- **P2:** works, but signals are weak or inconsistent. E.g. canonical or hreflang URLs built by hand instead of the repo's URL helper (trailing slash, case, or host drift); redirect chains; missing `x-default` where the repo uses it; Product JSON-LD without `offers.priceCurrency`, `availability`, or a stable `@id`, or `Organization` and `WebSite` repeated on every page; `BreadcrumbList` that does not match the visible breadcrumb; internal links built with `onClick` or without a real `href`, so crawlers cannot follow them; a title or meta description that is empty, duplicated across a template, or built from placeholder data; a sitemap `lastmod` set to build time instead of the content change time; faceted or filter URLs that are crawlable and indexable without a plan.
- **P3:** polish. E.g. a title or description far outside typical display length, missing `og:image` or `twitter:card` on shareable pages, `og:url` that differs from the canonical, structured data properties that are recommended but optional, `robots` meta values that repeat the defaults.

## Checklist

**Canonical and URL hygiene**
- Each indexable page has exactly one absolute canonical, built by the repo's URL helper, on the production host, matching the page's locale.
- Canonicals drop tracking, sort, session, and pagination-irrelevant params, and point to a 200, indexable URL.
- URL format is consistent across canonicals, hreflang, sitemaps, and internal links (host, protocol, case, trailing slash).

**Hreflang and locales**
- Every locale version lists all alternates, including itself, with valid language-region codes, and the set is the same on every alternate (reciprocal).
- Alternate URLs are canonical, indexable, and on the right host for each locale. `x-default` follows the repo's pattern.
- Hreflang appears in one place (head tags or sitemap), not in conflicting forms.

**Structured data (JSON-LD)**
- JSON-LD is valid JSON, serialized safely (`<` escaped as `\u003c`), and rendered on the server.
- Types and properties match the page: `Product` with `offers` (`price`, `priceCurrency`, `availability`, `url`), `BreadcrumbList` matching the visible breadcrumb, `Organization` and `WebSite` once on the home page or site-wide as the repo decides.
- Values come from the same data the page shows, so prices, stock, and ratings never disagree.

**Robots, head tags, and social**
- `robots` meta and `X-Robots-Tag` values are intended for the page type, and environment guards keep non-production hosts out of the index.
- Title and meta description are unique per page, built from real data, and present in the server render.
- Open Graph and Twitter tags use absolute URLs, and `og:url` matches the canonical.

**Status codes, redirects, and crawling**
- Missing products, categories, and pages return 404 or 410 from the server, not a 200 error page.
- Permanent moves use 301 or 308 from the server, in one hop. Temporary states use 302 or 307 on purpose.
- Internal navigation uses `<a href>` with real URLs. Content that should rank is in the initial server HTML.
- When the repo serves a separate render to bots (dynamic rendering), content, links, head tags, and structured data match the user render, and bot detection changes do not cloak.

**Sitemaps**
- Sitemaps list only canonical, indexable, 200 URLs, stay within 50,000 URLs and 50 MB per file (split with an index), and use the right host per locale.
- `lastmod` reflects real content changes. Hreflang alternates in sitemaps, if used, follow the same rules as head tags.

## Out of scope

- Element choice, valid nesting, and resource hints, charset, and viewport in the head → `review-html`. Title, meta, canonical, hreflang, robots, JSON-LD, and Open Graph values stay here.
- Whether head tags are set from an effect or during render, as a React design choice → `review-react`. Head tags missing from the server render stay here.
- Accessible names and link text for screen readers → `review-a11y`.
- Core Web Vitals and page speed → their own domain reviewers.
- Names and types of SEO helpers → `review-clean-code` and `review-typescript`.
- Anything a configured linter or formatter (ESLint, Prettier) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- Canonical URLs: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- Localized versions (hreflang): https://developers.google.com/search/docs/specialty/international/localized-versions
- Product structured data: https://developers.google.com/search/docs/appearance/structured-data/product
- Sitemaps: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
