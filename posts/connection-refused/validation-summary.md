# Validation summary

Status
validated

Date: 2026-12-20

Host: Docker Desktop 27.4 on ARM (aarch64), Linux kernel 6.10.14-linuxkit. One Docker network (`crlab`) with:

- `srv`: `python:3.12-slim` (Debian 13.8) running a Python 3.12.16 `http.server`, with iptables 1.8.11 (nf_tables), iproute2 `ss`, curl 8.14.1 and OpenSSH 10.0p2.
- `cli`: `debian:bookworm-slim` (Debian 12.15) with curl 7.88.1, OpenBSD netcat 1.219, OpenSSH 9.2p1 and tcpdump 4.99.3.
- One-off clients: Python 3.12.16 `urllib` and httpx 0.28.1 (`python:3.12-slim`), Node 22.24.0 `fetch` and `http.get` (`node:22-slim`), OpenJDK 21.0.13.1 (`eclipse-temurin:21-jdk`), Playwright 1.49.0 with Chromium 131.0.6778.33, Firefox 132.0 and WebKit 18.2 (`mcr.microsoft.com/playwright/python:v1.49.0-noble`).
- Host client for published ports: curl 8.7.1 on macOS.

## What was checked

The server listened on port 8080 in one way at a time: not at all, on `127.0.0.1`, on `::1`, and on `0.0.0.0`. Section 1 used every client above against a port with nothing listening. The other cases used the clients named in each section: curl and nc for binding and firewall rules, Node and curl for `localhost`, host curl and the three browsers for published ports, and the three browsers for the dropped port. Then the server listened on `0.0.0.0` behind three iptables rules on port 8080: `REJECT` (default, `icmp-port-unreachable`), `REJECT --reject-with tcp-reset` and `DROP`. For SSH, `sshd` was first not running, then running on port 2222 only. Container addresses are kept because they are on a private lab network.

## 1. Nothing listening on srv:8080

```
curl 7.88.1:  curl: (7) Failed to connect to srv port 8080 after 1 ms: Couldn't connect to server     (exit 7)
curl -v:      * connect to 172.19.0.2 port 8080 failed: Connection refused
nc:           nc: connect to srv (172.19.0.2) port 8080 (tcp) failed: Connection refused             (exit 1)
Python:       URLError(ConnectionRefusedError(111, 'Connection refused'))
Node fetch:   TypeError: fetch failed | cause.code ECONNREFUSED | connect ECONNREFUSED 172.19.0.2:8080
Java Socket:  java.net.ConnectException: Connection refused (connect failed)
Java URL:     java.net.ConnectException: Connection refused
Chromium:     net::ERR_CONNECTION_REFUSED at http://srv:8080/      0.0 s
Firefox:      NS_ERROR_CONNECTION_REFUSED                          0.06 s
WebKit:       Could not connect to srv: Connection refused         0.18 s
```

curl 8.14.1 words the last line `Could not connect to server` (same exit 7):

```
curl: (7) Failed to connect to 127.0.0.1 port 9999 after 0 ms: Could not connect to server
```

Exact pipeline, rerun later against the same stopped port:

```
$ curl -sv http://srv:8080/ 2>&1 | grep -i failed
* connect to 172.19.0.2 port 8080 failed: Connection refused
* Failed to connect to srv port 8080 after 0 ms: Couldn't connect to server
```

tcpdump on the client, one curl (`tcpdump -nn -i eth0 -c 2 "tcp port 8080"`):

```
14:53:21.175476 IP 172.19.0.3.58136 > 172.19.0.2.8080: Flags [S], seq 1055520990, win 64240, ...
14:53:21.175572 IP 172.19.0.2.8080 > 172.19.0.3.58136: Flags [R.], seq 0, ack 1055520991, win 0, length 0
```

The reset came back 96 µs after the SYN.

The same library calls the probe engine uses, against a refused port:

```
asyncio.open_connection:  ConnectionRefusedError [Errno 111] Connect call failed ('172.19.0.2', 9999)
httpx 0.28.1 get:         ConnectError All connection attempts failed
httpx 0.28.1, unused IP 172.19.0.250:8080:  ConnectError All connection attempts failed
```

Python `socket.create_connection` to a refused port, uncaught, last traceback line:

```
ConnectionRefusedError: [Errno 111] Connection refused
```

Headless Chromium's error page (`chrome-error://chromewebdata/`) rendered blank, so its visible text was not captured.

