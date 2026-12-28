---
title: "Connection reset by peer: find out which side hung up"
seo_title: "Connection reset by peer: what it means and how to fix it"
description: "Connection reset by peer means something cut an open connection. It could be the server, the client or a firewall, so find out which before you change anything."
section: Troubleshooting
cover:
  label: "RST"
  chain:
    steps:
      - { text: "client", state: ok }
      - { text: "router", state: fail }
      - { text: "server", state: ok }
next:
  - slug: connection-refused
    when: "It says refused, not reset"
  - slug: 502-bad-gateway
    when: "nginx turns it into a 502"
  - slug: ssl-handshake-failed
    when: "It fails during the TLS handshake"
date: "2026-12-25"
validated: "2026-12-25"
# Target keyword: connection reset by peer (secondary: econnreset, read econnreset).
# Page one on 2026-12-25: Stack Overflow and Reddit threads, Pico, runxbuild, OneUptime, Microsoft Q&A, Super User, ServiceNow, Samba. Lists of possible causes; none shows real packets, or how to tell a server's reset from one sent by a device in between.
---

`Connection reset by peer` means the connection was open, and then a TCP reset packet ended it at once. The peer is the other end: the server if you see this in a client, the client if you see it in a server's log. A firewall or router in between can send the reset too, using the peer's address, so find out who sent it before you change anything.

We ran a small server in Docker that ended connections in several ways, then put nginx 1.27 and a router in front of it. We recorded what each client printed, what the logs said, and which packets arrived.

## 1. Check that it was a reset

Some clients report a normal close in almost the same words. Our server read the request, then either reset the connection or closed it normally without answering:

| Client | Reset | Closed without an answer |
| --- | --- | --- |
| curl 8.14 | `(56) Recv failure: Connection reset by peer` | `(52) Empty reply from server` |
| Python 3.12 `http.client` | `[Errno 104] Connection reset by peer` | `Remote end closed connection without response` |
| Node 22 `http.get` | `ECONNRESET`, `read ECONNRESET` | `ECONNRESET`, `socket hang up` |
| Node 22 `fetch` | `fetch failed`, cause `read ECONNRESET` | `fetch failed`, cause `other side closed` |
| Java 21 `URL` | `Connection reset` | `Unexpected end of file from server` |
| Chromium 131 | `ERR_CONNECTION_RESET` | `ERR_EMPTY_RESPONSE` |
| Firefox 132 | `NS_ERROR_NET_RESET` | `NS_ERROR_NET_RESET` |

Node's `ECONNRESET` code covers both, so read the message next to it. Firefox does not tell them apart, so if that is all you have, go to step 2.

The other messages in the right-hand column came from a normal close, with no reset packet. If you have one of those, look for a crash in the app's log: killing our app with `kill -9` or `docker kill` while it worked on a request gave `Empty reply from server`.

If the message says refused, the connection never opened: see [Connection refused](/blog/connection-refused/). If curl says `(35) Recv failure: Connection reset by peer`, the reset came during the TLS handshake: use step 2, then [SSL handshake failed](/blog/ssl-handshake-failed/).

If nginx or `sshd` is involved, its log may already name the cause. Look at step 5 or step 6 first, and come back to step 2 if the log says nothing.

## 2. Find out who sent it

Capture on both machines at once, as root, with your network interface in place of `eth0`. On the client:

```
tcpdump -nn -v -i eth0 "host <server> and tcp port <port> and tcp[tcpflags] & (tcp-syn|tcp-rst) != 0"
```

On the server, filter by the client's address instead:

```
tcpdump -nn -v -i eth0 "host <client> and tcp port <port> and tcp[tcpflags] & (tcp-syn|tcp-rst) != 0"
```

Reproduce the error, then find the same connection in both captures by its addresses and ports. This is what the client saw in one of our tests, trimmed to the TTL, addresses and flags. The server is `172.20.0.3`:

