---
title: "503 Service Temporarily Unavailable: which server said no"
seo_title: "503 Service Unavailable: what it means and how to fix it"
description: "A 503 means a server turned your request down for now. The wording of the page is your first clue to which one: nginx, Apache, HAProxy, Envoy or your own app."
section: Troubleshooting
cover:
  label: "503"
  chain:
    steps:
      - { text: "browser", state: ok }
      - { text: "proxy", state: fail }
      - { text: "app", state: skip }
next:
  - slug: 502-bad-gateway
    when: "nginx says 502 for the same dead app"
  - slug: website-down-message-to-customers
    when: "Customers are seeing the error now"
  - slug: connection-refused
    when: "The body says Connection refused"
date: "2026-12-19"
validated: "2026-12-19"
# Target keyword: 503 service temporarily unavailable (secondary: 503 service unavailable, service is unavailable 503, what does 503 service unavailable mean, 503 service temporarily unavailable nginx).
# Page one on 2026-12-19: MDN, WordPress and hosting guides (Hostinger, Contabo), http.dev, itpro, Lifewire, IONOS, Microsoft Tech Community, hyperping. Cause lists; none shows what each server's 503 looks like or which layer sent it.
---

A 503 Service Unavailable means a server decided not to handle your request right now: a limit was hit, maintenance mode is on, or there is no working backend to pass the request to. The page's wording is the first clue to which server said no, and that server's log or config confirms it. In our test, nginx used the wording "503 Service Temporarily Unavailable" for its own limits and its maintenance rule, and answered 502 when it could not connect to the app.

We put nginx 1.27, Apache 2.4, HAProxy 3.0 and Envoy 1.32 in front of a small app, made each of them return 503, and recorded the response and the log line every case left.

## 1. Read the status line, headers and body

```
curl -si https://example.com/ | head -20
```

`-i` adds the status line and headers to the output, and `head -20` keeps the first 20 lines, enough for the start of the body. In our test, each server's 503 looked like this:

| What you see | Who sent it in our test |
| --- | --- |
| `503 Service Temporarily Unavailable`, a page that ends with `nginx/1.27.5` | nginx itself |
| `503 Service Unavailable`, "The server is temporarily unable to service your request due to maintenance downtime or capacity problems." | Apache's proxy module |
| `503 Service Unavailable`, "No server is available to handle this request." | HAProxy |
| `server: envoy` and a plain-text body: `no healthy upstream`, or `upstream connect error or disconnect/reset before headers` | Envoy |
| `503 Service Unavailable` with the app's own page (ours said `app says 503` and sent `Retry-After: 120`) | The app, passed through |

Do not go by the `Server` header alone. When our app returned its own 503 through nginx, the response still said `Server: nginx/1.27.5`; only the body was the app's. `Retry-After` is a clue too: none of the four servers added one to its own 503, and all four passed the app's header through unchanged.

If the body is your app's page, the app most likely sent the 503 and the proxy passed it on. Confirm it on the app's side, for example by requesting the app directly at the same moment, before you skip steps 2 and 3.

The wording "HTTP Error 503. The service is unavailable." comes from IIS on Windows, which we did not test.

## 2. Check nginx's limits and maintenance rule

A refused upstream, two refused upstreams, and an upstream marked `down` all gave 502 from nginx in our test, not 503. That case is in [502 Bad Gateway](/blog/502-bad-gateway/).

nginx's own 503 came from three rules. Its error log names two of them. We read it with `docker logs <container>`; a host install usually writes it to `/var/log/nginx/error.log`.

| Error log line | Rule | What happened | What to do |
| --- | --- | --- | --- |
| `limiting requests, excess: 1.000 by zone "rl"` | `limit_req` | The client sent requests faster than the zone's rate | Raise the rate, or answer 429 (below) |
| `limiting connections by zone "cl"` | `limit_conn` | The client had too many requests open at once. Ours allowed 1, so a second request during a slow one got 503 | Raise the limit, or find why requests stay open |
| No error log line in our test | `return 503;` | A maintenance switch in the config | Confirm it in the config, then remove it when the work is done |

To find the rule, search the full config nginx loaded:

```
nginx -T 2>/dev/null | grep -nE "limit_req|limit_conn|return 503"
```

**A rate limit hit real users.** If the limit is too low, raise the zone's `rate`; we did not test a change of rate. If the limit is right, make it answer with its own code. With `limit_req_status 429;` the same limit returned `429 Too Many Requests`, so clients and monitoring can tell a limit from an outage. It does not let more requests through. The two directives below are the ones we tested; the `location` and `proxy_pass` are examples:

