---
name: review-html
description: 'Review code changes for HTML: element choice for meaning and behaviour, valid content models and nesting, forms and input attributes, links, images and media attributes (srcset, sizes, loading, width/height), iframes, native platform features (dialog, popover, details, invoker commands), HTML injection, and the document head and resource hints. Use when asked to review HTML in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: HTML

Judge whether markup uses the right native element and attributes for the job. Good HTML is valid and parses the same on server and client, its forms and links work the way browsers expect, and its images and media load efficiently without layout shift.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at JSX, `.html` files, SSR document shells and templates, HTML strings, and rich text renderer output.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `browserslist` or bundler targets. `<dialog>`, `<details>`, and `inert` are widely available. `popover`, `<details name>`, invoker commands (`command`, `commandfor`), `closedby`, and `fetchpriority` are Baseline Newly available: use them if the targets include them, or as enhancement. `interestfor`, customizable `<select>`, `hidden="until-found"`, and speculation rules have limited support: enhancement only.
   - Config: the design-system components that render native elements, the image component or CDN helper, and the CSP (nonces, Trusted Types).
   - Lint: which `eslint-plugin-react` and `jsx-a11y` rules are enforced (e.g. `react/button-has-type`, `react/jsx-no-target-blank`, `react/iframe-missing-sandbox`).
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** invalid, broken, or unsafe markup with a real effect. E.g. `<div>` inside `<p>`, or a link inside a link; a nested `<form>`; a `<button>` without `type` that submits a form by accident; navigation built as `<div onClick>`; a duplicate `id` that breaks a label; untrusted HTML or URLs rendered without a check; untrusted content in an `<iframe>` with no `sandbox`; `loading="lazy"` on the LCP image.
- **P2:** works, but a native element or attribute fits clearly better. E.g. `<img>` without `width` and `height`; `srcSet` with `w` descriptors but no `sizes`; a hand-built modal or accordion where `<dialog>` or `<details>` fits; `type="text"` for an email; `type="number"` for a card number; a missing `autoComplete` token; tabular data in `<div>` grids; a `preload` for a resource not used early.
- **P3:** polish. E.g. a date without `<time dateTime>`; `<figure>` or `<picture>` not used where it fits; a redundant attribute (`type="text/javascript"`); a missing `enterKeyHint` on a search field.

## Checklist

**Element choice**
- Navigation uses `<a href>` (or a router `Link` that renders one). Actions use `<button type="button">`. One element is never both.
- Modals use `<dialog>` with `showModal()`, which already blocks the background. Custom modals set `inert` on the background.
- Menus and non-modal overlays use `popover`. Disclosures use `<details>` and `<summary>`, with a shared `name` for exclusive accordions.
- Buttons that open a dialog or popover use `commandfor` and `command`, or `popoverTarget`, where the targets allow it.
- Tabular data uses `<table>` with `<thead>`, `<tbody>`, and `<th scope>`; tables are not used for layout. Sibling items use `<ul>`, `<ol>`, or `<dl>`. Dates use `<time dateTime>`, and captioned media uses `<figure>`.
- Page structure uses one visible `<main>`, plus `<header>`, `<footer>`, `<nav>`, `<section>`, and `<article>` where the page has those parts.
- Headings follow the document structure and are not chosen for their size. `<br>` is not used for spacing.

**Content model and nesting**
- Nesting is judged on the elements that actually render. For wrapper components (`Box as="button"`, `Text`, `Link`), open the component to find its element first.
- No block content (`<div>`, `<ul>`, `<p>`, headings, `<table>`) inside `<p>`, `<span>`, `<button>`, or other phrasing-only parents. Check rich text output and HTML strings too.
- No interactive content inside `<a>` or `<button>`, and none inside `<summary>` where it would fight the toggle. A clickable card has one main link.
- `<tr>` sits in an explicit `<thead>`, `<tbody>`, or `<tfoot>`. The parser adds a missing `<tbody>`, which breaks hydration.
- `<li>` sits in `<ul>`, `<ol>`, or `<menu>`, and `<dt>` and `<dd>` sit in `<dl>` (or a `<div>` directly inside it).
- No nested `<form>`; fields outside a form use the `form` attribute. Ids are unique, also in repeated components, and every `htmlFor` and in-page anchor points at an existing id.

