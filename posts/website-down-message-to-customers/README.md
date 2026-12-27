---
title: "Website down message to customers: what to send, and where"
seo_title: "Website down message to customers: 6 templates"
description: "Your site is down and customers are asking why. Copy a message for your status page, social accounts, email or support replies, and fill in the details."
section: Incidents
cover:
  label: "We know"
  chain:
    steps:
      - { text: "down", state: fail }
      - { text: "message", state: plain }
      - { text: "fixed", state: ok }
next:
  - slug: why-we-ping-from-different-regions
    when: "Only some regions are affected"
  - slug: one-failed-check-is-noise
    when: "You are not sure it is really down"
date: "2026-12-18"
# Target keyword: website down message to customers (secondary: website outage message, website down notice, outage message to customers).
# Page one on 2026-12-18: Atlassian Statuspage blog, Alertra, Help Scout, openstatus, WebsitePulse, UptimeRobot outage templates. Advice and one or two samples; none gives a message per channel.
---

A good website down message tells customers four things: you know the site is down, what does not work, what they can do in the meantime, and when you will update them next. Post it where people can see it while your site is unreachable, which usually means a status page on another host and your social accounts, not your own homepage.

The templates below are written to be copied. Replace the parts in square brackets, and delete any line you cannot say truthfully.

## 1. Banner or error page

Use this when part of the site still loads, or when your hosting lets you show a custom error page:

> **Some of our site is not working right now.** [Checkout / Login / The dashboard] is unavailable, and we are working on it. Follow updates at [status.example.com].

Keep it to two sentences and a link. Add "Your data is safe." only if you know it is true.

## 2. First status page post

Post this within the first few minutes, before you know the cause:

> **Investigating:** [Checkout] is failing for some customers. We are looking into it and will post the next update by [14:30 UTC].

The time of the next update matters more than the cause. People stop refreshing when they know when to come back. After this, post again when you find the cause, when a fix is in and you are watching it, and when it is over, using the all-clear below.

## 3. Social post

For X, LinkedIn, or wherever your customers already follow you:

> [Product] is having problems right now: [checkout is failing]. We are on it. Live updates: [status.example.com]

One post, then reply to it with updates, so the whole story stays in one thread.

## 4. Email to affected customers

Send an email only when the outage changed something for the person reading it: an order that did not go through, a payment taken twice, data that was delayed. A short outage that most customers never noticed does not need one.

> **Subject:** Your order on [date] may not have gone through
>
> Hi [name],
>
> Between [14:05] and [14:40 UTC] today, our checkout was failing. Your order from [time] was affected: [it was not placed / you may have been charged without an order confirmation].
>
> [What you have done: We have refunded the charge. / What they should do: Please place the order again.]
>
> We are sorry for the trouble. If anything still looks wrong, reply to this email and a person will answer.
>
> [Name], [Company]

Name the time, the effect on this customer, and what happens next. Leave out the technical cause unless it helps them.

## 5. Support auto-reply

Turn this on while the outage lasts, so people who write in get an answer at once:

> Thanks for writing. We are dealing with an outage affecting [checkout] right now and are posting updates at [status.example.com]. If your question is about the outage, you will find the latest there. Otherwise we will reply as soon as we can.

## 6. The all-clear

Post it in every place where you posted the first message:

> **Resolved:** [Checkout] is working again since [14:40 UTC]. [Orders placed between 14:05 and 14:40 may need to be placed again.] We are sorry for the disruption and will share what happened by [tomorrow].

If you promise a write-up, publish it. A promised explanation that never arrives costs more trust than the outage.

## What to leave out

- **Blame.** "Our provider is down" sounds like an excuse even when it is true. Say what is broken for the customer and what you are doing.
- **Guesses about the time.** "Fixed in 10 minutes" that turns into an hour is worse than "next update in 30 minutes".
- **Vague words.** "Some users may experience issues" says nothing. Say which feature fails.

## Where to post it

Your own site is the one place you cannot count on during an outage. A status page on a separate host, with its own domain or a subdomain served from somewhere else, stays up when your site does not. Link it from your site's footer, help center, and support replies now, so people know where to look before they need it.

Say what is broken, what to do meanwhile, and when the next update comes, and say it somewhere that stays up.

## A status page that stays up

Every template above points to a status page. It is only useful if it loads while your site does not.

A QuickStatus.dev status page is hosted on QuickStatus.dev, not on your servers. Free pages live at `your-name.quickstatus.dev`; Pro adds a custom domain such as `status.example.com`. Post incidents by hand, or set a linked check to **Create an incident automatically**, so the first confirmed failure opens one. A new check does not open incidents until you choose that option. Visitors can subscribe by email, RSS, or Slack, so they get your updates without refreshing.

The time to set up the page people will look for is before the outage. [Create a free status page](/free-status-page/).
