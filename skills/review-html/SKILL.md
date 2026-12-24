---
name: review-html
description: 'Review code changes for HTML: element choice for meaning and behaviour, valid content models and nesting, forms and input attributes, links, images and media attributes (srcset, sizes, loading, width/height), iframes, native platform features (dialog, popover, details), and resource hints. Use when asked to review HTML in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: HTML

Judge whether markup uses the right native element and attributes for the job and is valid HTML: correct nesting that parses the same on server and client, forms that work with browsers and password managers, links that behave like links, and images and media that load efficiently without layout shift.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only markup: JSX in `.tsx` and `.jsx`, `.html` files, SSR document shells and templates, and HTML produced by renderers or `dangerouslySetInnerHTML` strings.
2. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
3. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `html` as the domain.

## Severity guide

- **P1:** invalid or broken markup with real effect. E.g. `<div>` or `<ul>` inside `<p>`, `<a>` or `<button>` inside `<a>` or `<button>`, `<tr>` directly under `<table>` (the parser inserts `<tbody>` and hydration breaks), nested `<form>`; a `<button>` inside a form without `type` that submits by accident; navigation built as `<div onClick>` or `<button>` instead of `<a href>`, or `<a>` without a real `href` used as a button; duplicate `id` values or `htmlFor` pointing at a missing id; a password or payment field with the wrong `type` or `autocomplete`; an `<iframe>` with third-party or user content and no `sandbox`, or `allow-scripts` with `allow-same-origin` on untrusted content; `target="_blank"` to a user-supplied URL without `rel="noopener"`; `loading="lazy"` on the LCP image; an autoplaying `<video>` without `muted` and `playsInline`.
- **P2:** works, but a native element or attribute fits clearly better. E.g. `<img>` without `width` and `height` (layout shift); below-the-fold images without `loading="lazy"`; `srcSet` with `w` descriptors but no `sizes`; a hand-built modal, accordion, or tooltip where `<dialog>`, `<details>`, or `popover` fits; an input with a generic `type="text"` for email, phone, or URL, `type="number"` for postcodes or card numbers, or no `autoComplete` token on address, contact, or payment fields; JS validation that duplicates `required`, `pattern`, `min`, or `max`; a form submitted by a click handler or Enter-key handler instead of `onSubmit`; data shown in `<div>` grids instead of `<table>`, or a layout built with `<table>`; a list of items not in `<ul>` or `<ol>`; `<br>` for spacing; a `preload` for a resource not used early, or `preconnect` without `crossOrigin` for font or CORS requests; `download` on a cross-origin URL.
- **P3:** polish. E.g. `<time dateTime>` missing on dates, `<address>`, `<figure>` and `<figcaption>`, or `<picture>` with `<source type>` not used where they fit; `fetchPriority="high"` missing on the LCP image; `<b>` or `<i>` where `<strong>` or `<em>` is meant; redundant attributes (`type="text/javascript"`, `noopener` next to `noreferrer`); `enterKeyHint` missing on single-input search flows.

## Checklist

**Element choice**
- Navigation uses `<a href>` (a router `Link` that renders one). Actions use `<button type="button">`. One element is never both.
- Modals use `<dialog>` with `showModal()`. Menus, tooltips, and non-modal overlays use the `popover` attribute with `popoverTarget`. Disclosures use `<details>` and `<summary>`. Background content is blocked with `inert`.
- Tabular data uses `<table>` with `<thead>`, `<tbody>`, and `<th scope>`. Sibling items use `<ul>`, `<ol>`, or `<dl>`. Dates use `<time dateTime>`, contact info `<address>`, captioned media `<figure>` and `<figcaption>`.
- Page structure uses one `<main>` plus `<header>`, `<footer>`, `<nav>`, `<section>`, and `<article>` where the page has those parts.

**Content model and nesting**
- Nesting is judged on the elements that actually render. For design-system or wrapper components (`Box as="button"`, `Text`, `Flex`, `Heading`, `Link`), open the component to find its default element and `as` prop before judging what may go inside it.
- No block content (`<div>`, `<ul>`, `<p>`, `<h1>`–`<h6>`, `<table>`) inside `<p>`, `<span>`, `<button>`, or other phrasing-only parents. Check rich-text renderer output and HTML strings too.
- No interactive content inside interactive content (`<a>`, `<button>`, `<input>`, `<select>`, `<label>` inside `<a>`, `<button>`, or `<summary>`). A clickable card uses one link with the rest of the card as non-interactive content.
- Structure is complete: `<tr>` only in `<thead>`, `<tbody>`, or `<tfoot>`; `<li>` only in `<ul>`, `<ol>`, or `<menu>`; `<option>` only in `<select>` or `<datalist>`; `<dt>` and `<dd>` only in `<dl>`.
- No nested `<form>`; fields outside a form use the `form` attribute. Ids are unique, including in repeated components (generated with `useId`, not hard-coded).

