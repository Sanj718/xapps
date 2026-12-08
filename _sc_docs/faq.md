---
title: Frequently Asked Questions
category: FAQ
order: 6
layout: sc-docs
redirect_from: /sc-docs/faq/
---

## Does the app work with all Shopify themes?

Yes. The app uses a theme app embed and standard Shopify section IDs, so it works with any Online Store 2.0 theme. For older themes (not OS 2.0), the visual section picker may have limited support — you can enter a CSS selector directly in the section field instead.

## Why isn't my rule taking effect?

Check the following:

1. The **Section Conditions + app embed** is enabled in your live theme under **Theme editor → App embeds**. To confirm, open your store with your browser's developer console: it shows **"[Section Conditions +]: Section conditions loaded"** when the app is running
2. The rule is toggled **on** in the dashboard
3. The section still exists — a **"Section not found in live theme"** badge on the rule means it was removed or the theme changed; pick it again
4. If using scheduling, remember that **outside the schedule the rule does nothing** and the section shows as in your theme. To show a section only at certain times, use the Day & time condition — see [Scheduling]({{ '/section-conditions-plus/docs/scheduling/' | relative_url }})
5. On the Free plan, a rule using Pro features shows **"Inactive on Free"** and doesn't run
6. Use **Preview as visitor** on the dashboard to check what a specific visitor would see

## Can I target blocks inside a section, not just the section itself?

Yes. Use the picker's **Blocks** mode to pick a block — it works with themes that use theme blocks (such as Horizon) and with app blocks. On other themes, use **Any element** mode, or type a CSS selector directly into the section field (e.g. `.my-section .promo-block`).

## Do rules run on every page load?

Yes. Rules are evaluated client-side each time a page loads. Cart conditions additionally re-evaluate automatically when the cart changes without requiring a reload.

## Will the app affect my store's SEO?

Sections hidden by the app stay in the page's HTML but are hidden via CSS (`display: none`), not removed from the page. For SEO-critical content, hiding it conditionally may still affect how it's counted for indexing — Googlebot does not always weight CSS-hidden content the same as visible content. If the content matters for SEO, consider server-side Liquid alternatives.

## How do I check what other visitors see?

Click **Preview as visitor** on the dashboard and choose a country, device, logged-in state, customer tags, or a date and time. Your store opens with those values simulated for your rules, with a bar at the bottom to exit. See [Creating Rules]({{ '/section-conditions-plus/docs/rules/' | relative_url }}).

## Can I copy my rules to another store?

Yes. **Export** the rules you want from the dashboard, then **Import** the file in the other store. Imported rules start turned off so you can re-pick sections if the theme is different.

## How many rules can I have on the free plan?

The free plan supports **1 active rule**. See [Plans Comparison]({{ '/section-conditions-plus/docs/plans/' | relative_url }}) for the full feature breakdown.

