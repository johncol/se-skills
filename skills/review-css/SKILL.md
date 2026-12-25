---
name: review-css
description: 'Review code changes for CSS: layout (grid, flex, gap, subgrid vs absolute positioning), sizing and units, cascade and specificity (@layer, :where, !important), custom properties and tokens, responsive design (container queries), animation and rendering performance, fonts, user preferences, native replacements for JS, Baseline browser support, and CSS Modules, Tailwind, vanilla-extract, and inline style specifics. Use when asked to review CSS in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: CSS

Judge whether styles are resilient, maintainable, and use the right modern tool for the job. Good CSS survives longer text, other viewports, and other locales; keeps specificity low; uses tokens instead of literals; and replaces JavaScript and hacks as far as the repo's browser targets allow.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at stylesheets, CSS Modules, vanilla-extract `.css.ts` files, CSS-in-JS, `style` props, Tailwind classes, and JavaScript that measures or sets layout.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `browserslist` and bundler targets decide which features fit.
     - Baseline Widely available: use freely. This now includes subgrid, `:has()`, native nesting, container queries, `color-mix()`, `light-dark()`, `text-wrap: balance`, and `overflow: clip`.
     - Baseline Newly available: use if the targets include it, or as progressive enhancement. E.g. anchor positioning, `@scope`, `@starting-style`, `@property`, scroll-driven animations, view transitions, `field-sizing`, `content-visibility`, relative color, style queries, `text-box-trim`, `sibling-index()`.
     - Limited: never required; only inside `@supports` with an acceptable fallback. E.g. `interpolate-size`, `if()`, `@function`, `corner-shape`, `text-wrap: pretty`, scroll-state queries, `reading-flow`.
     - Statuses move. Check the Baseline source below before flagging support or suggesting a feature that is not Widely available. With no targets in the repo, treat Newly available as enhancement only.
   - Config: `postcss.config.*` (`autoprefixer`, `postcss-preset-env`), the `sass` version, the CSS Modules options, the Tailwind major version, and the design token source.
   - Lint: which `stylelint` rules are enforced (e.g. `declaration-no-important`, `selector-max-id`, `max-nesting-depth`).
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** broken layout, or support the repo cannot give. E.g. a fixed `height` that clips text; hard-coded offsets or negative margins that overlap siblings when text wraps; `100vh` on a full-screen mobile region; `100vw` that causes horizontal scroll; an out-of-target feature with no fallback; a new `!important` or ID selector that overrides another component's styles; a layout value measured in JS that goes stale on resize.
- **P2:** fragile or costly to maintain, with a clearly better tool. E.g. absolute positioning or JS measuring where grid, flex, or `sticky` fits; child margins instead of `gap`; animating `width`, `height`, `top`, or `left`; a `@media` query that is really about the container; `font-size` in `px`; a literal where a token exists; a selector tied to DOM structure; a `z-index` outside the repo's scale.
- **P3:** polish. E.g. the padding-top ratio hack instead of `aspect-ratio`; four equal offsets not written as `inset`; `text-wrap: balance` missing on headings; an unneeded vendor prefix.

## Checklist

**Layout and sizing**
- Page and component layout use grid or flex, not floats. `position: absolute` is only for overlays, badges, and elements pinned to a positioned ancestor.
- Spacing between siblings uses `gap`, not child margins or `> * + *`.
- Rows or columns that must align across nested components use `subgrid`, not repeated track sizes.
- Grid tracks with long content use `minmax(0, 1fr)` to avoid blowout. Card grids use `repeat(auto-fit, minmax(min(100%, <min>), 1fr))` instead of stacked breakpoints.
- Containers that hold text have no fixed `height` or `width`. Use `min-height`, `max-inline-size`, or intrinsic sizes.
- Fluid sizes use `clamp()`, `min()`, or `max()` with a `rem` bound, not `vw` alone.
- Ratios use `aspect-ratio`, with `object-fit` for media. Sticky elements use `position: sticky`, not scroll listeners, and no ancestor with `overflow: hidden` breaks them (use `overflow: clip`).
- Full-height regions use `dvh`, `svh`, or `lvh`, not plain `100vh`. Full width uses `100%`, not `100vw`, which includes the scrollbar. Fixed edge UI respects `env(safe-area-inset-*)`.
- Popups tied to a trigger use anchor positioning where targets allow, with a safe fallback, instead of `getBoundingClientRect`.
- Logical properties (`margin-inline-end`, `inset-inline-start`, `padding-block`) replace physical ones when the app supports RTL or other writing modes.

