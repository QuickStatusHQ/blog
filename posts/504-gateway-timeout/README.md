---
title: "504 Gateway Timeout: which timer ran out"
seo_title: "504 Gateway Timeout: what it means and how to fix it"
description: "A 504 means a proxy waited for your app and gave up. Which timer fired, connect or read, and Envoy's 'upstream request timeout', tested with exact log lines."
section: Troubleshooting
cover:
  label: "504"
  latency:
    limit: 60
    points: [2, 3, 2, 4, 3, 2, 61, 61, 61, 3, 2, 3]
next:
  - slug: 502-bad-gateway
    when: "It is a 502, not a 504"
  - slug: one-failed-check-is-noise
    when: "It happens once, then works"
  - slug: tts-api-latency-monitoring
    when: "The API is slow, not down"
date: "2026-12-18"
validated: "2026-12-18"
# Target keyword: 504 gateway timeout meaning (secondary: 504 bad gateway, upstream request timeout).
# Page one on 2026-12-18: MDN, cPanel, Sucuri, IONOS, phoenixNAP, Kinsta, http.dev. Definitions and visitor advice; none shows which proxy timer fired or Envoy's wording.
---

A 504 Gateway Timeout means a proxy or load balancer forwarded your request, waited for the server behind it, and gave up before an answer arrived. The server behind it may still be working on the request. To fix it, find out which timer ran out: the one for opening the connection, or the one for waiting for the reply.

We tested both timers in nginx 1.27 and the route timeout in Envoy 1.32, and recorded what each one logs and returns.

## 1. 504 or 502?

The two codes are often mixed up, and people search for a "504 bad gateway". They point in different directions:

| What the app did | nginx returned | After |
| --- | --- | --- |
| Refused the connection (not running) | 502 | at once |
| Closed the connection without answering | 502 | at once |
| Never accepted the connection (packets dropped) | 504 | the connect timeout |
| Accepted, then did not answer in time | 504 | the read timeout |

A 502 means the app answered badly or not at all, and quickly. A 504 means nothing came back within the time limit. If you have a 502, read [502 Bad Gateway](/blog/502-bad-gateway/) instead.

## 2. Find which timer fired

nginx writes one line per timeout to its error log (`/var/log/nginx/error.log`, or `docker logs`). The end of the line tells the two timers apart:

| Line ends with | Timer | Default |
| --- | --- | --- |
| `while connecting to upstream` | `proxy_connect_timeout` | 60 s |
| `while reading response header from upstream` | `proxy_read_timeout` | 60 s |

The start of the line depends on the system. nginx on Debian logged `upstream timed out (110: Connection timed out)`, and nginx on Alpine logged `upstream timed out (110: Operation timed out)`, for the same error. Search the log for `upstream timed out` to find both.

Both defaults gave a 504 after 60 seconds in our test. A 504 that arrives after almost exactly 60 seconds, every time, is nginx's default timer.

**While connecting** means the app's address did not answer at all. Look at the network between the two: a firewall rule, a security group, a server that is off, or an IP address that no longer belongs to the app. Our test dropped the packets with a firewall rule, and that is the line it produced.

**While reading the response header** means the connection worked and the app was too slow. Something in the request took longer than the limit: a slow database query, a call to another API, a large export, or a queue of requests waiting for a free worker.

## 3. "upstream request timeout" is Envoy

If the 504 page says only this:

```
upstream request timeout
```

the proxy is Envoy, or something built on it. Envoy's route timeout defaulted to 15 seconds in our test, much shorter than nginx's 60. A request that takes 20 seconds works through nginx and fails through Envoy. The setting is the `timeout` on the route:

```yaml
route: { cluster: app, timeout: 60s }
```

Envoy answers a refused connection differently, with a 503 that starts with `upstream connect error or disconnect/reset before headers`. That is the Envoy version of a 502.

## 4. Fix it without hiding it

Find the request that was slow. Take the time of the 504 and look in the app's log for the request that started then. Its duration and the endpoint tell you what to speed up.

If one endpoint is slow on purpose, such as a report or an upload, raise the timer for that path only, not for the whole site:

```
location /reports/ {
    proxy_pass http://app;
    proxy_read_timeout 120s;
}
```

Work that takes minutes belongs in a background job: return at once, and let the client poll for the result. A higher timeout just means users wait longer for the same failure.

Every hop has its own limit: a CDN, a load balancer, nginx, the app server. The shortest one decides when users see a 504, so check each layer, not just the one you control.

A 504 is a clock that ran out. Find which clock, then decide whether the request should be faster or the clock longer.

## Watch it from outside

The log tells you which timer fired last time. A check from outside notices when responses start getting slow, before they reach the limit.

In QuickStatus.dev, a **Website or API** check counts a 504 as down, because it is not below 500. Set **Request timeout** (5, 10, 15, or 30 seconds) shorter than your proxy's limit, so the check fails before users hit the 504. **Slow above (ms)** marks the check **Slow**, not down, and alerts you when responses cross a time you choose. That is usually the warning that comes before a 504. Free checks run every 5 minutes; Pro checks every minute.

A 504 at the end of a slow week was usually visible at the start of it. [Start with 10 free checks](/pricing/).
