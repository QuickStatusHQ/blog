---
title: "TTS latency monitoring: slow or down?"
description: "Your text-to-speech API can be up and still too slow for a voice agent. How to watch TTS uptime and latency from outside, and what to alert on."
section: Monitoring
cover:
  label: "TTS ms"
  latency:
    limit: 800
    points: [310, 290, 340, 320, 300, 980, 1250, 360, 330, 300, 350, 320]
next:
  - slug: ai-api-uptime-monitoring
    when: "I depend on other AI APIs too"
  - slug: one-failed-check-is-noise
    when: "Slow responses keep paging me"
  - slug: time-to-first-token
    when: "The LLM behind the voice is the slow part"
date: "2026-11-03"
validated: "2026-11-03"
# Target keyword: TTS latency monitoring (secondary: TTS API monitoring, text to speech API uptime).
# Facts checked against app/src/CheckForm.tsx, EndpointCheck.tsx, checkChart.ts, workers/checkers/http.py, routes/endpoints.py, plan migrations and live list_regions on 2026-11-03. See validation/tts-api-latency-monitoring.md.
# Do not add time-to-first-audio measurement or percentiles in the UI unless the product ships them. Latency alerts shipped as Slow above (ms) (updated 2026-11-20).
# build-blog.mjs does not emit FAQPage schema; the FAQ below is plain content.
# Structure follows docs/marketing/blog-post-structure.md: no product until "Setting it up in QuickStatus" (restructured 2026-11-03).
updated: "2026-12-16"
---

A text-to-speech API is **down** when requests time out or come back 5xx, and **slow** when it still answers 200 but the first audio arrives a second late and your voice agent sounds like it froze. Callers hang up either way. Watch both from outside: a cheap authenticated request often, a one-word synthesis request less often, and a slow alert kept separate from the down alert.

The provider's status page tells you what the provider has confirmed. A check from outside tells you what your requests are getting right now.

## What "down" looks like for a TTS API

For ElevenLabs, Deepgram, OpenAI's speech endpoint, or any other voice API, "down" usually shows up as one of these:

- Connection or TLS failures to the API host
- 5xx responses from the synthesis endpoint
- 429 responses when your own traffic is normal
- 401 or 403 after a key rotation. That one is on your side, but production breaks the same way.
- A 200 with an empty body or an error in the JSON

A ping of the provider's marketing site catches none of these. The marketing site and the API usually run on different hosts. You need a check against the API itself.

## What "slow" looks like

Speech latency has more than one clock:

- **Time to first byte**: when the response headers arrive. Easy to measure, but on a streaming endpoint headers can arrive well before any audio.
- **Time to first audio**: when the first playable chunk arrives. This is what a caller hears.
- **Total synthesis time**: when the whole clip is done. Matters for batch jobs, less for streaming agents.

Most HTTP monitors measure total time: from the start of the request until the body has been read. Keep the synthesis request tiny, one or two words, and total time comes close to time to first audio. It moves when the provider gets slow.

Look past the average. A 300 ms average can hide one request in twenty that takes 2.5 s or longer, and that is the one a caller notices.

## Two checks that cover most of it

You do not need to synthesize audio every minute to know the API is reachable. Two checks do most of the work.

**1. Reachability check (frequent, no synthesis cost).** A GET against a lightweight authenticated endpoint, such as the provider's voices or models list, with your key in the header the provider expects. Expect 200, and check the body too, so an empty or error body counts as a failure.

**2. Synthesis canary (less often, real audio).** A POST to the synthesis endpoint with `Content-Type: application/json` and a body with very short text such as `OK`. Expect 200. The response is audio, so check the status code only. A text match cannot read binary audio.

Run the canary every 15 minutes, or every 5 if voice is the core of your product. Do the math before you pick: `OK` every 5 minutes is about 17,000 characters a month per region, and every 15 minutes is about 6,000. Check how your provider bills very short requests. Use a separate key with a spending cap, not a low rate limit. A tight rate limit can produce the same 429s you are watching for. A separate key also means you can rotate it without touching production.

The same two-check setup works for an LLM API. See [monitor the OpenAI API](/monitor-openai-api/).

### Regions

From one region you know whether the API answers from there. From several, a failure in one city while the rest succeed usually means routing near that city, not a provider outage. That is the difference between paging someone and writing a note. More on that in [why we ping from different regions](/blog/why-we-ping-from-different-regions/).

