---
name: review-google-analytics
description: 'Review code changes for Google Analytics and Google Tag Manager tracking: dataLayer push shape and timing, the repo event schema and analytics manager, GA4 ecommerce events and params, naming and limits, duplicate firing and SPA page views, Consent Mode, PII, and SSR safety. Use when asked to review Google Analytics or GTM tracking in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: Google Analytics

Judge whether tracking sends the right event, once, at the right time, with the right data: pushes that follow the repo's event schema and GTM contract, correct ecommerce values, no personal data, consent respected, and nothing that breaks server rendering.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only analytics code (`analytics/**`, `tracking/**`, `gtm/**`, analytics managers, providers, and event constants), code that calls `dataLayer.push`, `gtag(`, `TagManager`, or the repo's analytics manager or hooks, consent code, and the GTM or GA bootstrap in the document shell.
2. Check what the repo supports before suggesting anything:
   - Libraries and versions: `react-gtm-module`, `@types/gtag.js`, or a direct `gtag.js` or GTM snippet. Use only the API the installed library exposes.
   - Config: the repo's event schema and transport. Find the central analytics manager or helper, its event-name constants, and its payload shape (for example a custom ecommerce object or custom event names that a GTM container maps to GA4). That schema is the contract with the GTM container: judge new events against it, and against GA4 rules only where the payload goes straight to GA4. Note any consent setup (Consent Mode defaults, a consent management platform) and how page views are sent in the SPA.
   - Lint: whether tests or typed event maps cover event payloads. Do not duplicate them.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `google-analytics` as the domain.

## Severity guide

- **P1:** wrong data, lost data, or a privacy breach. E.g. personal data (email, name, phone, address, full IP, free-text input) in event params, user properties, or page URLs sent to GA; events or tags that fire before the consent default is set, or ignore a denied consent state; a `purchase` without a unique `transaction_id`, or one that can fire again on reload or back navigation; price, value, or quantity sent as strings or in the wrong unit; ecommerce value without `currency`; a gtag-style `arguments` array pushed into a GTM dataLayer (or an object pushed where gtag is expected); `window.dataLayer` or `window.gtag` touched during server render or at module scope in SSR code; a payload that breaks the repo's schema or event constants so GTM no longer maps it; a new Universal Analytics (`UA-`) property or `analytics.js` call; a `dataLayer.push` patch or wrapper that can throw and stop other consumers.
- **P2:** works, but data is noisy or hard to use. E.g. ecommerce objects pushed without clearing the previous one (`{ ecommerce: null }`) where the repo relies on GTM's merge; an event fired from an effect that runs twice in Strict Mode or on every re-render; a duplicate `page_view` on SPA route changes; a new event or param that bypasses the analytics manager and pushes raw objects; a custom event name where a GA4 recommended event fits and the payload goes straight to GA4; names that break GA4 limits (snake_case, 40 characters for names, 100 characters for values, 25 params per event, reserved prefixes `google_`, `ga_`, `firebase_`); `items` built differently from other events (missing `item_id` or `item_name`, inconsistent `item_variant` or `item_category`).
- **P3:** polish. E.g. event names or params as inline strings where the repo has constants, a payload key named differently from the same key in other events, debug logging or `debug_mode` left on, an unused event constant.

## Checklist

**Push shape and transport**
- New events go through the repo's analytics manager, helper, or hook, using its event constants and payload shape.
- With GTM, pushes are plain objects with an `event` key. With gtag, calls use `gtag('event', name, params)`. The two styles are not mixed.
- Code that wraps or patches `dataLayer.push` preserves the original return value, never throws into the caller, and is idempotent.
- `window.dataLayer` and `window.gtag` are read only in the browser (in effects, handlers, or guarded by `typeof window`), never during server render.

**Ecommerce events and params**
- The event matches the user action (`view_item_list`, `select_item`, `view_item`, `add_to_cart`, `remove_from_cart`, `view_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase`, `refund`, promotion events), or the repo's mapped equivalent.
- `value`, `price`, `quantity`, `tax`, and `shipping` are numbers. `currency` is an ISO 4217 code. `value` matches the item totals and discounts the event reports.
- `purchase` has a unique `transaction_id` and fires once per order (guarded against reloads, back navigation, and retries).
- `items` entries have `item_id` or `item_name`, and the same item has the same fields across events (`item_variant`, `item_category*`, `item_list_name`, `index`).

**Naming and limits**
- Event and param names follow the repo schema. Where they reach GA4 directly, they are snake_case, within GA4 limits, and do not use reserved names or prefixes.
- New custom dimensions or metrics are listed in the change description, because they must be registered in GA4 or GTM.

**Firing, timing, and page views**
- Each event fires once per user action: not from render, not from an effect that re-runs on unrelated changes, and safe under Strict Mode double effects.
- Page views on SPA route changes are sent once, by one owner (the manager, GTM history trigger, or enhanced measurement), with the right page path and title.
- Events that depend on data (for example product details) fire after the data is ready, not with empty or placeholder values.

**Consent and privacy**
- Consent Mode defaults (`ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization`) are set before any tag fires, and updates are sent when the user chooses.
- No personal data in params, user properties, `page_location`, or `page_referrer`. Query strings with emails or tokens are stripped. `user_id` is an internal, non-PII ID.

## Out of scope

- Whether the tracking call runs from an effect, a handler, or during render, as a React design choice → `review-react`. Duplicate firing that corrupts analytics data stays here.
- Types of event payloads and event maps → `review-typescript`.
- Names of functions and duplicated helper logic → `review-clean-code`.
- Third-party script loading cost and the GTM snippet's effect on performance → their own domain reviewers.
- Anything a configured linter or formatter (ESLint, Prettier) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- GA4 ecommerce measurement: https://developers.google.com/analytics/devguides/collection/ga4/ecommerce
- GA4 recommended events reference: https://developers.google.com/analytics/devguides/collection/ga4/reference/events
- Event collection limits: https://support.google.com/analytics/answer/9267744
- Consent Mode: https://developers.google.com/tag-platform/security/guides/consent
