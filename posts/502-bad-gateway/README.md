---
title: "502 Bad Gateway: the proxy's error log names the cause"
seo_title: "502 Bad Gateway: what it means and how to fix it"
description: "A 502 means the proxy reached your app and got nothing usable back. We broke an upstream 8 ways behind nginx and recorded the log line each one leaves."
section: Troubleshooting
cover:
  label: "502"
  chain:
    steps:
      - { text: "browser", state: ok }
      - { text: "nginx", state: ok }
      - { text: "app", state: fail }
next:
  - slug: 504-gateway-timeout
    when: "The log says timed out"
  - slug: only-some-pages-return-502
    when: "Only one path returns 502"
  - slug: a-200-that-is-still-down
    when: "The status is fine, the page is broken"
date: "2026-12-18"
validated: "2026-12-18"
# Target keyword: 502 bad gateway errors (secondary: 502 bad gateway nginx, 502 bad gateway how to fix, what does bad gateway mean, 502 bad gateway problem).
# Page one on 2026-12-18: Linuxize, DigitalOcean community threads, Better Stack, DeployHQ, NameHero, dev.to. Checklists; none maps each error log line to the failure that wrote it.
---

A 502 Bad Gateway means the server you reached is a proxy, and the app behind it gave the proxy nothing it could pass on. The proxy is fine. The problem is the app, or the connection between the two, and the proxy's error log names which one in a single line.

We put nginx 1.27 in front of a small server, broke that server 8 ways, and recorded what each failure wrote to the log.

## 1. Find out who sent the 502

```
curl -sI https://example.com/ | head -5
```

nginx's own error page has a `Server: nginx` header and a body that ends with `nginx`. If the body is your app's page instead, the app sent the 502 itself, or a proxy behind it did. In our test, an app that returned its own 502 went through nginx unchanged, and nginx logged nothing. An empty error log at the time of the 502 means you should look one layer further back.

## 2. Read the error log

```
tail -n 50 /var/log/nginx/error.log
```

In a container, use `docker logs <container>`. Look for the line with `upstream` in it at the time of the error. These are the lines we got:

| Log line | What happened | Status the client saw |
| --- | --- | --- |
| `connect() failed (111: Connection refused) while connecting to upstream` | Nothing listens on that address and port: the app is down, or `proxy_pass` points at the wrong port | 502 |
| `upstream prematurely closed connection while reading response header from upstream` | The app accepted the request and closed the connection without answering: it crashed, was killed, or a worker limit cut it off | 502 |
| `upstream sent too big header while reading response header from upstream` | The response headers were larger than nginx's buffer. Ours had a 9 KB cookie | 502 |
| `could not be resolved (3: Host not found)` | The upstream hostname did not resolve. Ours was set through a variable with `resolver` | 502 |
| `connect() to unix:/sock/app.sock failed (13: Permission denied)` | nginx's worker user cannot open the app's socket | 502 |
| `upstream sent no valid HTTP/1.0 header` | The upstream answered with something that is not HTTP | No status line: curl printed `Received HTTP/0.9 when not allowed` and exited with 1 |
| `upstream timed out` | The app did not answer in time | 504, not 502 |
| `upstream prematurely closed connection while reading upstream` | The app sent the headers, then closed before the body was complete | 200 with a cut-off body |

The socket error is logged at `[crit]`, not `[error]`. A search for `[error]` misses it, so search for `upstream` instead.

The last two rows are worth knowing even when you are chasing a 502. A timeout is a 504 with its own fixes, covered in [504 Gateway Timeout](/blog/504-gateway-timeout/). A body that stops halfway still arrives as 200: curl reported `curl: (18)` for the missing bytes, and a check that only reads the status would have called it up.

## 3. Fix the cause the log names

**Connection refused.** Request the app directly from the proxy host, using the address in `proxy_pass`:

```
curl -sv http://127.0.0.1:8080/
```

If that is refused too, the app is not running or listens on another port. Start it, or fix the port in `proxy_pass`. If it works, the address in the nginx config is wrong. `nginx -T | grep proxy_pass` shows every upstream nginx is using.

**Closed the connection.** Read the app's own log at the same second. A crash, an out-of-memory kill, or a worker that hit its time limit all look like this from nginx.

**Headers too big.** Raise the buffer for that location, or send smaller headers:

```
proxy_buffer_size 16k;
proxy_buffers 8 16k;
```

**Name not resolved.** Look up the name from the proxy host with `dig` or `getent hosts`. A name that works on your laptop can fail inside a container or behind a different resolver.

**Permission denied on a socket.** Give nginx's worker user access to the socket file, for example by putting both services in one group and making the socket group-writable.

After any config change, test before you reload, so a typo does not take down the sites that still work:

```
nginx -t && systemctl reload nginx
```

## 4. Other proxies use other codes

The status depends on the proxy, not only on the failure. Envoy 1.32 answered a refused connection with **503**, not 502, and this body:

```
upstream connect error or disconnect/reset before headers. reset reason: remote connection failure, transport failure reason: delayed connect error: Connection refused
```

An app that closed the connection got the same 503 with `reset reason: connection termination`. If your platform runs on Envoy, a 503 with that text is the same family of problem as an nginx 502.

If only some paths return 502 while the home page works, the failing path has its own upstream. [Only some pages return 502](/blog/only-some-pages-return-502/) covers that case.

A 502 is the proxy telling you the app is down or broken. Read the proxy's log line first: it names the cause before you guess.

## Watch it from outside

The log tells you why the last 502 happened. A check from outside tells you when the next one starts, before a customer does.

In QuickStatus.dev, click **Add check** and choose **Website or API**. With the default **Up when** (any response below 500), a 502 or 504 counts as down. **Mark down after** 3 failed runs in a row (the default) skips a single dropped request. To catch the cut-off body from the table above, add a **Text to search for** that only appears near the end of a healthy page. Free checks run every 5 minutes; Pro checks every minute.

When the app behind your proxy goes down at night, you want to be the first to know, not the last. [Start with 10 free checks](/pricing/).
