---
title: "Connection refused: the port said no, right away"
seo_title: "ERR_CONNECTION_REFUSED: what it means and how to fix it"
description: "Connection refused means you got an answer right away, and it was no. Check which address you really reached, then whether anything is listening on that port."
section: Troubleshooting
cover:
  label: "refused"
  chain:
    steps:
      - { text: "browser", state: ok }
      - { text: "host", state: ok }
      - { text: ":8080", state: fail }
next:
  - slug: 502-bad-gateway
    when: "nginx says 502 instead"
  - slug: site-cant-provide-a-secure-connection
    when: "It connects, then Chrome says not secure"
  - slug: connection-reset-by-peer
    when: "It connects, then the connection is reset"
date: "2026-12-20"
validated: "2026-12-20"
# Target keyword: err connection refused (secondary: connection refused, connection refused: connect, ssh connection refused, ssh connection refused port 22).
# Page one on 2026-12-20: Pulsetic, a Chrome help forum thread, SiteGround, Hostinger, YouTube, Server Fault, Ask Ubuntu. Visitor checklists (cache, router, DNS); none shows the server-side causes in order with the output each one leaves.
---

`ERR_CONNECTION_REFUSED`, or `Connection refused` in any other client, means the client tried to connect to an address and port and got an immediate no back. Nothing accepted connections on that port, or a firewall rule rejected them. Check which address the client reached, then what should be listening on that port.

We ran a small HTTP server in Docker and broke it one way at a time: stopped, bound to loopback, not published, behind a firewall rule. We recorded what curl, nc, Python 3.12, Node 22, Java 21 and three browser engines (through Playwright) printed, and did the same for OpenSSH with `sshd` stopped.

## 1. Make sure it is refused, not timed out

A refusal is an answer, so it does not wait. In our Docker test the server's reset arrived 96 µs after the client's first packet. These are the errors each client printed for a port with nothing listening. The browser rows are the navigation errors Playwright reported:

