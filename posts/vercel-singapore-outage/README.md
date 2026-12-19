---
title: "Vercel Singapore outage, Dec 16: latency and errors"
description: "On Dec 16, 2026, Vercel's Singapore (sin1) region saw elevated latency and errors from 10:12 to 11:09 UTC. What happened and how to catch regional outages."
section: Incidents
cover:
  label: "sin1"
  chain:
    steps:
      - { text: "visitor", state: ok }
      - { text: "sin1", state: fail }
      - { text: "site", state: skip }
next:
  - slug: why-we-ping-from-different-regions
    when: "One region fails and the others pass"
  - slug: one-failed-check-is-noise
    when: "I only want alerts for real outages"
  - slug: website-down-message-to-customers
    when: "What do I tell users while it is down?"
date: "2026-12-16"
# Facts from https://www.vercel-status.com/incidents/wgsf23nz6xl1, read 2026-12-16. Update this post if Vercel publishes a postmortem.
---

On December 16, 2026, Vercel reported elevated latency and error rates for traffic in its Singapore (sin1) region from 10:12 to 11:09 UTC, and marked the incident resolved at 12:07 UTC. Only the Singapore CDN region was listed as affected, so visitors whose traffic went through Singapore could see slow or failed pages. Vercel has not published a cause.

## What Vercel reported

Vercel titled the incident "Increased Latency and Errors In Singapore (sin1) Region" and listed one affected component: CDN (SIN1 - Singapore). At 11:29 UTC it posted:

> We identified elevated latency and error rates for traffic in the Singapore (sin1) region during 10:12 - 11:09 UTC. The service is now operating normally and we are continuing to monitor.

At 12:07 UTC it posted: "This incident has been resolved." As of December 16, Vercel has not published a cause or a postmortem. The updates are on the [Vercel status page](https://www.vercel-status.com/incidents/wgsf23nz6xl1).

## Timeline

| Time (UTC) | What happened |
| --- | --- |
| 10:12 | Elevated latency and errors start in sin1 |
| 11:09 | The impact ends, 57 minutes later |
| 11:29 | Vercel posts the incident as Monitoring |
| 12:07 | Vercel marks the incident resolved |

The first update on the incident page is from 11:29 UTC, 20 minutes after the impact ended. A provider's status page is a record of what it has confirmed. It is not an alert for what your visitors see right now.

## Why a regional outage can look fine from elsewhere

A CDN serves each visitor from a region near them. A problem in sin1 reaches the visitors whose requests are routed to sin1, and nobody else. A developer in Europe or the US who opens the same site is served from another region, sees it load, and concludes nothing is wrong.

An uptime check works the same way. A check that runs only from the US or Europe reaches a different region, so it can stay green for the whole 57 minutes while visitors routed through Singapore get errors.

## Check whether Vercel is down right now

- [Is Vercel down?](/is-it-down/vercel.com) checks vercel.com from 16 locations, Singapore among them, and links Vercel's status page. It checks Vercel's own website, not your deployment.
- The free [website down checker](/website-down-checker/) runs the same test on your own URL. If Singapore fails and the other cities pass, the problem is on the route through that region, not your origin.

## Catch a regional outage on your own site

1. **Check from the regions your users are in.** If your customers are in Southeast Asia, one of your check regions should be Singapore. A check from one city answers "is it down for me?", not "is it down for them?"
2. **Read the split before you act.** Every region failing points at your origin or DNS. One region failing while the rest pass points at the route or the CDN region. [Why we ping from different regions](/blog/why-we-ping-from-different-regions/) covers how to read each pattern.
3. **Confirm before you alert.** Alert after 2 or 3 failed checks in a row, so one dropped request does not page anyone. A 57-minute regional problem keeps failing long after that. [One failed check is noise](/blog/one-failed-check-is-noise/) covers how to pick the number.

## What to tell users during a regional outage

Say which visitors are affected and what still works. Name the region in your users' words, not the provider's region code:

> Some visitors in Southeast Asia are seeing slow or failed pages because of a problem at our hosting provider's Singapore region. Other regions are working normally. Next update by 11:00 UTC.

[Website down message to customers](/blog/website-down-message-to-customers/) has a template for each place you post, from the first status update to the all-clear. A [free status page](/free-status-page/) gives you one place to post them.

## Setting it up in QuickStatus.dev

**Regions.** A check runs from 1 region on Free, any 5 of the 17 regions on Pro, and all 17 on Scale. Singapore is one of them, and it is in the default set for a new Pro check. The list is in [Checks](/docs/checks/#regions).

**How regions count.** The confirmation count is one count per check, and a run fails only when none of its regions pass. So a check from five regions stays up when only Singapore fails. Each failed sample is still stored with its region, and the region filter on the check page shows which one failed.

**An alert for Singapore alone.** Add a second check on the same URL with only Singapore selected. It goes down when Singapore fails, whatever the other regions say.

**Confirmation.** **Mark down after** sets how many failed runs in a row count as down: 1, 2, 3, or 5. The default is 3.

When your host has a bad hour in one region, the visitors in that region should hear it from you. Start with a [free status page](/free-status-page/), or see [pricing](/pricing/) for checks from 5 regions.

## Source

- Vercel status, ["Increased Latency and Errors In Singapore (sin1) Region"](https://www.vercel-status.com/incidents/wgsf23nz6xl1), read on December 16, 2026.