**Forms and inputs**
- Every `<button>` in a form has an explicit `type`. Submission goes through `<button type="submit">` and the form's `onSubmit` or `action`.
- Inputs have the right `type` (`email`, `tel`, `url`, `search`, `password`, `date`) and a `name`. Numeric codes use `inputMode="numeric"` with `pattern`, not `type="number"`.
- `autoComplete` uses standard tokens (`given-name`, `family-name`, `email`, `tel`, `street-address`, `address-line1`, `postal-code`, `country`, `cc-number`, `cc-exp`, `cc-csc`, `one-time-code`, `new-password`, `current-password`). `autoComplete="off"` is not used to block password managers.
- Validation uses native constraints (`required`, `minLength`, `maxLength`, `pattern`, `min`, `max`, `step`). `noValidate` appears only when custom validation replaces them.
- Radios and checkboxes that belong together are grouped in `<fieldset>` with `<legend>`. A `<select>` has a `name` and a valid default option.

**Links**
- `href` is a real URL: not `#`, `javascript:`, or an unvalidated user value (allow `http`, `https`, `mailto`, `tel`).
- `target="_blank"` links to other sites carry `rel="noopener"` (plus `noreferrer` when the referrer must not be sent). Same-site links do not set `target` without a reason.
- `download` is used only for same-origin or blob URLs. In-page anchors point at an existing `id`.

**Images, media, and iframes**
- Every `<img>` has `width` and `height` that match its aspect ratio (or the ratio is reserved in CSS).
- The LCP or hero image is not lazy and has `fetchPriority="high"`. Below-the-fold images use `loading="lazy"` and `decoding="async"`.
- `srcSet` uses `w` descriptors with an accurate `sizes`; `x` descriptors only for fixed-size images. `<picture>` lists `<source type media srcSet sizes>` with the fallback `<img>` last.
- `<video>` that autoplays has `muted` and `playsInline`, sets `preload` (`metadata` or `none`) and a `poster`, and has `controls` unless it is decorative. `<audio>` never autoplays.
- `<iframe>` has `sandbox` with the minimum tokens, an `allow` list of only the needed features, `referrerPolicy`, `width` and `height`, and `loading="lazy"` when below the fold.

**Document head and resource hints**
- `<link rel="preload">` has `as` (plus `type`, `imageSrcSet`, or `crossOrigin` where needed) and the resource is used early in the page load. Fonts always carry `crossOrigin`.
- `preconnect` is limited to a few critical origins. `dns-prefetch` is only a fallback.
- Scripts use `defer`, `async`, or `type="module"` and do not block parsing. Inline `<script>` and `<style>` carry the CSP nonce when the repo uses one.
- `<html>` has `lang`, and the document has `<meta charset="utf-8">` and a `viewport` meta with `width=device-width, initial-scale=1`.

## Out of scope

- Accessibility (ARIA, accessible names, alt text quality, heading order, focus, keyboard, `<dialog>` focus handling, zoom limits in the viewport meta) → `review-a11y`. Native element and attribute choice stays here.
- Title, meta description, canonical, hreflang, robots, JSON-LD, Open Graph, and crawlable-link concerns → `review-seo`. Head resource hints, charset, and viewport stay here.
- React behaviour (keys, hooks, effects, hydration causes other than invalid nesting) → `review-react`. The invalid markup that causes a hydration mismatch stays here.
- CSS properties (`aspect-ratio`, `object-fit`, layout) → `review-css`.
- Types of element props and event handlers → `review-typescript`.
- Names, duplication, and complexity → `review-clean-code`.
- Anything a configured linter or formatter already enforces (for example `react/button-has-type`, `react/jsx-no-target-blank`, `react/iframe-missing-sandbox`, `react/void-dom-elements-no-children`, `jsx-a11y/anchor-is-valid`, Prettier).

## Authoritative sources

Use only when unsure whether a rule applies:

- WHATWG HTML Living Standard (content models, elements, attributes): https://html.spec.whatwg.org/multipage/
- MDN HTML reference: https://developer.mozilla.org/en-US/docs/Web/HTML
- web.dev Learn HTML: https://web.dev/learn/html
- React DOM components (JSX attribute names): https://react.dev/reference/react-dom/components