```
ttl 64  172.19.0.3.35288 > 172.20.0.3.9000: Flags [S]
ttl 63  172.20.0.3.9000 > 172.19.0.3.35288: Flags [S.]
ttl 64  172.20.0.3.9000 > 172.19.0.3.35288: Flags [R]
```

The last line looks like a reset from the server. The server's own capture had the first two packets and no reset. A router between the two had sent it, because of a firewall rule.

First make sure that both captures show the opening packets (`[S]` and `[S.]`) of the failed connection. If one does not, it is on the wrong interface or address, and a missing reset means nothing.

- **Both captures show the reset, and it comes from the server's address.** The server sent it. Go to step 3.
- **Only one capture shows it.** Suspect something in between. Go to step 4.
- **Both show it, and it goes from the client to the server.** The client ended the connection, so look for the cause in the client. When we did this on purpose, Python's `http.server` logged `Connection reset by peer` and Node raised `clientError` with `ECONNRESET`.

If you can only capture on the client, the TTL is a clue. Every router on the way takes one off. In the capture above, the server's real answer (`[S.]`) arrived with 63 and the reset with 64. When the server itself reset the connection through the same router, both arrived with 63. A difference is a reason to suspect the path; equal values prove nothing.

If you connect through a load balancer or proxy, that machine is the server in this capture. Repeat the test between it and the app. Behind NAT, the two captures show different addresses for the same connection; we did not test that.

## 3. Ask the server's kernel why it sent it

Linux keeps separate counters for some kinds of reset. Run this on the server, or inside the app's container, before and after you reproduce the error (`nstat` is part of iproute2):

```
nstat -az TcpOutRsts TcpExtTCPAbortOnClose TcpExtTCPAbortOnData
```

The counters cover every connection, so other traffic moves them too. We had no other traffic, and made 10 requests for each case:

| What happened on the server | `TcpOutRsts` | `TCPAbortOnClose` | `TCPAbortOnData` |
| --- | --- | --- | --- |
| The app closed without reading the request | +10 | +10 | 0 |
| The app set `SO_LINGER` to 0, then closed | +10 | 0 | +10 |
| Nothing listened on the port | +10 | 0 | 0 |
| The app had closed normally, then more data arrived | +10 | 0 | 0 |
| The app read the request and closed normally | 0 | 0 | 0 |

**`TCPAbortOnClose` goes up.** In our test the app closed a connection while data it had not read was waiting. The same app sent no resets when it read the request before closing. An app that dies with requests in its queue does this too: we killed a server that handles one request at a time, and the client being served got an empty reply while the client waiting behind it got the reset.

Uploads can do it too. Our server answered a 20 MB POST with 413 after reading 1 KB. Node's `http` client got the 413 every time, and in 9 of 10 requests it raised `ECONNRESET` as well.

**`TCPAbortOnData` goes up.** In our test this came from an app that set `SO_LINGER` to 0, which asks for a reset on close. Search the app, its libraries and the server's settings for `linger`.

**Only `TcpOutRsts` goes up.** We got this from a port with nothing listening, and from data that arrived after the app had closed the connection. Check whether the app restarted at that time, and whether the client kept using an old connection.

## 4. Check the firewall rules in between

List the forwarding rules on each Linux machine on the way, and look for `tcp-reset`:

```
iptables -S FORWARD
```

On our router this printed the rule we had added to break the connection:

```
-P FORWARD ACCEPT
-A FORWARD -p tcp -m tcp --dport 9000 -j REJECT --reject-with tcp-reset
```

It cut a download that was already running, and curl printed `Connection reset by peer`. When we turned the rule around to match the server's packets (`--sport 9000`), the two sides disagreed: the server's app got the reset, and the client saw nothing until its 6 second timeout. If only one side reports a reset, that is another reason to suspect the path.

We tested our own router only, not cloud firewalls, VPNs or company proxies.

## 5. Behind nginx, read the error log

