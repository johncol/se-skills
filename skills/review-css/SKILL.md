---
name: review-css
description: 'Review code changes for CSS: layout (grid, flex, gap, subgrid vs absolute positioning), sizing and units, cascade and specificity (@layer, :where, !important), custom properties and tokens, responsive design (container queries), animation performance, native replacements for JS, Baseline browser support, and CSS Modules, vanilla-extract, and inline style specifics. Use when asked to review CSS in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: CSS

Judge whether styles are resilient, maintainable, and use the right modern tool for the job: layout that survives longer text, other viewports, and other locales; low specificity; tokens instead of literals; and native CSS instead of JavaScript or hacks, as far as the repo's browser targets allow.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only styles: `.css`, `.scss`, `.sass`, `.less`, CSS Modules, vanilla-extract `.css.ts` files, styled-components or `css` template literals, `style` props, and Tailwind classes in `.tsx` and `.jsx`.
2. Check what the repo supports before suggesting anything:
   - Browser targets: `browserslist` (in `package.json` or `.browserslistrc`) and any bundler targets. Recommend a feature only if it is Baseline Widely available, or if it is Newly available and the targets include it, or if it can be added as progressive enhancement (`@supports`) with an acceptable fallback. Never require a Limited feature. If the repo has no targets, treat Newly available features as enhancement only.
   - Toolchain: `postcss.config.*` (`autoprefixer`, `postcss-preset-env` `stage` and `features`), the `sass` or `sass-embedded` version, the `@vanilla-extract/css` version and bundler plugin, the CSS Modules `modules` options, the Tailwind major version, and the design token source (`tokens.css`, `theme.css.ts`, and similar).
   - Lint: which `stylelint` rules are already enforced (for example `declaration-no-important`, `selector-max-id`, `max-nesting-depth`, `no-unsupported-browser-features`). Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `css` as the domain.

## Severity guide

- **P1:** broken or unsafe layout, or support the repo cannot give. E.g. a fixed `height` or `max-height` that clips text, `height: 100vh` on a full-screen mobile region, `position: absolute` with hard-coded offsets or negative margins that overlap siblings when text wraps, a Limited or out-of-target feature with no `@supports` guard or fallback, a new `!important` or ID selector that overrides styles owned by another component, `100vw` that causes horizontal scroll, `z-index: 9999` with no stacking context, a layout value measured in JS and written to `style` that goes stale on resize.
- **P2:** fragile or costly to maintain, with a clearly better tool. E.g. absolute positioning, floats, or JS measuring where grid, flex, `position: sticky`, or anchor positioning fits, child margins instead of `gap`, `transition: all`, animating `width`, `height`, `top`, `left`, or `margin`, a `@media` query that is really about the component's container, `font-size` in `px`, a magic number or a duplicated color or spacing value where a token exists, a selector deeper than three levels or tied to DOM structure, physical properties in an RTL or i18n app, a JS tooltip, accordion, or carousel that native CSS covers, a `z-index` outside the repo's scale.
- **P3:** polish. E.g. the padding-top ratio hack instead of `aspect-ratio`, four equal offsets not written as `inset`, `text-wrap: balance` missing on headings, `:is()` where `:where()` would zero the specificity, a shorthand that resets more than intended, an unneeded vendor prefix.

## Checklist

**Layout and sizing: pick the right tool**
- Page and component layout use grid or flex. `position: absolute` is only for overlays, badges, and elements pinned to a positioned ancestor. Floats are not used for layout.
- Spacing between siblings uses `gap`, not child margins or `> * + *`.
- Rows or columns that must align across nested components use `subgrid`, not repeated track sizes.
- Grid tracks holding long content use `minmax(0, 1fr)` to avoid blowout; repeating card grids use `repeat(auto-fit, minmax(min(100%, <min>), 1fr))` instead of stacked breakpoints.
- Containers that hold text have no fixed `height` or `width`. Use `min-height`, `max-inline-size`, or intrinsic sizes (`fit-content`, `min-content`, `max-content`).
- Fluid sizes use `clamp()`, `min()`, or `max()` with a `rem` bound, not a stack of breakpoints and not `vw` alone.
- Ratios use `aspect-ratio`. Sticky headers and sidebars use `position: sticky` with `inset-block-start`, not scroll listeners.
- Full-height regions use `dvh`, `svh`, or `lvh` (or `min-height`), not plain `100vh`. Full width uses `100%`, not `100vw`, which includes the scrollbar.
- Overlays and popups that depend on a trigger use the `popover` attribute plus CSS, and anchor positioning (`anchor-name`, `position-anchor`, `position-area`) when targets allow, with a safe fallback. They do not measure the trigger with `getBoundingClientRect` and write `top` and `left`.
- Logical properties (`margin-inline-end`, `inset-inline-start`, `inline-size`, `padding-block`) replace physical ones when the app supports RTL or multiple writing modes.

**Cascade, specificity, and selectors**
- Specificity is controlled with `@layer` (reset, base, components, utilities) rather than longer selectors. Third-party and global styles sit in lower layers.
- No new `!important` outside a documented utility layer, and no ID selectors. Unlayered `!important` beats layered ones, so check the layer order.
- Reset and default selectors use `:where()` for zero specificity. `:is()` is used only when the specificity should stay.
- Selectors stay at three levels or fewer, are not tied to tag names or DOM structure, and one class styles one element. Native nesting stays shallow, and no `&-suffix` string building.
- `:has()` replaces JS-toggled parent state classes, scoped narrowly (not `:has(*)` on large subtrees). `:not(a, b)` replaces chained `:not()`.
- Styles do not leak between components: CSS Modules or a scoped solution, and `@scope` only as progressive enhancement.