## 2. Bound to 127.0.0.1 inside srv

```
$ ss -ltn "sport = :8080"
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      5          127.0.0.1:8080      0.0.0.0:*
```

From inside `srv`: `b'ok\n'`. From `cli`: `* connect to 172.19.0.2 port 8080 failed: Connection refused`.

Bound to `0.0.0.0`:

```
$ ss -ltnp "sport = :8080"
LISTEN 0      5            0.0.0.0:8080      0.0.0.0:*    users:(("python3",pid=365,fd=3))
```

From `cli`: `ok`.

From `cli`, `curl http://localhost:8080/` (the client's own loopback, nothing listening there):

```
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server
```

## 3. localhost, 127.0.0.1 and ::1

`node:22-slim` container. Its `/etc/hosts` maps `localhost` to both `127.0.0.1` and `::1`; so do `srv` and `cli`:

```
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
```
 Its only IPv6 address is loopback (`/proc/net/if_inet6` lists `lo` only).

```
dns.lookup("localhost", {all:true}):                    [::1, 127.0.0.1]
dns.lookup("localhost", {all:true, hints:ADDRCONFIG}):  [127.0.0.1, 127.0.0.1]
```

Node HTTP server on one address, Node 22 `fetch` to each URL:

```
listen 127.0.0.1 -> fetch http://localhost:8080/: 200
listen 127.0.0.1 -> fetch http://127.0.0.1:8080/: 200
listen 127.0.0.1 -> fetch http://[::1]:8080/: ECONNREFUSED connect ECONNREFUSED ::1:8080
listen ::1 -> fetch http://localhost:8080/: ECONNREFUSED connect ECONNREFUSED 127.0.0.1:8080
listen ::1 -> fetch http://127.0.0.1:8080/: ECONNREFUSED connect ECONNREFUSED 127.0.0.1:8080
listen ::1 -> fetch http://[::1]:8080/: 200
```

Server on `::1`, Node `http.get("http://localhost:8080/")`: `ECONNREFUSED connect ECONNREFUSED 127.0.0.1:8080`. Same result for `fetch` and `http.get` with `--dns-result-order=ipv6first` and with `--no-network-family-autoselection`.

Python server on `::1` in `srv` (`ss` shows `[::1]:8080`), curl 8.14.1 in the same container:

```
-- http://localhost:8080/
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
< HTTP/1.0 200 OK
-- http://127.0.0.1:8080/
*   Trying 127.0.0.1:8080...
* connect to 127.0.0.1 port 8080 from 127.0.0.1 port 38930 failed: Connection refused
```

Same container, same server: a Node 22.24.0 server on `::1`, with curl 7.88.1 installed in the `node:22-slim` container and run from the server's process (async `exec`):

```
node fetch localhost: connect ECONNREFUSED 127.0.0.1:8080
*   Trying 127.0.0.1:8080...
* connect to 127.0.0.1 port 8080 failed: Connection refused
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080 (#0)
< HTTP/1.1 200 OK
```

## 4. Docker published ports, from the Mac host

curl 8.7.1 on macOS to `http://localhost:18080/`.

```
== not published, app bound 0.0.0.0          (docker port: empty)
curl: (7) Failed to connect to localhost port 18080 after 2 ms: Couldn't connect to server
* connect to ::1 port 18080 from ::1 port 53595 failed: Connection refused
* connect to 127.0.0.1 port 18080 from 127.0.0.1 port 53596 failed: Connection refused

== published 18080:8080, app bound 127.0.0.1  (docker port: 8080/tcp -> 0.0.0.0:18080)
curl: (52) Empty reply from server
* Connected to localhost (::1) port 18080
* Empty reply from server

== published 18080:8080, app bound 0.0.0.0    (container started again with -p 18080:8080)
ok
```

Browsers (Playwright container) to `http://host.docker.internal:18080/`, published, app bound to `127.0.0.1`:

```
chromium 131.0.6778.33  net::ERR_EMPTY_RESPONSE        0.01 s
firefox 132.0           NS_ERROR_NET_RESET             0.07 s
webkit 18.2             Connection terminated unexpectedly   0.11 s
```

## 5. Firewall on srv, app listening on 0.0.0.0:8080

Each case: `iptables -A INPUT -p tcp --dport 8080 <rule>` on `srv`, then on `cli` `tcpdump -nn -i eth0 -c 2 "host srv and (tcp port 8080 or icmp)"` in the background, `curl -sS -m 20 http://srv:8080/` and `nc -vz -w 20 srv 8080`.

```
== -A INPUT -p tcp -m tcp --dport 8080 -j REJECT --reject-with icmp-port-unreachable
curl: (7) Failed to connect to srv port 8080 after 1 ms: Couldn't connect to server
nc: connect to srv (172.19.0.2) port 8080 (tcp) failed: Connection refused
14:55:53.137984 IP 172.19.0.3.55386 > 172.19.0.2.8080: Flags [S], ...
14:55:53.138145 IP 172.19.0.2 > 172.19.0.3: ICMP 172.19.0.2 tcp port 8080 unreachable, length 68

== -A INPUT -p tcp -m tcp --dport 8080 -j REJECT --reject-with tcp-reset
curl: (7) Failed to connect to srv port 8080 after 1 ms: Couldn't connect to server
nc: connect to srv (172.19.0.2) port 8080 (tcp) failed: Connection refused
14:55:55.496686 IP 172.19.0.3.55408 > 172.19.0.2.8080: Flags [S], ...
14:55:55.496742 IP 172.19.0.2.8080 > 172.19.0.3.55408: Flags [R.], seq 0, ack 43672078, win 0, length 0

== -A INPUT -p tcp -m tcp --dport 8080 -j DROP
14:55:57.843882 IP 172.19.0.3.36486 > 172.19.0.2.8080: Flags [S], ...
14:55:58.895099 IP 172.19.0.3.36486 > 172.19.0.2.8080: Flags [S], ...   (retransmitted, no answer)
curl: (28) Connection timed out after 20004 milliseconds      (curl -m 20)
nc: connect to srv (172.19.0.2) port 8080 (tcp) timed out: Operation now in progress   (nc -w 20)
```

Browsers (Playwright, navigation limit 150 s) to the dropped port:

```
chromium 131.0.6778.33  net::ERR_CONNECTION_TIMED_OUT at http://srv:8080/   133.79 s
firefox 132.0           NS_ERROR_NET_TIMEOUT                                 90.56 s
webkit 18.2             Could not connect to srv: Connection timed out       133.43 s
```

`iptables -S INPUT` on `srv` with the DROP rule in place:

```
-P INPUT ACCEPT
-A INPUT -p tcp -m tcp --dport 8080 -j DROP
```

iptables also printed `# Warning: iptables-legacy tables present, use iptables-legacy to see them` on stderr.

With the default REJECT rule in place (rerun):

```
-P INPUT ACCEPT
-A INPUT -p tcp -m tcp --dport 8080 -j REJECT --reject-with icmp-port-unreachable
nc: connect to srv (172.19.0.2) port 8080 (tcp) failed: Connection refused
```

## 6. Other connect failures, for contrast

```
unknown host:   curl: (6) Could not resolve host: no-such-host.invalid
                nc: getaddrinfo for host "no-such-host.invalid" port 8080: Name or service not known
                ssh: Could not resolve hostname no-such-host.invalid: Name or service not known
unused IP on the subnet (172.19.0.250):
                curl: (7) Failed to connect to 172.19.0.250 port 8080 after 3084 ms: Couldn't connect to server
                nc: connect to 172.19.0.250 port 8080 (tcp) failed: No route to host
```

## 7. SSH

```
sshd not running:              ssh: connect to host srv port 22: Connection refused     (exit 255)
sshd on 2222 only, ssh to 22:  ssh: connect to host srv port 22: Connection refused     (exit 255)
ssh -p 2222:                   lab@srv: Permission denied (publickey,password).          (reached sshd)
2222 behind DROP, ConnectTimeout=5:
                               ssh: connect to host srv port 2222: Connection timed out (exit 255)
```

`ss -ltn` with sshd on 2222: `0.0.0.0:2222` and `[::]:2222`, nothing on 22.

## 8. Not run

- Windows and macOS clients other than curl on the Mac host. The `Connection refused: connect` form of the Java message was not produced here; JDK 21 on Linux printed the two lines in section 1.
- Docker Engine on Linux (published port with the app bound to `127.0.0.1`); only Docker Desktop's port forwarding was tested.
- Cloud firewalls and security groups, `ufw`, `firewalld`, and `nft` rules written directly.
- `systemctl` and service managers: the server and sshd were started by hand.
- Browser proxy, VPN and antivirus settings on the visitor's side.
- Kubernetes Services and ingress.
- Visible text of Chromium's error page (rendered blank in headless mode).
