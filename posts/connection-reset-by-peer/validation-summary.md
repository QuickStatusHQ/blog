# Validation summary

Status
validated

Date: 2026-12-25

Host: Docker Desktop 27.4 on ARM (aarch64), Linux kernel 6.10.14-linuxkit, IPv4 only.

- Server and main client: `python:3.12-slim` (Debian 13.8) with Python 3.12.16, curl 8.14.1, wget 1.25.0, tcpdump 4.99.5, iptables 1.8.11 (nf_tables), iproute2 `nstat` and OpenSSH 10.0p2.
- Python clients: `http.client`, requests 2.34.2 with urllib3 2.8.1, httpx 0.29.0.
- Other clients: Node 22.24.0 `http.get` and `fetch` (`node:22-slim`, undici 6.29.2), OpenJDK 21.0.13.1 (`eclipse-temurin:21-jdk`), Playwright 1.49.0 with Chromium 131.0.6778.33, Firefox 132.0 and WebKit 18.2.
- Proxy: nginx 1.27.5 (`nginx:1.27`).

## What was checked

A small Python socket server gave each port one way of ending a connection: read the request and close with `SO_LINGER` 0, close without reading the request, read the request and close normally, reset halfway through the body, reset right after accepting, and reset during the TLS handshake. Every client above ran against the first ports. Then nginx proxied to the same ports, a router container with a firewall rule sat between a client and a server on two Docker networks, a Node server closed idle connections behind nginx, and `sshd` ran with its login limits. Container addresses are kept because they are on private lab networks.

## 1. What each client printed

```
                     reset (SO_LINGER 0)                                  closed normally, no answer
curl                 (56) Recv failure: Connection reset by peer          (52) Empty reply from server
http.client          ConnectionResetError: [Errno 104] Connection         RemoteDisconnected: Remote end closed
                     reset by peer                                        connection without response
requests             ConnectionError: ('Connection aborted.',             ConnectionError: ('Connection aborted.',
                     ConnectionResetError(104, 'Connection reset          RemoteDisconnected('Remote end closed
                     by peer'))                                           connection without response'))
httpx                ReadError: [Errno 104] Connection reset by peer      RemoteProtocolError: Server disconnected
                                                                          without sending a response.
Node http.get        ECONNRESET | read ECONNRESET                         ECONNRESET | socket hang up
Node fetch           fetch failed, cause ECONNRESET read ECONNRESET       fetch failed, cause UND_ERR_SOCKET
                                                                          other side closed
Java URL             SocketException: Connection reset                    SocketException: Unexpected end of file
                                                                          from server
Java HttpClient      IOException: HTTP/1.1 header parser received         same message
                     no bytes
Chromium             net::ERR_CONNECTION_RESET                            net::ERR_EMPTY_RESPONSE
Firefox              NS_ERROR_NET_RESET                                   NS_ERROR_NET_RESET
WebKit               Error receiving data: Connection reset by peer       Connection terminated unexpectedly
```

`isinstance(e, ConnectionResetError)` was true for Python's `RemoteDisconnected`.

A close without reading the request gave the same client messages as `SO_LINGER` 0. The port that reset right after accepting gave `write ECONNRESET` in Node. `wget -t 1`: `Read error (Connection reset by peer) in headers.` Reset during the TLS handshake: `curl: (35) Recv failure: Connection reset by peer`. Reset halfway through the body: curl exit 56 with `http=200 size=100`.

Packets on the client, trimmed to addresses and flags:

```
reset:            C > S [S]   S > C [S.]   C > S [.]   C > S [P.] 72 bytes   S > C [.] ack 73   S > C [R.]
normal close:     C > S [S]   S > C [S.]   C > S [.]   C > S [P.] 72 bytes   S > C [.] ack 73   S > C [F.]   C > S [F.]
```

## 2. Killing the app with a request in flight

`/slow` waits 20 s. Two clients sent a request, then the process was killed.

```
Node server, kill -KILL          client 1: (52) Empty reply from server   client 2: (52) Empty reply from server
Node server, kill -TERM          client 1: (52)                           client 2: (52)
docker kill (whole container)    (52) Empty reply from server
Python server that handles one   client being served: (52)                client waiting in the queue:
request at a time, kill -KILL                                             (56) Recv failure: Connection reset by peer
next request, all cases          (7) Failed to connect to <host> port 3000 after 0 ms: Could not connect to server
```

