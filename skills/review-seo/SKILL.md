---
name: review-seo
description: 'Review code changes for technical SEO: canonical tags and URL hygiene, pagination and faceted URLs, hreflang and locale alternates, JSON-LD structured data, robots and snippet controls, head tags and Open Graph, status codes and redirects, sitemaps, crawlable links, server rendering and bot-specific rendering, and Core Web Vitals risks. Use when asked to review SEO in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: SEO

Judge whether search engines can crawl, understand, and index each page the way the business intends. Good pages have one canonical URL, correct locale alternates, structured data that matches what users see, the right status codes, and the same content for crawlers and users.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at head and metadata components, canonical, hreflang, and URL builders, structured data, sitemap and `robots.txt` code, routes, redirects, and status codes, locale and site config, internal links, how main content is rendered, and bot detection.
2. **Check what the repo uses** before suggesting anything:
   - Config: the existing SEO helpers and how they build URLs, locales, and structured data; which page types are meant to be indexed; whether pages render on the server; and whether bots get a separate render. Judge new code against these.
   - Lint: tests or CI checks that already cover metadata, structured data, or sitemaps.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** pages drop out of the index, rank for the wrong URL, or show the wrong locale. E.g. a canonical that points to another page, host, or locale; `noindex` or `Disallow` added to pages meant to rank; hreflang that is not reciprocal or uses an invalid code (`en-UK`); a missing page that returns 200; a permanent move served as a temporary or client-side redirect; structured data with a price that differs from the page; main content or head tags that exist only after client rendering; content that differs between the crawler and user render.
- **P2:** works, but signals are weak or inconsistent. E.g. URLs built by hand instead of the repo's helper; a redirect chain; `Product` markup without `priceCurrency` or `availability`; an internal link without a real `href`; an empty or duplicated title; a sitemap `lastmod` set to build time; filter URLs that are crawlable without a plan.
- **P3:** polish. E.g. a title far beyond display length; a missing `og:image` on a shareable page; `robots` values that repeat the defaults; `priority` or `changefreq` in a sitemap, which Google ignores.

## Checklist

**Canonical and URL hygiene**
- Each indexable page has exactly one absolute canonical, on the production host and in the page's locale, built by the repo's URL helper.
- Canonicals drop tracking, sort, and session params, and point to an indexable URL that returns 200.
- The canonical is in the server HTML, and client code does not change it.
- Each page of a paginated list has its own canonical (page 2 does not point to page 1) and is reachable through `<a href>` links.
- Filter and sort URLs have a clear plan: indexable, canonicalized, or not crawled.
- URL format is the same in canonicals, hreflang, sitemaps, and internal links (host, protocol, case, trailing slash).

**Robots and snippets**
- `robots` meta and `X-Robots-Tag` values are right for the page type. Non-production hosts stay out of the index, and production does not inherit that rule.
- A page that needs `noindex` is not also blocked in `robots.txt`, because crawlers would never see the `noindex`.
- `robots.txt` does not block CSS, JS, or APIs needed to render pages, and does not contain `noindex`.
- Limits on snippets and AI answers in Google Search use `nosnippet`, `data-nosnippet`, or `max-snippet`. The `Google-Extended` token controls Gemini use, not Search.

**Status codes, redirects, and crawling**
- Missing pages return 404 or 410 from the server, not a 200 error page or a redirect to the home page. Server errors return 5xx.
- Permanent moves use 301 or 308 from the server, in one hop, to the closest matching page. Temporary ones use 302 or 307 on purpose.
- Removed or renamed routes have redirects, and internal links point to the new URL.
- Automatic redirects by location or language do not stop crawlers from reaching other locales.
- Internal navigation uses `<a href>` with real URLs and descriptive text.

**Rendering**
- Content and links that should rank are in the server HTML, not loaded only on a click, scroll, or client fetch.
- No new bot-specific rendering: Google calls it a workaround and recommends SSR or static rendering. Where it already exists, the crawler gets the same content, links, head tags, and structured data as users.
- The change does not clearly hurt Core Web Vitals (a lazy LCP image, layout shift from late content, heavy blocking scripts).

**Hreflang and locales**
- Every locale version lists all alternates, including itself, with valid language and region codes, and the set is the same on each one.
- Alternate URLs are canonical, indexable, and on the right host. `x-default` points to the fallback or language selector.
- Hreflang lives in one place (head tags, HTTP headers, or sitemap), not in conflicting ones.

**Structured data**
- JSON-LD is valid, with `<` escaped as `\u003c`. It is in the server HTML; markup added by JS can leave prices and stock stale.
- Values come from the same data the page shows. Markup does not describe content users cannot see.
- `Product` has `name`, `image`, and `offers` with `price`, `priceCurrency`, and `availability`. Variants use `ProductGroup` with `variesBy` and `hasVariant`. Shipping and return details are included where the repo targets merchant listings.
- `BreadcrumbList` matches the visible breadcrumb. `Organization` and `WebSite` appear once, where the repo decides.
- No new markup only for rich results that Google has dropped (FAQ, HowTo, sitelinks search box). Do not flag it as missing.

**Head tags and social**
- Title and meta description are unique per page, built from real data, and in the server HTML.
- Open Graph and Twitter tags use absolute URLs, and `og:url` matches the canonical.
- Each page has one clear `<h1>`, and images that matter for search have a descriptive `alt`.

**Sitemaps**
- Sitemaps list only canonical, indexable URLs that return 200, on the right host for each locale. Files stay within 50,000 URLs and 50 MB uncompressed, split with an index.
- `lastmod` is a valid W3C date that reflects real content changes.
- New page types are added to the sitemap, and removed ones are taken out.

## Out of scope

- Keyword and content strategy.
- Rankings, and measured Core Web Vitals, which need field or lab data.

## Authoritative sources

Use only when unsure whether a rule applies:

- Canonical URLs: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- JavaScript SEO basics: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- Localized versions (hreflang): https://developers.google.com/search/docs/specialty/international/localized-versions
- Structured data gallery (supported types): https://developers.google.com/search/docs/appearance/structured-data/search-gallery
- Block indexing: https://developers.google.com/search/docs/crawling-indexing/block-indexing