## What to alert on

**Failures in a row, not one failure.** Alert when several checks in a row fail. On a canary that runs every 15 minutes, 3 failures is half an hour, so use 2. On a 5-minute reachability check, 3 is fine.

**Slow as its own alert.** Pick the latency callers notice and alert when the canary is slower than that, without calling the API down. A status page can then say "degraded" instead of "outage". Keep a request timeout above it as the hard limit for synthesis that never finishes. The failures-in-a-row rule applies to both before anyone is paged.

**Read the status code before you blame the provider.** A 401 or 403 fails a check the same way an outage does. Look at the code before you escalate. If it is 401, it is your key.

**Latency trend.** Watch the duration per region over days, not minutes. Look again when the provider ships a new model or moves regions. Compare p50 and p95, not only the average.

## Tell your users before they tell you

If your product speaks, your customers notice a TTS outage quickly. Give voice its own component on your [free status page](/free-status-page/), for example "Voice responses", and open an incident on it when the canary is confirmed down. Then post one line:

> Voice replies are delayed because of an upstream provider issue. Text replies still work.

## Quick checks when something feels off

- **Is the provider's site reachable at all?** See [elevenlabs.io](/is-it-down/elevenlabs.io) or [deepgram.com](/is-it-down/deepgram.com) from 16 locations. That page checks the provider's website, not its API, so it backs up your own check and does not replace it. Read the provider's status page too.
- **Is the problem your webhook or callback, not the synthesis?** Replay the payload in the [webhook tester](/tools/webhook-tester/).

## FAQ

**Can I monitor a TTS API without paying for synthesis every minute?**
Yes. Check a free authenticated endpoint, such as the voices or models list, often. Run a tiny synthesis request less often.

**What is a good latency target for a voice agent?**
It depends on the provider and model. Watch the duration of your canary for a week from the regions your users are in. Then set the slow threshold just above your normal runs, and the request timeout above the slowest runs you can accept.

**Should I monitor from one region?**
One region tells you whether the API answers from there. It cannot tell a provider outage from a network problem near the probe. That takes several regions.

Down is easy to see. Slow is what callers hear first, so measure it from where they are.

## Setting it up in QuickStatus

Both checks are QuickStatus [API checks](/docs/checks/). Here is how the setup above maps to the form.

**What a check measures.** A QuickStatus check measures **duration**: from the start of the request until the response body has been read, up to the first 64 KB. A clip of one or two words fits well inside that.

**The reachability check.** Method GET. Put your key under **Request headers**. Keep **Expected status code** at 200 and add a **Body contains** or **JSONPath equals** assertion.

**The synthesis canary.** Method POST, a `Content-Type: application/json` header, and the short text in **HTTP body**. Expect 200 and add no body assertion. The key is stored with the check.

**Regions.** The free plan runs each check from one region. Pro runs it from any 5 of the 17 regions, and Scale from all 17. [Checks](/docs/checks/#regions) lists them.

**Failures in a row.** Under **When to alert**, **Mark down after** sets how many failed runs in a row count as down: 1, 2, 3, or 5. The default is 3.

**Slow as its own alert.** Under **Slow responses**, set **Slow above (ms)** and pick **Measured on**: **Total time** or **Time to first byte**. A run that works but is slower marks the check **Slow**, not down, sends an alert, and shows a linked component as Degraded performance. **Request timeout** (5, 10, 15, or 30 seconds) stays the hard limit.

**Latency trend.** On the check page, the **Test duration (avg)** metric follows the time range you pick, back to the start of your plan's history: 14 days on Free, 90 on Pro, a year on Scale. The region filter splits it by city, and the samples table shows the duration and status code of each run. The console shows no percentiles. `GET /v1/endpoints/{id}/history` returns `latency_ms` for every sample, so you can compute p50 and p95 yourself.

**Status page.** Link the canary to the "Voice responses" component. Under **When the check is down**, pick **Create an incident automatically**. The default is **Don't create an incident**. If you want a person to approve the incident before it goes public, pick **Ask me to review first** instead.

When your voice agent goes quiet, your users should hear why from you. The free plan includes 10 checks from one region, Pro checks from any 5 of 17 regions, and Scale from all 17. See [pricing](/pricing/).