## 3. Kernel counters on the server

`nstat -az TcpOutRsts TcpExtTCPAbortOnData TcpExtTCPAbortOnClose` before and after 10 requests:

```
                                              TcpOutRsts   TCPAbortOnClose   TCPAbortOnData
closed without reading the request               +10            +10                0
read the request, SO_LINGER 0                    +10              0              +10
reset halfway through the body, SO_LINGER 0      +10              0              +10
read the request, closed normally                  0              0                0
refused, nothing listening on the port           +10              0                0
closed normally, client sent more data later     +10              0                0
```

In the last row the client's next read returned end of file, and its second write failed with `BrokenPipeError [Errno 32] Broken pipe`.

Early answer to an upload. The server read 1 KB of a 20 MB POST, answered 413 and closed:

```
curl       3 of 3   http=413
requests   10 of 10 status 413
Node http  10 of 10 status 413, and 9 of the 10 requests also raised ECONNRESET (8 write, 1 read)
```

## 4. A router that sends the reset

Client 172.20.0.3, router 172.20.0.2 / 172.21.0.2, server 172.21.0.3 on a second Docker network. The server streamed a response slowly. One second in, the router got `iptables -A FORWARD -p tcp --dport 9000 -j REJECT --reject-with tcp-reset`.

```
curl: (56) Recv failure: Connection reset by peer
server TcpOutRsts 0 -> 0

capture on the client (tcpdump -nn -v, SYN and RST only)
(ttl 64) 172.20.0.3.38798 > 172.21.0.3.9000: Flags [S], seq 298726356
(ttl 63) 172.21.0.3.9000 > 172.20.0.3.38798: Flags [S.], seq 1720300479
(ttl 64) 172.21.0.3.9000 > 172.20.0.3.38798: Flags [R], seq 1720300643

capture on the server
(ttl 63) 172.20.0.3.38798 > 172.21.0.3.9000: Flags [S]
(ttl 64) 172.21.0.3.9000 > 172.20.0.3.38798: Flags [S.]
(no reset)
```

The client also sent two resets of its own after it had closed.

The same rule with `--sport 9000`, which matches the server's packets:

```
curl: (28) Operation timed out after 6001 milliseconds with 100 out of 100000 bytes received
server app: ConnectionResetError [Errno 104] Connection reset by peer
```

Rerun on new networks with the two commands as printed in the post (`host <server>` on the client, `host <client>` on the server), client 172.19.0.3, server 172.20.0.3:

```
router resets                                              on the client          on the server
172.19.0.3.35288 > 172.20.0.3.9000: Flags [S]              ttl 64                 ttl 63
172.20.0.3.9000 > 172.19.0.3.35288: Flags [S.]             ttl 63                 ttl 64
172.20.0.3.9000 > 172.19.0.3.35288: Flags [R]              ttl 64                 not there

server resets (SO_LINGER 0), same router, no rule
172.19.0.3.53558 > 172.20.0.3.8101: Flags [S]              ttl 64                 ttl 63
172.20.0.3.8101 > 172.19.0.3.53558: Flags [S.]             ttl 63                 ttl 64
172.20.0.3.8101 > 172.19.0.3.53558: Flags [R.]             ttl 63                 ttl 64
```

`iptables -S FORWARD` on the router with the rule in place:

```
-P FORWARD ACCEPT
-A FORWARD -p tcp -m tcp --dport 9000 -j REJECT --reject-with tcp-reset
```

## 5. Server logs when the client resets

```
Python http.server       ConnectionResetError: [Errno 104] Connection reset by peer   (traceback naming the client address)
Node 22 http             clientError ECONNRESET read ECONNRESET
nginx, request unfinished   access log: "GET /ok HTTP/1.1" 400 0, nothing at the error level
```

## 6. Behind nginx 1.27.5

```
app resets before answering      502   recv() failed (104: Connection reset by peer) while reading response header from upstream
app closes without reading       502   recv() failed (104: Connection reset by peer) while reading response header from upstream
app closes normally, no answer   502   upstream prematurely closed connection while reading response header from upstream
app resets halfway through body  200   readv() failed (104: Connection reset by peer) while reading upstream
                                       access log: 200 0, curl: (18) end of response with 1000 bytes missing
```

## 7. Reused connections

