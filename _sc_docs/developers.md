---
title: Developer Reference
category: Developers
order: 7
layout: sc-docs
redirect_from: /sc-docs/developers/
---

Technical details for theme developers and agencies working on a store that uses Section Conditions +.

## Is the app running?

With the app embed on, every storefront page logs one line to the browser console:

```
[Section Conditions +]: Section conditions loaded
```

No line means the app embed is off in the current theme.

## URL parameters

Add these to any storefront URL:

| Parameter | What it does |
|---|---|
| `?scp-debug=1` | Logs a table of every rule's decision — each condition, the value it compared against, and whether it passed. Stays on across pages (stored in a cookie) until `?scp-debug=0` |
| `?scp-picker=1` | Opens the section picker without going through the app; click a section and copy its selector |
| `?scp-preview=0` | Ends a **Preview as visitor** session |

## How sections are hidden

- Rules are evaluated in the browser. A small script in `<head>` decides before the page is drawn and writes a stylesheet that hides the right targets with `display: none !important`, so sections don't flash. A deferred script then keeps them up to date (cart changes, window resize, IP location lookup).
- Hidden sections stay in the page's HTML — they are hidden with CSS, not removed.
- Targets are CSS selectors: `#shopify-section-<section id>` for sections, `#shopify-block-<block id>` for theme and app blocks, or any selector from **Any element** mode.
- If a theme is duplicated or republished and a section's numeric id changes, the app falls back to matching the section by its key from the theme's JSON files. Template sections (like `main`) only fall back on the template they were picked on.
- After a theme is published, the app checks each rule's sections against the new live theme and emails the store owner if any are missing. The dashboard also marks them **Section not found in live theme**.

## Timing

| Data | When it's read |
|---|---|
| Country, language, currency, market, customer, page, product, collection, URL | When the page loads |
| Cart | When the page loads, and again after every cart change (Ajax add-to-cart included) |
| Device | When the page loads, and on window resize |
| Geo country / continent | Looked up once per visitor, then cached for 7 days |
| Schedule, Day & time | When the page loads, in the store's timezone |
