---
name: review-a11y
description: 'Review code changes for web accessibility (WCAG 2.2 A and AA): semantics and accessible names, keyboard and focus, pointer input, dialogs and overlays, forms, dynamic content, media, motion, color, zoom, and page structure. Use when asked to review a11y in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: a11y

Judge whether web UI changes work for people who use a screen reader, keyboard, zoom, or other assistive technology, against WCAG 2.2 Level A and AA. Good UI uses native HTML first, and ARIA only when no native element fits.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at markup, styles, UI interaction code, and user-facing text such as labels, errors, and alt text.
2. **Check what the repo uses** before suggesting anything:
   - Config: the design-system or headless UI components in the change, and the accessibility they already provide. Open the component before you flag something as missing. Also the repo's visually-hidden, focus, and live-region helpers.
   - Lint: which `eslint-plugin-jsx-a11y` rules are enforced, and whether axe or similar checks run in tests.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** WCAG A or AA failures. E.g. a `div` with only `onClick`; an icon-only button with no accessible name; an input with no label; focus that gets stuck, or is lost when a dialog closes; `outline: none` with no replacement; `aria-hidden` on a focusable element; an error or status message that is not announced; `user-scalable=no`.
- **P2:** no clear failure, but real friction for users. E.g. focus not moved on a client-side route change; positive `tabIndex`; redundant ARIA on a native element; animation without a `prefers-reduced-motion` guard; an infinite scroll that makes the footer hard to reach; a custom widget where a native one works.
- **P3:** polish. E.g. a verbose `aria-label`; alt text that repeats the text next to it; a skipped heading level.

## Checklist

**Semantics and names**
- Actions are `<button>`, navigation is `<a href>`, and lists, tables, headings, and landmarks use native elements (1.3.1).
- Every control has an accessible name (4.1.2), and the name contains the visible label text (2.5.3). Link text makes sense in context (2.4.4).
- Informative images have meaningful `alt`. Decorative images use `alt=""`, and decorative SVGs are `aria-hidden` (1.1.1).
- Roles carry their required states and properties (`aria-expanded`, `aria-selected`), kept in sync with the UI, and follow the matching APG pattern. No ARIA that repeats or fights the native role.
- `aria-hidden` is never applied to focusable content, or to an ancestor of an open dialog.
- Data tables have header cells with `scope`, and a caption or name. Ids used by `aria-labelledby`, `aria-describedby`, and `for` exist and are unique.

**Keyboard and focus**
- Everything a pointer can do, a keyboard can do (2.1.1). Custom widgets follow the APG key model (arrows, Esc, Home, End).
- Focus can always move away with the keyboard (2.1.2); a modal's focus trap ends when it closes.
- Focus order follows the visual and logical order (2.4.3). No positive `tabIndex`.
- Focus is always visible (2.4.7): any `outline` removal has a `:focus-visible` replacement. Sticky headers and banners do not cover the focused element (2.4.11).
- When the focused element is removed, focus moves to a sensible place.
- Focusing or changing a control does not navigate, submit, or move focus by surprise (3.2.1, 3.2.2).
- Single-character shortcuts can be turned off or remapped, or work only on focus (2.1.4).

**Pointer and touch**
- Targets are at least 24×24 CSS px or have enough spacing (2.5.8).
- Drag, swipe, and multi-touch actions have a simple tap or click alternative (2.5.1, 2.5.7).
- Actions run on click or pointer up, not pointer down, so they can be cancelled (2.5.2).
- Content shown on hover or focus can be dismissed with Esc, can be hovered, and stays until dismissed (1.4.13).

**Dialogs, popovers, and overlays**
- Native `<dialog>` with `showModal()`, or `popover`, is preferred. `popover` gives no role or name, so add them.
- Every dialog has a name, a sensible initial focus, and returns focus to the trigger on close.
- A custom modal also has `role="dialog"`, `aria-modal`, a focus trap, Esc to close, and an `inert` background.
- Tooltips do not take focus or hold interactive content.

**Forms and authentication**
- Each input has a persistent visible label, not only a placeholder (3.3.2), and the right `autocomplete` for personal data (1.3.5). Groups have a name (`<fieldset>` and `<legend>`).
- Errors are written as text, say how to fix the problem (3.3.1, 3.3.3), are linked with `aria-describedby`, and set `aria-invalid`. On submit, focus moves to the first error or a summary.
- Login does not block paste or autofill, or require a puzzle without an alternative (3.3.8).
- Multi-step flows do not ask again for data already entered (3.3.7).
- Purchases, legal steps, and data deletion can be reviewed, confirmed, or undone (3.3.4).

**Dynamic content**
- Client-side route changes update `document.title` (2.4.2) and move focus to the new content.
- Status messages (item added, results count, errors) use `role="status"` or `aria-live="polite"`, and `role="alert"` only when urgent (4.1.3). The live region is in the DOM before its content changes.
- Loading states are exposed as text or `aria-busy`. Infinite scroll has a "load more" option or another way past it.
- Toasts and sessions that time out give enough time, or can be paused or extended (2.2.1).

**Media, motion, and color**
- Prerecorded video has captions (1.2.2) and audio description or an alternative (1.2.3, 1.2.5). Audio-only content has a transcript (1.2.1).
- Moving content that starts by itself and lasts over 5 seconds can be paused (2.2.2). Nothing flashes more than three times a second (2.3.1).
- Animation, parallax, and smooth scrolling respect `prefers-reduced-motion`.
- Color is not the only way information is shown (1.4.1).
- Contrast is flagged only when the colors in the code clearly fail: 4.5:1 for text, 3:1 for large text (1.4.3), and 3:1 for controls and icons (1.4.11).
- Focus rings, borders, and icons survive `forced-colors` mode.

**Zoom, layout, and page structure**
- Zoom is not disabled with `user-scalable=no` or a low `maximum-scale` (1.4.4). Layout reflows at 320px (1.4.10).
- Text can grow and be re-spaced without being clipped: no fixed heights or `overflow: hidden` on text (1.4.12).
- Content is not locked to one orientation (1.3.4).
- The page has `lang` (3.1.1), and text in another language has its own (3.1.2).
- Pages have landmarks and a skip link that shows on focus (2.4.1), and headings that describe their sections (2.4.6). Each `<iframe>` has a `title` (4.1.2).
- Navigation, help, and contact links keep the same place and names across pages (3.2.3, 3.2.4, 3.2.6).

## Out of scope

- What needs a browser or assistive technology to confirm: measured contrast over images, rendered focus order, and real screen reader output.
- WCAG AAA criteria, and 4.1.1 Parsing, which WCAG 2.2 removed.

## Authoritative sources

Use only when unsure whether a rule applies:

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Understanding WCAG 2.2: https://www.w3.org/WAI/WCAG22/Understanding/
- ARIA Authoring Practices Guide: https://www.w3.org/WAI/ARIA/apg/
- MDN Accessibility: https://developer.mozilla.org/en-US/docs/Web/Accessibility
