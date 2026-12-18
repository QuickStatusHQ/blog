# Validation summary

Status
validated

Date: 2026-12-18

Host: Docker Desktop on ARM (aarch64). nginx 1.27.5 and Envoy 1.32.13 in front of a Python 3.12 socket server, same lab as the 502 post.

## What was checked

Slow upstreams sleep before answering (8 s and 75 s). For the connect timer, an `iptables -A OUTPUT -p tcp --dport 8010 -j DROP` rule in the nginx container dropped the SYN packets. Times are wall-clock seconds measured around curl.

## 1. nginx timers

```
location /slow { proxy_read_timeout 3s; }       -> 504 after 3 s    upstream timed out (110: Operation timed out) while reading response header from upstream
location /slowdefault (75 s upstream, no setting) -> 504 after 60 s
location /blackhole { proxy_connect_timeout 3s; } -> 504 after 3 s    upstream timed out (110: Operation timed out) while connecting to upstream
location /blackholedefault (no setting)           -> 504 after 60 s
/refused (nothing listening)                      -> 502 at once
/closed (accept, then close)                      -> 502 at once
```

An unroutable address (10.255.255.1, then 172.19.0.250) did not time out on Docker Desktop: the connection was answered and closed, giving 502 after 13 s. The iptables rule was used instead.

Rerun on 2026-12-19 with the Debian-based `nginx:1.27` image (nginx 1.27.5, Debian 12), same timer settings: both timeouts gave 504, and the log text differs only in the errno description:

```
upstream timed out (110: Connection timed out) while reading response header from upstream
upstream timed out (110: Connection timed out) while connecting to upstream
```

Alpine (musl) prints `Operation timed out` for errno 110; Debian (glibc) prints `Connection timed out`.

## 2. Envoy route timeout

```
/slow2s (route timeout: 2s)        -> 504 after 2 s    body: upstream request timeout
/slowdefault (no timeout set)      -> 504 after 15 s   body: upstream request timeout
/refused                           -> 503              body: upstream connect error or disconnect/reset before headers. reset reason: remote connection failure, ...
```

## 3. Not run

- Whether the upstream keeps working after the proxy gives up was not measured.
- CDN and cloud load balancer timeouts, Istio and other Envoy-based gateways, and the per-location `proxy_read_timeout 120s` example were not tested.
