# Validation summary

Status
validated

Date: 2026-12-19

Host: Docker Desktop 27.4 on ARM (aarch64). One Docker network with a Python 3.12.16 HTTP server (`python:3.12-alpine`) as the app, and in front of it: nginx 1.27.5 (`nginx:1.27-alpine`, and `nginx:1.27` on Debian 12), Apache 2.4.72 (`httpd:2.4-alpine`, `mod_proxy` and `mod_proxy_http`), HAProxy 3.0.33 (`haproxy:3.0-alpine`) and Envoy 1.32.13 (`envoyproxy/envoy:v1.32-latest`). Client: curl 8.7.1 on the host.

## What was checked

The app answered `/ok` with 200, `/slow` with 200 after 3 s, and `/own503` with its own 503 and `Retry-After: 120`. Nothing listened on ports 8001 and 8002. Each proxy routed paths to one of those cases. Every path was requested with curl, and each proxy's log was read with `docker logs <container>` after the requests. Client address, server and host fields are trimmed below.

## 1. nginx

```
/ok            200
/own503        503   body "app says 503", Retry-After: 120, Server: nginx/1.27.5
/maintenance   503   return 503;
/ratelimit     200, then 503, 503   limit_req zone=rl (rate=1r/m)
/connlimit     second request while the first was running: 503; first: 200 after 3.0 s   limit_conn cl 1
/dead          502   one upstream, connection refused
/twodead       502   two upstreams, both refused
/alldown       502   one upstream marked down
```

nginx's own 503 (same page for `return 503`, `limit_req` and `limit_conn`, Alpine and Debian):

```
HTTP/1.1 503 Service Temporarily Unavailable
Server: nginx/1.27.5
Content-Type: text/html
Content-Length: 197

<html>
<head><title>503 Service Temporarily Unavailable</title></head>
<body>
<center><h1>503 Service Temporarily Unavailable</h1></center>
<hr><center>nginx/1.27.5</center>
</body>
</html>
```

The app's 503 through nginx kept the app's reason phrase and header: `HTTP/1.1 503 Service Unavailable`, `Retry-After: 120`.

Error log:

```
[error] limiting requests, excess: 1.000 by zone "rl", request: "GET /ratelimit HTTP/1.1"
[error] limiting connections by zone "cl", request: "GET /connlimit HTTP/1.1"
[error] connect() failed (111: Connection refused) while connecting to upstream, request: "GET /dead HTTP/1.1", upstream: "http://172.19.0.2:8001/dead"
[warn]  upstream server temporarily disabled while connecting to upstream, request: "GET /twodead HTTP/1.1", upstream: "http://172.19.0.2:8001/twodead"
[error] no live upstreams while connecting to upstream, request: "GET /alldown HTTP/1.1", upstream: "http://alldown/alldown"
```

`return 503` wrote no error log line. Debian's nginx wrote the same `limiting requests` line.

Fixes, after `nginx -s reload`:

```
/ratelimit429          200, then HTTP/1.1 429 Too Many Requests   limit_req_status 429;
/maint-retry           503 with Retry-After: 600                 add_header Retry-After 600 always; return 503;
/maint-retry-noalways  503 without Retry-After                   add_header Retry-After 600; return 503;
```

`nginx -T 2>/dev/null | grep -nE "limit_req|limit_conn|return 503"` printed the zone lines (137, 138) and every location that used them or `return 503` (146–151).

## 2. Apache httpd

```
/ok      200
/own503  503   HTTP/1.1 503 Service Unavailable, Retry-After: 120
/dead    503   three requests in a row, each 503 in under 5 ms
```

Page for `/dead`: `HTTP/1.1 503 Service Unavailable`, `Server: Apache/2.4.72 (Unix)`, title `503 Service Unavailable`, text "The server is temporarily unable to service your request due to maintenance downtime or capacity problems. Please try again later."

Error log, the same pair for every request:

```
[proxy:error] (111)Connection refused: AH00957: http: attempt to connect to 172.19.0.2:8001 (app:8001) failed
[proxy_http:error] AH01114: HTTP: failed to make connection to backend: app
```

## 3. HAProxy

`timeout connect 2s`, default retries.

