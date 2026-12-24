---
name: review-a11y
description: 'Review code changes for web accessibility: semantics and accessible names, keyboard and focus, dialogs and overlays, forms, dynamic content, motion, and zoom. Use when asked to review a11y in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: a11y

Judge whether web UI changes work for screen reader and keyboard users, against WCAG 2.2 Level A and AA. Good code uses native HTML first and ARIA only when no native element fits.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only markup, JSX/TSX, CSS, and UI interaction code.
2. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
3. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `a11y` as the domain.

## Severity guide

- **P1:** WCAG A/AA violations and broken assistive technology behaviour. E.g. a `div` with only `onClick`, an icon-only button with no accessible name, a focus trap or focus not returned on dialog close, `outline: none` with no `:focus-visible` replacement, `aria-hidden` on a focusable element, a role without its required keyboard behaviour, an input with no label or errors not tied to the field, a drag-only action (2.5.7), blocked paste or autofill on login (3.3.8), auto-moving content over 5 seconds with no pause (2.2.2).
- **P2:** Best practice with real user friction. E.g. no focus or title update on route change, status messages not announced, positive `tabIndex`, redundant ARIA on a native element, targets under 24px with no spacing (2.5.8), animation without a `prefers-reduced-motion` guard, visible label text missing from the accessible name (2.5.3).
- **P3:** Polish. E.g. a verbose `aria-label`, alt text repeating adjacent text, skipped heading levels, missing `autocomplete` on non-critical fields.

## Checklist

**Semantics and names (native first)**
- Actions are `<button>`, navigation is `<a href>`, and lists, tables, headings, and landmarks use native elements.
- Every control has an accessible name, and the name contains the visible label text (2.5.3).
- Informative images have meaningful `alt`. Decorative images use `alt=""` and decorative SVG is `aria-hidden`.
- ARIA is used only when no native element fits. Roles carry their required states and properties (`aria-expanded`, `aria-controls`, `aria-selected`) and follow the matching APG pattern.
- `aria-hidden`, `inert`, and `hidden` are never applied to focusable content or to the ancestors of an open dialog.

**Keyboard and focus**
- Every pointer handler has a keyboard path, and custom widgets implement the APG key model (arrows, Esc, Home/End).
- Focus order follows DOM order. No positive `tabIndex`; `0` and `-1` are used on purpose.
- Focus is always visible. Any `outline` removal is paired with `:focus-visible` styling, and sticky headers or banners do not hide the focused element (2.4.11).
- Pointer targets are at least 24×24 CSS px or have equivalent spacing (2.5.8). Drag, swipe, and sort interactions have a single-pointer alternative (2.5.7).
- Content shown on hover or focus can be dismissed, hovered, and stays visible until dismissed (1.4.13).

**Dialogs, popovers, and overlays**
- Native `<dialog>` with `showModal()` or the `popover` attribute is preferred.
- A custom modal has `role="dialog"`, `aria-modal`, a name, initial focus, a focus trap, Esc to close, and focus returned to the trigger.
- Background content is `inert` while a modal is open.
- Menus and tooltips do not steal focus unexpectedly.

**Forms and authentication**
- Each input has a persistent `<label>` (not placeholder-only) and the correct `type` and `autocomplete` (1.3.5).
- Errors are linked with `aria-describedby`, flagged with `aria-invalid`, and written as text, not color alone. Focus moves to the first error or an error summary on submit.
- Login and checkout do not block paste or autofill, and do not require a cognitive test (such as a CAPTCHA) without an alternative (3.3.8).
- Multi-step flows prefill or offer data the user already entered (3.3.7).
- Help or contact links stay in a consistent place across pages (3.2.6).

**Dynamic content and SPA behaviour**
- Route changes move focus (to the `h1` or `main` with `tabIndex={-1}`) and update `document.title`.
- Async status messages (cart add, results count, errors) use `role="status"` or `aria-live="polite"`; `role="alert"` is for urgent messages only. The live region is in the DOM before its content changes.
- Loading states are exposed with `aria-busy` or text. Infinite scroll has a keyboard-reachable alternative.
- Auto-dismissing toasts give enough time or can be paused (2.2.1).

**Motion, color, and layout**
- Animation, parallax, and autoplay respect `@media (prefers-reduced-motion: reduce)`. Moving content longer than 5 seconds has pause, stop, or hide controls (2.2.2).
- Information is not conveyed by color alone. Flag contrast only when the diff shows hardcoded colors that clearly fail (under 4.5:1 for text, 3:1 for UI).
- Layout reflows at 320px. No `user-scalable=no` or `maximum-scale`. Text uses relative units and `overflow: hidden` does not clip zoomed content.

## Out of scope

- Names, duplication, and complexity → `review-clean-code`.
- Typing of ARIA and event props → `review-typescript`.
- CSS layout, architecture, and modern-CSS choices → `review-css`. The a11y effect of a style (focus outline, motion, zoom, contrast) stays here.
- HTML element and attribute choice for non-a11y reasons (valid nesting, forms, media, resource hints) → `review-html`.
- React patterns → `review-react`.
- SEO → `review-seo`.
- Performance → their own domain reviewers.
- Contrast measurement, rendered focus order, and real screen reader output (they need a browser or tooling).
- Anything `eslint-plugin-jsx-a11y` or another configured linter already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- What's new in WCAG 2.2: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- ARIA Authoring Practices Guide: https://www.w3.org/WAI/ARIA/apg/
- MDN Accessibility: https://developer.mozilla.org/en-US/docs/Web/Accessibility
