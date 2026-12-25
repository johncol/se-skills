---
name: review-google-analytics
description: 'Review code changes for Google Analytics and Google Tag Manager: dataLayer push shape and timing, the repo event schema and analytics manager, GA4 ecommerce events and params, naming and limits, duplicate or lost events and SPA page views, Consent Mode, PII, SSR safety, and script loading. Use when asked to review Google Analytics or GTM tracking in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: Google Analytics

Judge whether tracking sends the right event, once, at the right time, with the right data. Good tracking follows the repo's event schema and GTM contract, reports correct ecommerce values, sends no personal data, respects consent, and never breaks the page.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at analytics managers, providers, and event constants, code that calls them or uses `dataLayer`, `gtag(`, or `TagManager`, consent code, the GTM or GA bootstrap, and UI changes that move or remove code that fired events.
2. **Check what the repo uses** before suggesting anything:
   - Versions: `react-gtm-module`, `@types/gtag.js`, or a direct gtag.js or GTM snippet. Use only the API the installed library exposes.
   - Config: the repo's event schema. Find the central manager or helper, its event names, and its payload shape. That schema is the contract with the GTM container: judge new events against it, and against GA4 rules only where the payload goes straight to GA4. Note how consent is set up and who sends page views.
   - Lint: typed event maps or tests that already check payloads.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** wrong data, lost data, or a privacy breach. E.g. an email or phone number in a param or page URL; a tag that fires before the consent default is set; a `purchase` with no `transaction_id`, or one that fires again on reload; a price sent as a string or in the wrong unit; a payload that no longer matches the schema GTM maps; an event dropped in a refactor; `window.dataLayer` read during server render; a tracking error that breaks the user's action.
- **P2:** works, but data is noisy or hard to use. E.g. an `ecommerce` push that does not clear the previous one; an event fired from an effect that runs twice; a duplicate `page_view` on route changes; a raw push that bypasses the manager; a name or value over GA4 limits; `items` built differently from other events.
- **P3:** polish. E.g. an inline event name where the repo has a constant; `debug_mode` left on; an unused event constant.

## Checklist

**Push shape and transport**
- New events go through the repo's manager, helper, or hook, with its constants and payload shape.
- With GTM, events are plain objects with an `event` key. With gtag.js, they use `gtag('event', name, params)`. The two are not mixed, except for the `gtag('consent', …)` calls in Google's GTM snippet, which are correct.
- `dataLayer` is created as `window.dataLayer = window.dataLayer || []` and never overwritten.
- Code that wraps `dataLayer.push` keeps its return value, never throws into the caller, and is not applied twice.
- `window.dataLayer` and `window.gtag` are used only in the browser, never during server render or at module scope in SSR code.
- Tracking failures and ad blockers never break the user's action.
- No new Universal Analytics code (`UA-` ids, `analytics.js`).

**Ecommerce events and params**
- The event matches the user action (`view_item_list`, `select_item`, `view_item`, `add_to_cart`, `remove_from_cart`, `view_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase`, `refund`), or the repo's mapped equivalent.
- `value`, `price`, `quantity`, `tax`, and `shipping` are numbers. `currency` is an ISO 4217 code, and is present whenever `value` is.
- `value` is the sum of price × quantity, without tax and shipping. `price` is the discounted unit price, with `discount` sent separately.
- `purchase` has a unique `transaction_id` and fires once per order, also after a reload, back navigation, or retry.
- `items` entries have `item_id` or `item_name`, and the same item has the same fields in every event. An event has at most 200 items.
- With GTM, `{ ecommerce: null }` is pushed before each ecommerce event.

**Naming and limits**
- Names follow the repo schema. A GA4 recommended event is used before a custom one.
- Names that reach GA4 directly are snake_case, at most 40 characters, and do not start with `google_`, `ga_`, or `firebase_`.
- Events have at most 25 params, with values up to 100 characters (`page_title` 300, `page_referrer` 420, `page_location` 1,000).
- User property names have at most 24 characters, and their values 36.
- New custom dimensions or metrics are mentioned in the change, because they must be registered in GA4 or GTM.
- Params with very many distinct values (ids, timestamps) are not used as custom dimensions.

**Firing, timing, and page views**
- Each event fires once per user action: not during render, not from an effect that re-runs on unrelated changes, and not twice in Strict Mode.
- Impression events fire when the item is seen, once per view, not once per render.
- Page views on SPA route changes have one owner (the manager, a GTM history trigger, or enhanced measurement), and carry the new page's path and title.
- Events wait for the data they need, and do not send empty or placeholder values.
- Events sent just before leaving the page are not lost, and do not block navigation.
- Refactored or replaced UI keeps the events the old code sent.

**Consent and privacy**
- Consent defaults for `ad_storage`, `analytics_storage`, `ad_user_data`, and `ad_personalization` are set before any `config`, event, or tag, on every page.
- A consent tool that loads late uses `wait_for_update`. Regional defaults are set with `region`.
- An update is sent on the page where the user chooses, and the choice is kept on later pages.
- No personal data in params, user properties, `page_location`, or `page_referrer`. Emails and tokens are stripped from URLs, and free-text input is not sent as is.
- `user_id` is an internal id that does not identify the person by itself.

**Loading**
- GTM and other tags load without blocking rendering, and once per page.
- New third-party tags have an owner and a purpose, and load only after the needed consent.

## Out of scope

- The setup inside the GTM container or the GA4 property, which is not in the code.

## Authoritative sources

Use only when unsure whether a rule applies:

- GA4 ecommerce measurement: https://developers.google.com/analytics/devguides/collection/ga4/ecommerce
- GA4 recommended events: https://developers.google.com/analytics/devguides/collection/ga4/reference/events
- Event collection limits: https://support.google.com/analytics/answer/9267744
- Consent Mode: https://developers.google.com/tag-platform/security/guides/consent
- Avoid sending PII: https://support.google.com/analytics/answer/6366371