**Forms and inputs**
- Every `<button>` in a form has an explicit `type`. Submission goes through a submit button and the form's `onSubmit` or `action`, not click or Enter handlers.
- Each input has a `<label>`, a `name`, and the right `type` (`email`, `tel`, `url`, `search`, `password`, `date`). Numeric codes use `inputMode="numeric"` with `pattern`, not `type="number"`.
- `autoComplete` uses standard tokens (`given-name`, `email`, `street-address`, `postal-code`, `cc-number`, `one-time-code`, `new-password`, `current-password`). `off` is not used to block password managers.
- Validation starts from native constraints (`required`, `minLength`, `pattern`, `min`, `max`, `step`). `noValidate` appears only when custom validation replaces them.
- Related radios and checkboxes are grouped in `<fieldset>` with `<legend>`. A `<select>` has a valid default option.

**Links**
- `href` is a real URL, not `#` or `javascript:`.
- `target="_blank"` is used with a reason. Browsers already imply `noopener`, so add `rel` only for old targets, or `noreferrer` when the referrer must not be sent. `rel="opener"` is not used for sites you do not control.
- `download` is used only for same-origin or blob URLs.

**Images, media, and iframes**
- Every `<img>` has `alt`, and `width` and `height` that match its aspect ratio (or the ratio is reserved in CSS).
- The LCP or hero image is not lazy and has `fetchPriority="high"`, on one image only. Images below the fold use `loading="lazy"`.
- `srcSet` uses `w` descriptors with an accurate `sizes`; `x` descriptors are only for fixed-size images. `<picture>` lists its `<source>` elements before the fallback `<img>`.
- An autoplaying `<video>` has `muted` and `playsInline` (iOS needs it). Videos set `preload` and a `poster`, and have `controls` unless decorative. Spoken content has a captions `<track>`.
- An `<iframe>` has a `title`, an `allow` list of only the needed features, set dimensions, and `loading="lazy"` when below the fold.
- An `<iframe>` with untrusted content has `sandbox` with the fewest tokens. `allow-scripts` with `allow-same-origin` is never used for content on your own origin, because it can remove its own sandbox.

**Injection**
- Untrusted HTML is sanitized before it reaches `innerHTML`, `dangerouslySetInnerHTML`, `insertAdjacentHTML`, `document.write`, or `srcdoc`.
- User-supplied URLs in `href`, `src`, `action`, or `formAction` allow only safe schemes (`http`, `https`, `mailto`, `tel`).
- Inline scripts and styles carry the CSP nonce when the repo uses one. Third-party scripts at a fixed version have `integrity` and `crossOrigin`.
- Data embedded in a `<script>` tag escapes `<`.

**Document head and resource hints**
- The document has `<!doctype html>`, `<html lang>`, `<meta charset="utf-8">` in the first 1024 bytes, and a `viewport` meta with `width=device-width, initial-scale=1`. Text in another language or direction has its own `lang` or `dir`.
- `<link rel="preload">` has `as` (plus `type`, `imageSrcSet`, and `imageSizes` where needed), and the resource is used early. Font preloads always carry `crossOrigin`. Modules use `modulepreload`.
- `preconnect` is limited to a few critical origins, with `crossOrigin` for font and CORS requests.
- Scripts use `defer`, `async`, or `type="module"` and do not block parsing.

## Out of scope

- Visual styling of the markup.

## Authoritative sources

Use only when unsure whether a rule applies:

- WHATWG HTML Living Standard (content models, elements, attributes): https://html.spec.whatwg.org/multipage/
- MDN HTML reference: https://developer.mozilla.org/en-US/docs/Web/HTML
- Baseline status and browser support: https://webstatus.dev/
- React DOM components (JSX attribute names): https://react.dev/reference/react-dom/components
