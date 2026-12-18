# Validation summary

Status
validated

Date: 2026-12-18

Host: Docker Desktop on ARM (aarch64). nginx 1.27.5 (`nginx:1.27-alpine`) in front of a Python 3.12 socket server (`python:3.12-alpine`) on one Docker network. Envoy 1.32.13 (`envoyproxy/envoy:v1.32-latest`) for section 4.

## What was checked

Each nginx `location` proxied to one upstream port that failed in one way. Every path was requested with curl 8.7.1 from the host, and the nginx error log was read after each request. Client address, server and host fields are trimmed below.

## 1. Status and nginx log line per failure

```
/refused    502  [error] connect() failed (111: Connection refused) while connecting to upstream, upstream: "http://172.19.0.2:8009/refused"
/closed     502  [error] upstream prematurely closed connection while reading response header from upstream
/bigheader  502  [error] upstream sent too big header while reading response header from upstream     (9,000-byte Set-Cookie, default buffers)
/nodns      502  [error] no-such-host.invalid could not be resolved (3: Host not found)                (proxy_pass via variable, resolver 127.0.0.11)
/sock       502  [crit]  connect() to unix:/sock/app.sock failed (13: Permission denied) while connecting to upstream   (socket root:root 0600, worker uid 101)
/garbage    ---  [error] upstream sent no valid HTTP/1.0 header while reading response header from upstream
/halfbody   200  [error] upstream prematurely closed connection while reading upstream               (Content-Length 1000, 7 bytes sent; curl exit 18)
/slow       504  [error] upstream timed out (110: Operation timed out) while reading response header from upstream   (proxy_read_timeout 3s)
/app502     502  (no error log line; body "app says 502" passed through)
/ok         200
```

The `/slow` line is from Alpine's nginx. Debian's `nginx:1.27` image logs the same timeout as `upstream timed out (110: Connection timed out)` (see `504-gateway-timeout.md`).

`/garbage`: curl printed `Received HTTP/0.9 when not allowed` and exit 1; with `--http0.9` the body was the upstream's raw text. nginx sent no status line.

nginx's own 502 page has `Server: nginx` and the body `502 Bad Gateway ... nginx/1.27.5`.

## 2. Envoy

```
/refused   503  upstream connect error or disconnect/reset before headers. reset reason: remote connection failure, transport failure reason: delayed connect error: Connection refused
/closed    503  upstream connect error or disconnect/reset before headers. reset reason: connection termination
/ok        200
```

## 3. Not run

- The fixes in section 3 (`proxy_buffer_size`, socket group permissions, `ss`/`dig`/`getent`) were not applied and retested.
- Cloudflare, AWS load balancers, Apache, PHP-FPM, and gunicorn/uWSGI were not tested.
- Browser error pages for the no-status-line case were not checked.