Node 22.24.0 server with `keepAliveTimeout` 1000 (default printed as 5000, `keepAliveTimeoutBuffer` 1000). It closed idle connections after 2,000–2,004 ms.

Python `http.client` reusing one connection, 24 tries per delay around that moment, no added latency: all 200 until 20 ms before; at 10 ms before, 21 × 200, 2 × `RemoteDisconnected`, 1 × `ConnectionResetError`; from the closing time on, 24 of 24 `RemoteDisconnected`. With 40 ms added to the client's packets, failures started 40 ms before the closing time, all `RemoteDisconnected`.

nginx config, second case (the first had no `keepalive_timeout`):

```
upstream app { server ka:3000; keepalive 64; keepalive_timeout 1s; }
server { listen 80; location / { proxy_pass http://app; proxy_http_version 1.1; proxy_set_header Connection ""; } }
```

What the app received from the same `keepalive 64` upstream without the last two directives, 4 of 4 requests: `HTTP/1.0`, `connection: close`. With them: `HTTP/1.1` and no `connection` header.

nginx had 40 ms added to its packets. 20 parallel requests filled the pool, then 20 more followed after 1.90, 1.96, 1.98, 2.00 and 2.02 s:

```
                                GET            POST
default keepalive_timeout       100 × 200      90 × 200, 10 × 502
upstream keepalive_timeout 1s   100 × 200      100 × 200
```

nginx's error log for the first row: `upstream prematurely closed connection while reading response header from upstream`, 5 times for GET and 10 times for POST. Nothing in the second row.

A second run of the default setting, with `$upstream_status` in the access log: 100 of 100 GETs and 100 of 100 POSTs returned 200, and 5 GETs had the upstream status `502, 200`.

Because those two runs differed, a longer one with a separate Node server for each setting. 20 rounds of 20 parallel POSTs, each 1.86 to 1.95 s after the pool was last used:

```
                                POST                    nginx error log
default keepalive_timeout       342 × 200, 58 × 502     52 × upstream prematurely closed connection while reading response header from upstream
                                                         6 × recv() failed (104: Connection reset by peer) while reading response header from upstream
upstream keepalive_timeout 1s   400 × 200               nothing
```

Node's own `http.Agent` with `keepAlive: true` did not hit the race: it opened a new connection in 140 of 140 tries after 1.9 s or more.

## 8. SSH, OpenSSH 10.0p2 on both sides

Default `PerSourcePenalties`, wrong key 10 times in a row:

```
attempts 1-4    lab@ssh: Permission denied (publickey,password).
attempts 5-10   kex_exchange_identification: read: Connection reset by peer
                Connection reset by <ip> port 22
sshd log        drop connection #0 from [<client>]:48240 on [<server>]:22 penalty: failed authentication
```

An accepted key, tried once a second after that, was also dropped until 21 s after the last wrong key (27 `penalty` lines in the sshd log in total; the client's message was not recorded for these). With `PerSourcePenaltyExemptList` set to the client's network, 10 of 10 wrong-key attempts got `Permission denied`.

`MaxStartups=1` with one unauthenticated connection held open, 30 attempts: 29 × `Connection closed by <ip> port 22`, 1 × `kex_exchange_identification: read: Connection reset by peer`. sshd log: `drop connection #1 from [<client>]:39886 on [<server>]:22 Maxstartups`.

## 9. The checks in the product section

The HTTP and TCP checkers' own code, run locally in a container with httpx 0.29.0 against the test server. The guard that blocks private addresses was switched off in that test process only.

```
Website or API   answers 200                          up
                 resets after reading the request     down   ReadError
                 closes without reading               down   ReadError
                 closes normally, no answer           down   Server disconnected without sending a response.
TCP port         resets right after accepting         up, 3 of 3 (no payload set)
```

`httpx.get` called directly printed `[Errno 104] Connection reset by peer` for the same reset.

## 10. Not run

- Windows and macOS clients and servers, IPv6, and Docker Engine on Linux.
- Cloud load balancers, CDNs, cloud firewalls, VPNs, company proxies and NAT timeouts. The only device in between was our Linux router.
- Limits in fail2ban or `/etc/hosts.deny`, and `journalctl` for the sshd log: sshd wrote to a file.
- Fixing a real app that leaves a request unread. The comparison is between a port that reads the request before closing and one that does not.
- A production check against these faults.