| Client | What it printed |
| --- | --- |
| Chromium 131 | `ERR_CONNECTION_REFUSED` |
| Firefox 132 | `NS_ERROR_CONNECTION_REFUSED` |
| WebKit 18.2 (Safari's engine) | `Could not connect to <host>: Connection refused` |
| curl 7.88 | `curl: (7) Failed to connect to <host> port 8080 after 1 ms: Couldn't connect to server` (curl 8.14: `Could not connect`) |
| nc | `connect to <host> port 8080 (tcp) failed: Connection refused` |
| Python 3.12 | `ConnectionRefusedError: [Errno 111] Connection refused` |
| Node 22 | `TypeError: fetch failed`, cause `ECONNREFUSED` |
| Java 21 on Linux | `java.net.ConnectException: Connection refused` |
| OpenSSH | `ssh: connect to host <host> port 22: Connection refused` |

curl's last line does not say "refused", and exit code 7 also covered an unused IP address in our test (after 3,084 ms instead of 1 ms). Run it with `-v` to see the reason:

```
curl -sv http://<host>:8080/ 2>&1 | grep -i failed
```

```
* connect to 172.19.0.2 port 8080 failed: Connection refused
* Failed to connect to srv port 8080 after 0 ms: Couldn't connect to server
```

The first line also shows the address the client actually tried, here `172.19.0.2`. Make sure it is the server you mean before you look at that server.

We ran Java on Linux only. It printed the messages above, not the `Connection refused: connect` form.

If you see something else, these are the conditions that produced it in our test:

| Message | What we did to get it | Where to look |
| --- | --- | --- |
| Chromium `ERR_CONNECTION_TIMED_OUT`, Firefox `NS_ERROR_NET_TIMEOUT`, curl `(28)`, ssh `Connection timed out` | A firewall rule dropped packets to a listening port. Chromium gave up after 134 s, Firefox after 91 s | Step 5 |
| nc `No route to host` | Connected to an unused IP on the same network | The IP address |
| curl `(6) Could not resolve host` | Used a name with no DNS record | The DNS record |
| Chromium `ERR_EMPTY_RESPONSE`, curl `(52) Empty reply from server` | Published a Docker port while the app listened on `127.0.0.1` | Step 4 |

If a proxy accepted the browser's connection and the app behind it refused, the browser gets a status code instead. In our earlier tests nginx answered [502 Bad Gateway](/blog/502-bad-gateway/) and logged `connect() failed (111: Connection refused)`, and Envoy answered [503](/blog/503-service-unavailable/). In that case, run the steps below from the proxy host, against the address in its config.

Test from outside your own network too. The [port checker](/tools/port-checker/) tries the port from 16 locations; by its own description, a refused port shows as closed and no answer within 3.5 s as filtered. If the same address and port are open from outside and refused for you, the refusal depends on where you connect from: a firewall rule that rejects your address, or a proxy, VPN or local firewall on your side. We did not test those.

## 2. See what is listening on the server

Run this where the app runs: on the server, or inside the container for a Docker app. Use the port the app listens on (8080 here), not a published host port:

```
ss -ltnp "sport = :8080"
```

```
State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess
LISTEN 0      5            0.0.0.0:8080      0.0.0.0:*    users:(("python3",pid=365,fd=3))
```

Read the `Local Address` column:

- **No line at all.** Nothing listens on that port. The process is stopped, crashed, or configured for another port. Start it or use the port it listens on, and read its log for why it stopped.
- **`127.0.0.1:8080`.** The app listens on loopback only. A request from the same machine returned `ok`, and the same port from the next container was refused. Bind to `0.0.0.0`, or to the server's own address, in the app's config.
- **`[::1]:8080`.** IPv6 loopback only. Requests to `127.0.0.1` are refused. See step 3.
- **`0.0.0.0:8080`.** The app listens on every IPv4 address. Go to step 4 or step 5.

For SSH, both a stopped `sshd` and an `sshd` moved to port 2222 gave the same `ssh: connect to host <host> port 22: Connection refused`. With `ssh -p 2222 <user>@<host>`, the client got `Permission denied (publickey,password)` instead. That is an authentication error: the connection problem is solved.

## 3. Check which localhost you mean

In each container we used, `/etc/hosts` mapped `localhost` to two addresses: `127.0.0.1` and `::1`. A server bound to one of them refuses the other. With a Node 22 server on one address, Node 22's `fetch` got:

| Server listens on | `localhost` | `127.0.0.1` | `[::1]` |
| --- | --- | --- | --- |
| `127.0.0.1` | 200 | 200 | refused |
| `::1` | refused (it tried `127.0.0.1`) | refused | 200 |

curl handled the same `::1` server in the same container differently:

```
*   Trying 127.0.0.1:8080...
* connect to 127.0.0.1 port 8080 failed: Connection refused
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080 (#0)
< HTTP/1.1 200 OK
```

curl tried the second address. Node stopped at `connect ECONNREFUSED 127.0.0.1:8080`, also with `--dns-result-order=ipv6first`. In that container the only IPv6 address was loopback, and a lookup with the `ADDRCONFIG` hint returned `127.0.0.1` alone. If curl works and your app is refused on the same machine, compare the address in the app's error with the one in `ss`, and use the same literal address in the server's bind and the client's URL.

Inside a container, `localhost` is that container. From the client container, `curl http://localhost:8080/` was refused while the server container was up. Use the other container's service name and its container port.

## 4. In Docker, check the published port

```
docker port <container>
```

- **Empty output.** The port is not published. From the Mac host, curl to `localhost:18080` was refused on both `::1` and `127.0.0.1`. We started the container again with `-p 18080:8080`, and the same URL answered. Compose has the `ports:` key for this; we did not test Compose.
- **`8080/tcp -> 0.0.0.0:18080`, but the app inside listens on `127.0.0.1`.** On Docker Desktop this was not a refusal. Docker's forwarder accepted the connection and closed it. curl printed `(52) Empty reply from server`, Chromium `ERR_EMPTY_RESPONSE`, Firefox `NS_ERROR_NET_RESET`, and WebKit `Connection terminated unexpectedly`. Bind the app to `0.0.0.0` inside the container.

With the port published and the app on `0.0.0.0`, `http://localhost:18080/` returned `ok`. We did not test Docker Engine on Linux.

## 5. Check the firewall

We put three iptables rules in front of a server that was listening. Both reject rules gave the same refusal as a closed port; the drop rule gave a timeout:

| iptables rule | What came back | What clients printed |
| --- | --- | --- |
| `-j REJECT` (default) | ICMP `port unreachable` | curl `(7)` after 1 ms, nc `Connection refused` |
| `-j REJECT --reject-with tcp-reset` | TCP reset | curl `(7)` after 1 ms, nc `Connection refused` |
| `-j DROP` | Nothing. The client resent its SYN | curl `(28) Connection timed out`, nc `timed out` |

So if `ss` shows the app listening on `0.0.0.0` and clients are still refused, look for a reject rule:

```
iptables -S INPUT
```

```
-P INPUT ACCEPT
-A INPUT -p tcp -m tcp --dport 8080 -j REJECT --reject-with icmp-port-unreachable
```

To see what comes back, capture on the client while you retry:

```
tcpdump -nn -i eth0 "host <server> and (tcp port 8080 or icmp)"
```

With our reject rules, the reply was `Flags [R.]` or `ICMP ... tcp port 8080 unreachable`. With our drop rule, we saw `Flags [S]` sent twice and no reply. We tested iptables only, not cloud security groups, `ufw` or `firewalld`.

Connection refused means the connect attempt got an answer, and the answer was no. Look at the address the client used, what listens on that port, and the rules in front of it.

## Watch the port from outside

`ss` shows what listens on the port right now. A check from outside tells you when it stops accepting connections again.

In QuickStatus.dev, click **Add check** and choose **TCP port**. Enter the **Hostname** and **Port**, and leave **Expected outcome** at **Connection should succeed**. A refused connection fails the run at once. A dropped one fails it after the **Connection timeout** (5, 10, 15 or 30 seconds). For a web app, a **Website or API** check catches the same refusal and also checks the response. **Mark down after** 3 failed runs in a row (the default) skips a single refused connection during a restart. Free checks run every 5 minutes from one region; Pro checks run every minute.

Two limits apply. Checks only reach public addresses, so a port open only on a private network or `localhost` cannot be checked this way. And on a **Website or API** check, a refused port shows as `All connection attempts failed`, the same text we got for an unused IP address. A **TCP port** check keeps them apart: it records the connect error (`[Errno 111] Connect call failed`) for a refusal and `timeout` for a drop.

If the service behind that port can stop at night, let a check try it every few minutes and email you when it fails. [Start with 10 free checks](/pricing/).