```
location /api/ {
    limit_req zone=rl;
    limit_req_status 429;
    proxy_pass http://app;
}
```

nginx has a matching `limit_conn_status` for connection limits; we did not test it.

**Maintenance is on.** Remove the `return 503` when the work is done. While it is on, tell clients when to come back. `add_header` needs `always` here: without it, nginx left `Retry-After` off the 503.

```
location / {
    add_header Retry-After 600 always;
    return 503;
}
```

Test the config, then reload:

```
nginx -t && nginx -s reload
```

## 3. Check the backend behind Apache, HAProxy or Envoy

These three answered 503 in our test where nginx answered 502: nothing listened on the backend port. Apache wrote the reason to its error log, HAProxy and Envoy to their access logs:

| Server | Log | What happened |
| --- | --- | --- |
| Apache 2.4, error log | `(111)Connection refused: AH00957: http: attempt to connect to 172.19.0.2:8001 (app:8001) failed`, then `AH01114: HTTP: failed to make connection to backend: app` | The backend refused the connection |
| HAProxy 3.0, no health check | Access log contains `503 217 - - SC-- 1/1/0/0/3`; the last 3 is the retry count | The backend refused; the 503 came after 3 seconds of retries |
| HAProxy 3.0, with a health check | `Server be_checked/app is DOWN, reason: Layer4 connection problem`, then requests logged as `<NOSRV>` | The check had marked the only server down, so the 503 was immediate |
| Envoy 1.32 | Access log flag `UF` | The connection to the backend failed |
| Envoy 1.32, all hosts failing a health check | Flag `UH`, body `no healthy upstream` | No host passed the health check |

Envoy's health check has a catch. With the only host failing its check and the default panic threshold, Envoy still tried that host on every request and logged `UF`. With `healthy_panic_threshold` set to 0, it answered `no healthy upstream` without connecting and logged `UH`.

For every row, the next step is the same: request the backend from the proxy's own host or network, at the address the log names.

```
curl -sv "http://<backend-host>:<port>/"
```

Ours printed:

```
* connect to 172.19.0.2 port 8001 from 172.19.0.8 port 44736 failed: Connection refused
* Failed to connect to app port 8001 after 0 ms: Could not connect to server
```

Our app was running the whole time, on port 8000; the same request to `http://app:8000/ok` returned 200. The proxy was pointed at a port where nothing listened. So check both: whether the app is running, and whether the address in the proxy config is the one the app listens on. If the proxy points at the wrong port, correct it in the proxy config; we did not test that fix.

## 4. Decide whether to wait

In our test, the limits cleared without a change. The rate limit (`rate=1r/m`) gave 503, and the same request 61 seconds later gave 200. The connection limit gave 503 while a slow request was open, and 200 for the next request after it finished. That request still took 3 seconds: the limit cleared, the slow path did not.

The others did not clear by themselves. The maintenance rule answered 503 on every request. The backend that refused connections gave 503 on every request, from all three servers that proxied to it.

If the app sent the 503, look at its `Retry-After`. That is the app's own hint, and all four proxies passed it through unchanged; we did not test whether our app recovered by then.

If it will not clear soon, tell the people who are seeing it. [Website down message to customers](/blog/website-down-message-to-customers/) has the email, banner and status post.

The 503 page points at the server that answered. nginx's error log names its limits, a maintenance rule shows up only in the config, and the other three proxies log the backend they could not reach. Check before you change anything: the same refused backend was a 503 behind Apache, HAProxy and Envoy, and a 502 behind nginx.

## Watch it from outside

The log tells you why the last 503 happened. A check from outside tells you when the next one starts.

In QuickStatus.dev, click **Add check** and choose **Website or API**. With the default **Up when** (any response below 500), a 503 counts as down, and a 429 from a rate limit counts as up. **Mark down after** 3 failed runs in a row (the default) skips a single refused request. Free checks run every 5 minutes; Pro checks every minute.

For planned work, schedule a maintenance window on the check and its status page component. The check is paused during the window, so your own `return 503` does not open an outage, and the component shows **Under maintenance**. Maintenance windows work on every plan.

A check sees the 503, not the rule behind it. The reason is still in the server's log.

When the next 503 is not one you planned, you want to hear about it from a check, not from a customer. [Start with 10 free checks](/pricing/).