```
/ok       200
/own503   503   retry-after: 120 passed through
/dead     503 after 3.0 s   no health check, server refused
/checked  503 after 4 ms    server with "check inter 1s", already marked DOWN
```

Page: `HTTP/1.1 503 Service Unavailable`, body `<html><body><h1>503 Service Unavailable</h1>No server is available to handle this request.</body></html>`.

Log:

```
[WARNING] Server be_checked/app is DOWN, reason: Layer4 connection problem, info: "Connection refused", check duration: 0ms. 0 active and 0 backup servers left.
fe be_dead/app 0/0/-1/-1/3013 503 217 - - SC-- 1/1/0/0/3 0/0 "GET /dead HTTP/1.1"
fe be_checked/<NOSRV> 0/-1/-1/-1/0 503 217 - - SC-- 1/1/0/0/0 0/0 "GET /checked HTTP/1.1"
```

The last field of `1/1/0/0/3` is the retry count.

## 4. Envoy

```
/ok       200
/own503   503   body "app says 503", retry-after: 120 passed through
/dead     503   flag UF   body: upstream connect error or disconnect/reset before headers. reset reason: remote connection failure, transport failure reason: delayed connect error: Connection refused
/checked  503   flag UF   same body; HTTP health check on /ok every 1 s, unhealthy_threshold 1
/nopanic  503   flag UH   body: no healthy upstream; same health check plus healthy_panic_threshold 0
```

Response headers: `HTTP/1.1 503 Service Unavailable`, `content-type: text/plain`, `server: envoy`. With the only host failing its health check and the default panic threshold, Envoy still sent requests to it (`UF`). Only with the threshold at 0 did it answer `no healthy upstream` without connecting (`UH`, upstream `-`).

## 5. Backend from the proxy network

```
docker run --rm --network lab503 curlimages/curl:8.11.1 -sv http://app:8001/
* connect to 172.19.0.2 port 8001 from 172.19.0.8 port 44736 failed: Connection refused
* Failed to connect to app port 8001 after 0 ms: Could not connect to server
```

The same container got 200 from `http://app:8000/ok`.

## 6. Retry-After, and limits clearing

Headers of each server's own 503, searched for `Retry-After`:

```
nginx return 503       HTTP/1.1 503 Service Temporarily Unavailable   no Retry-After
nginx limit_req        HTTP/1.1 503 Service Temporarily Unavailable   no Retry-After
Apache /dead           HTTP/1.1 503 Service Unavailable               no Retry-After
HAProxy /checked       HTTP/1.1 503 Service Unavailable               no Retry-After
Envoy /nopanic, /dead  HTTP/1.1 503 Service Unavailable               no Retry-After
```

Connection limit: a request in the background, a second one 0.5 s later, a third after the first finished (curl `-w '%{http_code} %{time_total}s'`):

```
during 503
first 200 3.008161s
after 200 3.009974s
```

Rate limit (`rate=1r/m`): one request, then `sleep 61`, then the same request:

```
now 503
after 61s 200
```

## 7. Commands from the post, run against the lab

```
$ curl -si http://127.0.0.1:18081/maintenance | head -20
HTTP/1.1 503 Service Temporarily Unavailable
Server: nginx/1.27.5
Content-Type: text/html
Content-Length: 197
Connection: keep-alive

<html>
<head><title>503 Service Temporarily Unavailable</title></head>
...

$ curl -si http://127.0.0.1:18083/dead | head -20
HTTP/1.1 503 Service Unavailable
Server: Apache/2.4.72 (Unix)
Content-Length: 339
Connection: close
Content-Type: text/html; charset=iso-8859-1
...
<title>503 Service Unavailable</title>
...

$ nginx -t && nginx -s reload
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
[notice] signal process started
```

HAProxy `/dead` timing, curl `-w '%{http_code} %{time_total}s'`: `503 3.015811s`.

## 8. Not run

- IIS, Kubernetes ingress controllers, AWS load balancers, Cloudflare, and app servers such as PHP-FPM or gunicorn.
- Changing a `limit_req` rate, `limit_conn_status`, `burst` and other `limit_req` options.
- Removing the `return 503` maintenance rule (it answered 503 on every request while it was in place).
- Recovery: no backend was brought back up, so how fast Apache, HAProxy or Envoy return to 200 was not measured.
- Browser rendering of these pages.