| nginx error log | What the app did | What the client got |
| --- | --- | --- |
| `recv() failed (104: Connection reset by peer) while reading response header from upstream` | Reset before answering | 502 |
| `readv() failed (104: Connection reset by peer) while reading upstream` | Reset halfway through the body | 200 with the body cut off. curl printed `(18) end of response with 1000 bytes missing` |
| `upstream prematurely closed connection while reading response header from upstream` | Closed normally without answering | 502 |

The second row is easy to miss, because the access log says 200. The [502 post](/blog/502-bad-gateway/) covers the other lines.

If the first or third line appears now and then, and only some requests fail, look at reused connections. nginx can keep connections to the app open, and it may send a request at the moment the app closes an idle one.

We put nginx in front of a Node 22 server that closed idle connections after 2 seconds, added 40 ms of latency, and sent requests close to that moment. 58 of 400 POSTs failed with a 502. nginx logged 52 of them as `prematurely closed` and 6 as `Connection reset by peer`. No GET failed: nginx's access log showed the upstream status `502, 200` for some of them, so it had sent those again.

The fix is to let nginx drop idle connections before the app does:

```
upstream app {
    server <app>:3000;
    keepalive 64;
    keepalive_timeout 1s;
}
```

With that, 400 of 400 POSTs worked. The `location` also needs `proxy_http_version 1.1;` and `proxy_set_header Connection "";`. Without them, our nginx 1.27 sent `Connection: close` with every request. Pick a value below the time after which your app closes idle connections. In Node 22.24 that setting is `keepAliveTimeout`, 5 seconds by default. Ours was 1 second, and Node closed after 2, because it adds a 1 second buffer. nginx keeps idle upstream connections for [60 seconds](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive_timeout).

## 6. For SSH, read the sshd log

```
kex_exchange_identification: read: Connection reset by peer
```

The connection opened and was cut before the login started. Look in the `sshd` log for a line at the same second. With OpenSSH 10.0, `sshd` itself did this after failed logins. We tried a wrong key ten times in a row: the first four got `Permission denied`, the other six got the reset. `sshd` logged:

```
drop connection #0 from [<client>]:48240 on [<server>]:22 penalty: failed authentication
```

Stop retrying, fix the key, and wait. After those ten attempts, `sshd` also dropped the right key at first, and accepted it 21 seconds after the last wrong one.

`sshd_config` also has `PerSourcePenaltyExemptList`, which switches this protection off for the addresses you list. With our client's network in it, ten wrong keys in a row all got a plain `Permission denied`. Keep that list short.

A log line that ends in `Maxstartups` means too many logins were in progress at once. The client usually printed `Connection closed by <ip> port 22` for that one, and a reset once in 30 tries. If the log has no matching line, go back to step 2.

## 7. Retry only what is safe to repeat

A reset does not tell you whether the server did the work. In our first test the server had read the whole request before it reset the connection. Retrying a GET is fine. Retry a payment or an order only if the server can recognise the repeat, for example by [an idempotency key](/blog/idempotency-key/).

A reset packet carries an address, and that address can be borrowed. Capture the same connection on both ends before you decide which side to fix.

## Watch it from outside

A capture explains a reset you can reproduce; a check from outside tells you when resets start again.

In QuickStatus.dev, click **Add check** and choose **Website or API**. A reset fails the run. We ran the check's code locally against our test server: a reset was recorded as down with the error `ReadError`, and a normal close without an answer as `Server disconnected without sending a response.` **Mark down after** 3 failed runs in a row (the default) skips a single reset. Free checks run every 5 minutes; Pro checks every minute.

Two limits apply. A **TCP port** check without a payload passes once the port accepts the connection. Its code reported up for a port that reset every connection right after accepting, so use **Website or API** for anything that speaks HTTP. And a reset that hits one request in a hundred will usually miss a check that runs every few minutes. Count those in nginx's log.

If your app starts dropping every connection at night, a check can email you before a customer does. [Start with 10 free checks](/pricing/).