**Values, tokens, and units**
- Colors, spacing, radii, durations, breakpoints, and z-index values come from design tokens (custom properties or the theme contract). A literal that duplicates a token, or appears three or more times, is a finding.
- No magic numbers for layout offsets (`top: 37px`); express the relationship (`inset`, `calc()` with tokens, grid placement).
- Typography uses `rem` or `em`, and `line-height` is unitless.
- State and variant colors derive from tokens with `color-mix()` or relative color syntax instead of hand-picked variants. Theme-dependent colors use `color-scheme` with `light-dark()` instead of duplicated `prefers-color-scheme` blocks. Prefer `oklch()` for new palette colors.
- Registered custom properties (`@property`) declare `syntax`, `inherits`, and `initial-value`, and are used when the property must animate or be type-checked.
- Custom properties set inline from TSX carry only dynamic values (`style={{ '--progress': value }}`); the rule that uses them lives in CSS.
- Shorthands (`background`, `font`, `transition`, `grid`) are not used where they reset longhands by accident.
- Z-index values come from a named scale. A component that owns an overlay uses `isolation: isolate` so its stacking context is clear.

**Responsive design**
- Component-level responsiveness uses `@container` with `container-type: inline-size` (and `container-name` when several containers exist). `@media` is for viewport and user-preference features.
- Media queries use range syntax (`width >= 48rem`) with the repo's breakpoint set. No one-off breakpoints.
- Hover styles that must not apply on touch are gated by `@media (hover: hover)`.
- Truncation and wrapping are handled on purpose: `text-wrap: balance` on headings, `overflow-wrap: anywhere` or `min-width: 0` on flex children that hold long text, `line-clamp` for multi-line truncation.

**Animation and performance**
- Transitions list explicit properties; no `transition: all`.
- Animations change `transform`, `opacity`, `filter`, or the individual `translate`, `scale`, and `rotate` properties, not `width`, `height`, `top`, `left`, or `margin`. To animate height to `auto`, use `grid-template-rows: 0fr` to `1fr`, or `interpolate-size: allow-keywords` behind `@supports`.
- `will-change` is set only on elements about to animate, never globally or permanently.
- Enter and exit effects use `@starting-style` with `transition-behavior: allow-discrete`, and page or state transitions use View Transitions, where targets allow, with a fallback that works without them.
- Scroll-linked effects use scroll-driven animations (`animation-timeline: scroll()` or `view()`) inside `@supports`, not scroll listeners.

**Native CSS instead of JavaScript or hacks**
- Snapping carousels use `scroll-snap-type` and `scroll-snap-align`. Disclosures can be styled with `::details-content`. Auto-growing textareas use `field-sizing: content` as enhancement. Native controls use `accent-color` before custom rebuilds.
- Scroll containers use `overscroll-behavior: contain` for modals and panels and `scrollbar-gutter: stable` where content changes cause layout shift. `overflow: clip` replaces `overflow: hidden` when no scroll container is wanted (`overflow: hidden` also breaks `position: sticky`). Scrollbars are themed with `scrollbar-color` and `scrollbar-width`, not custom JS scrollbars.
- Newer features (`if()`, `@function`, `corner-shape`, `sibling-index()`, `text-box-trim`, scroll-state queries, `reading-flow`) appear only with `@supports` and an acceptable fallback.
- Vendor prefixes appear only where the repo does not run Autoprefixer or `postcss-preset-env`.

**Tool-specific**
- CSS Modules: `composes` is used sparingly and `:global(...)` is small and targeted.
- vanilla-extract: tokens come from `createThemeContract` and `createTheme`, ordering uses `layer()`, variants use `recipe()` instead of string concatenation, `globalStyle` selectors are narrow, and `@media`, `@container`, and `@supports` stay inside `style()`.
- Inline and CSS-in-JS: pseudo-states, media queries, and container queries are not faked with JS state, and `style={{ position: 'absolute', top: n }}` is not used for layout. Styled components are not created inside render.
- Tailwind: use built-in utilities and theme tokens before arbitrary values (`top-[37px]`), and use `grid`, `gap-*`, and container variants where the version supports them.

## Out of scope

- Contrast, focus visibility and `outline` removal, `:focus-visible`, `prefers-reduced-motion`, target size, 320px reflow, zoom and `user-scalable`, hover-content dismissal, and keyboard and focus behavior of popovers and dialogs → `review-a11y`.
- Names of classes, variables, and tokens, duplicated logic outside styles, dead code, and comments → `review-clean-code`.
- Types of style props, theme objects, and vanilla-extract APIs → `review-typescript`.
- Which vanilla-extract API to use (`style`, `styleVariants`, `recipe`, `sprinkles`, contracts, vars, `assignInlineVars`) and `.css.ts` build-time rules → `review-vanilla-extract`. The CSS inside the style objects stays here.
- React component structure and hooks for measuring layout → `review-react`.
- Bundle and CSS payload size, and CSS loader and extraction config → `review-webpack`.
- SEO → `review-seo`.
- Core Web Vitals, critical CSS, and font loading → their own domain reviewers.
- HTML element choice → `review-html`.
- Rendered output, real contrast, and visual regressions (they need a browser).
- Anything a configured linter or formatter (`stylelint`, Prettier) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- Baseline status and browser support: https://web.dev/baseline and https://web-platform-dx.github.io/web-features/
- MDN CSS reference (per-feature compatibility): https://developer.mozilla.org/en-US/docs/Web/CSS
- web.dev Learn CSS: https://web.dev/learn/css
- W3C CSS specifications index: https://www.w3.org/Style/CSS/specs.en.html
