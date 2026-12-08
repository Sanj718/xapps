---
title: Scheduling
category: Rules
order: 4
layout: sc-docs
redirect_from: /sc-docs/scheduling/
---

A schedule switches a **whole rule** on and off by date and time. Scheduling is a **Pro** feature — see [Plans Comparison]({{ '/section-conditions-plus/docs/plans/' | relative_url }}).

## Setting a Schedule

When creating or editing a rule, turn on **Schedule** and set the window:

| Option | Behaviour |
|---|---|
| **Start date + time** | The rule is active from that moment onwards |
| **Start + end date and time** | The rule is active between the two moments (inclusive) |

Times are entered and evaluated in **your store's timezone**, not your browser's — the app shows your store's timezone next to the time fields.

## What happens outside the schedule

Outside its schedule the rule **does nothing**, and the section appears as it does in your theme — usually visible. This matters for **Show if** rules:

| Rule | Inside the schedule | Outside the schedule |
|---|---|---|
| "**Hide** banner if country is US", Nov 24–30 | Hidden for US visitors | Visible to everyone |
| "**Show** banner if country is US", Nov 24–30 | Shown only to US visitors | **Visible to everyone** |

To show a section **only** during a time window, use the [Day & time condition]({{ '/section-conditions-plus/docs/conditions/' | relative_url }}) instead — for example "Show if Day & time is Sat, Sun 09:00–10:00". Outside the window the condition doesn't match, so the section stays hidden.

## Use Cases

- Hide a free-shipping banner while shipping is paused over the holidays
- Run a campaign rule only during Black Friday week, without editing it at midnight
- Switch to a post-launch layout once a launch date passes

## Notes

- Schedules are checked when each page loads, so a page left open across the start or end updates on the next page load.
- To repeat every week (weekdays only, business hours), use the Day & time condition — schedules don't repeat.