**Cascade, specificity, and selectors**
- Specificity is controlled with `@layer`, not longer selectors. The layer order is declared once, and third-party styles sit in a low layer.
- No new `!important` outside a documented utility layer, and no ID selectors. Normal unlayered styles beat layered ones, but `!important` reverses the order: a layered `!important` beats an unlayered one, and earlier layers beat later ones.
- Reset and default selectors use `:where()` for zero specificity.
- Selectors stay at three levels or fewer and are not tied to tag names or DOM structure. Nesting stays shallow, with no `&-suffix` string building.
- `:has()` replaces parent state classes toggled by JS, scoped narrowly.
- Styles do not leak between components.

**Values, tokens, and units**
- Colors, spacing, radii, durations, breakpoints, and `z-index` values come from design tokens. A literal that duplicates a token, or appears three or more times, is a finding.
- No magic numbers for offsets (`top: 37px`); express the relationship with `inset`, grid placement, or `calc()` and tokens.
- Typography uses `rem` or `em`, and `line-height` is unitless.
- State colors derive from tokens with `color-mix()` or relative color. Theme colors use `color-scheme` with `light-dark()` instead of duplicated blocks.
- `@property` declares `syntax` and `inherits`, plus `initial-value` unless `syntax` is `*`.
- Shorthands (`background`, `font`, `transition`, `grid`) do not reset longhands by accident.
- A component that owns an overlay uses `isolation: isolate`, and overlays use the top layer (`dialog`, `popover`) before a high `z-index`.

**Responsive design and user preferences**
- Component-level responsiveness uses `@container`. `@media` is for viewport and user preferences.
- Media queries use the repo's breakpoints, with no one-off values, and prefer range syntax (`width >= 48rem`).
- Hover styles that must not apply on touch are gated by `@media (hover: hover)`.
- Long text is handled on purpose: `overflow-wrap: anywhere`, `min-width: 0` on flex children, and `-webkit-line-clamp` for multi-line truncation.
- Motion respects `prefers-reduced-motion`. Focus styles stay visible.
- State is not shown only with `background` or `box-shadow`, which disappear in `forced-colors` mode.
- Pages that people print have usable `@media print` styles.

**Animation and rendering performance**
- Transitions list explicit properties; no `transition: all`.
- Animations change `transform`, `opacity`, `filter`, `translate`, `scale`, or `rotate`, not layout properties. Height to `auto` uses `grid-template-rows: 0fr` to `1fr`, or `interpolate-size` as enhancement.
- `will-change` is set only on elements about to animate.
- Enter and exit effects use `@starting-style` with `transition-behavior: allow-discrete`, and page transitions use View Transitions, where targets allow.
- Scroll-linked effects use scroll-driven animations as enhancement, not scroll listeners.
- Web fonts set `font-display`, load only the weights and character sets used, and have a fallback matched with `size-adjust` to limit layout shift.
- Long offscreen sections can use `content-visibility: auto` with `contain-intrinsic-size`. Content that loads late has its space reserved.

**Native CSS instead of JavaScript or hacks**
- Carousels use `scroll-snap-type`. Textareas grow with `field-sizing: content` as enhancement. Native controls use `accent-color` before custom rebuilds.
- Modals and panels that scroll use `overscroll-behavior: contain`, and `scrollbar-gutter: stable` where a scrollbar causes a shift.
- Scrollbars are themed with `scrollbar-color` and `scrollbar-width`, not JS.
- Vendor prefixes appear only where the repo does not generate them.

**Tool-specific**
- CSS Modules: `composes` is used sparingly, and `:global(...)` is small and targeted.
- vanilla-extract: tokens come from the theme contract, variants use `recipe()` or `styleVariants()`, and `globalStyle` selectors are narrow.
- Inline and CSS-in-JS: `style` carries only dynamic values, ideally as custom properties (`style={{ '--progress': value }}`). Pseudo-states and media queries are not faked with JS state. Styled components are not created during render.
- Tailwind: built-in utilities and theme tokens before arbitrary values (`top-[37px]`). Class names are complete strings, not built by concatenation, so the scanner finds them.

## Out of scope

- Visual design choices, and anything that needs a rendered page to judge (measured contrast, visual regressions).

## Authoritative sources

Use only when unsure whether a rule applies:

- Baseline status and browser support: https://web-platform-dx.github.io/web-features/ and https://webstatus.dev/
- MDN CSS reference (per-feature compatibility): https://developer.mozilla.org/en-US/docs/Web/CSS
- CSS Cascade Level 5 (layers and `!important`): https://www.w3.org/TR/css-cascade-5/
- web.dev Learn CSS: https://web.dev/learn/css
