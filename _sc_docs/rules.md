---
title: Creating Rules
category: Rules
order: 2
layout: sc-docs
redirect_from: /sc-docs/rules/
---

A rule ties one or more sections or blocks to a set of conditions that control whether they are shown or hidden.

## Picking a Section

When creating a rule, click **Pick from storefront** to open your store in a new tab. Hover a section and click it — the selector is sent back and fills the **Section ID or CSS selector** field automatically.

The picker has three modes:

| Mode | Picks |
|---|---|
| **Select mode** | A whole theme section |
| **Blocks** | A block inside a section — works with themes that use theme blocks (such as Horizon) and with app blocks |
| **Any element** | Anything on the page (a banner, a button, a heading) — fills in a CSS selector |

If your theme's sections don't use theme blocks (for example Dawn), the Blocks mode tells you so — use **Any element** instead.

You can also skip the picker and type a section ID or CSS selector into the field directly.

[[SCREENSHOT: Storefront picker with the Select mode, Blocks and Any element toggles, and a section highlighted]]

### Targeting several sections *(Pro)*

Click **+ Add another section** to apply the same rule to more sections — for example a promo banner and a matching footer note. Each one has its own **Pick** button. A rule can target up to 21 sections.

## Rule Name

Give the rule a descriptive name so you can identify it in the dashboard (e.g. "Hide promo banner for logged-out visitors").

## Action

Choose what the rule does when its conditions match:

| Action | Behaviour |
|---|---|
| **Show if** | Section is hidden by default; shown when conditions pass |
| **Hide if** | Section is visible by default; hidden when conditions pass |

Sections are decided before the page is drawn, so they don't flash on load. The one exception is a visitor's first page with a **Geo country / Geo continent** condition, while their location is still being looked up.

## Condition Logic

When a rule has multiple conditions, choose how they are combined:

- **ALL (AND)** — all conditions must pass for the rule to trigger
- **ANY (OR)** — any single condition passing is enough

[[SCREENSHOT: Rule form showing the Show if / Hide if and ALL / ANY controls, and condition rows]]

## Managing Rules

From the rules list on the dashboard:

- **Turn on / off** with the switch. Rules that are off have no effect on the storefront.
- **… menu → Edit, Duplicate, Move up / Move down.** A duplicate is created turned off, right below the original.
- **Delete** asks for confirmation — deleted rules can't be restored.

### Rule order

When several rules target the same section, **the rule lower in the list wins**. Use **Move up / Move down** to change which one has the final say.

## Previewing as a Visitor

Click **Preview as visitor** on the dashboard to open your store as someone else would see it — choose a country, IP country, device, logged-in state, customer tags, or a date and time. A bar at the bottom of the page shows the preview is on; it stays on as you browse until you click **Exit preview**.

Only your rules are simulated — the rest of the page (prices, customer account, cart) is your real view. If your store is password-protected, open it and enter the password first, then open the preview.

[[SCREENSHOT: Storefront in preview mode with the preview bar at the bottom]]

## Export & Import

- **Export** lets you choose which rules to download as a `.json` file — useful as a backup or to copy rules to another store.
- **Import** adds the rules from an export file to your existing ones (nothing is replaced). Imported rules start **turned off**, so you can check their sections — especially on a different theme — before switching them on. Free plan limits apply to imports.

## Free Plan Limit

The free plan supports **1 active rule with 1 condition**, targeting one section. Upgrade to Pro for unlimited rules and conditions, several sections per rule, scheduling, and [all condition types]({{ '/section-conditions-plus/docs/conditions/' | relative_url }}).
