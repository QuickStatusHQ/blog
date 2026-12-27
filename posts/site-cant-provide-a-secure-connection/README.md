---
title: "Can't provide a secure connection? Read the next line"
seo_title: "This site can't provide a secure connection: how to fix it"
description: "Chrome shows this when it can't set up HTTPS with a site. The line under the heading tells you whether to check the port or the TLS versions and ciphers."
section: Troubleshooting
cover:
  label: "ERR_SSL"
  chain:
    steps:
      - { text: "browser", state: ok }
      - { text: "TLS", state: fail }
      - { text: "page", state: skip }
next:
  - slug: ssl-handshake-failed
    when: "curl or an API client fails too"
  - slug: connection-refused
    when: "Chrome says refused to connect"
  - slug: why-we-ping-from-different-regions
    when: "It fails only from some places"
date: "2026-12-21"
validated: "2026-12-21"
# Target keyword: this site can't provide a secure connection (secondary: err ssl protocol, err_ssl_protocol_error).
# Page one on 2026-12-21: Microsoft Q&A, Reddit, YouTube, Gridinsoft, Google Chrome forum, doxx.net, Squarespace forum, Hostinger, Super User; for err_ssl_protocol_error also Cloudflare docs, Pulsetic, IONOS, DigitalOcean. Visitor checklists (cache, QUIC, clock); none maps the line under the heading to the server fault that caused it.
---

Chrome shows "This site can't provide a secure connection" when it could not set up HTTPS with the server, and the line under the heading tells you where to look. In our tests, "sent an invalid response" (`ERR_SSL_PROTOCOL_ERROR`) came from a port that did not answer in TLS at all, and "uses an unsupported protocol" (`ERR_SSL_VERSION_OR_CIPHER_MISMATCH`) came from a server that offered only TLS versions or ciphers the browser would not use.

We broke HTTPS 18 ways, using nginx 1.27, OpenSSL, a raw-socket server and a local dev server. We opened each one in headless Chromium 159, the open-source browser Chrome is built from, and recorded the error page and code. We repeated the main cases in Firefox 161, curl 8.24 and `openssl s_client`.

## 1. Read the line under the heading

In our test, two kinds of fault shared this heading. These are the lines we got:

| Line under the heading | Code | What the server did in our test | Go to |
| --- | --- | --- | --- |
| `<host> sent an invalid response.` | `ERR_SSL_PROTOCOL_ERROR` | Answered with something that is not TLS: plain HTTP from nginx `listen 443;` without `ssl`, plain HTTP from a dev server opened as `https://localhost:4200`, or an SSH banner | Step 3 |
| `<host> uses an unsupported protocol.` | `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` | Allowed only TLS 1.0 or only TLS 1.1, or offered only ciphers Chromium lacks. We tried CAMELLIA and ARIA in OpenSSL, and CAMELLIA in nginx's `ssl_ciphers` | Step 4 |

Opening Details on the second page adds one sentence: `The client and server don't support a common SSL protocol version or cipher suite.` It does not say which of the two.

An old cipher was not enough to cause it. An OpenSSL server whose only TLS 1.2 cipher was `AES128-SHA` loaded normally in Chromium 159.

Firefox 161 used other words. For plain HTTP, its page said "Secure Connection Failed" and `SSL_ERROR_RX_RECORD_TOO_LONG`: "SSL received a record that exceeded the maximum permissible length." For the other cases we recorded its error codes: `PR_END_OF_FILE_ERROR` for the SSH banner, `SSL_ERROR_PROTOCOL_VERSION_ALERT` for TLS 1.0, and `SSL_ERROR_NO_CYPHER_OVERLAP` for CAMELLIA.

Other faults gave Chromium a different page. If yours is one of these, the fix is somewhere else:

| Heading and line | Code | What the server did |
| --- | --- | --- |
| This site can't be reached | `ERR_SSL_UNRECOGNIZED_NAME_ALERT` | Did not host that name. Ours was nginx with `ssl_reject_handshake on` for unknown names |
| Access to `<host>` was denied | `ERR_BAD_SSL_CLIENT_AUTH_CERT` | Required a client certificate (OpenSSL, TLS 1.3) |
| `<host>` unexpectedly closed the connection | `ERR_CONNECTION_CLOSED` | Read the browser's first TLS message and closed the connection |
| The connection was reset | `ERR_CONNECTION_RESET` | Read the first TLS message and reset the connection |
| `<host>` took too long to respond | `ERR_TIMED_OUT` | Accepted the connection and never answered. Chromium gave up after 30 seconds |
| Your connection is not private | `ERR_CERT_DATE_INVALID`, `ERR_CERT_AUTHORITY_INVALID`, `ERR_CERT_COMMON_NAME_INVALID` | Served an expired, self-signed or wrong-name certificate. See [SSL handshake failed](/blog/ssl-handshake-failed/) |
| `<host>` refused to connect | `ERR_CONNECTION_REFUSED` | Nothing listened on the port. See [Connection refused](/blog/connection-refused/) |

nginx with `ssl_verify_client on` did not fail the handshake at all. It answered `400 Bad Request` with `No required SSL certificate was sent`.

## 2. Try it with curl

Run the request from a terminal on the same computer:

```
curl -sS https://example.com/ -o /dev/null
```

curl 8.24, built with OpenSSL 3.5, named the same faults in its own words. Other builds may word the start differently; the end of each line is the part to match:

| Chromium | curl |
| --- | --- |
| `ERR_SSL_PROTOCOL_ERROR` | `curl: (35) TLS connect error: error:0A00010B:SSL routines::wrong version number` |
| `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`, TLS 1.0 only | `curl: (35) TLS connect error: error:0A00042E:SSL routines::tlsv1 alert protocol version` |
| `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`, cipher | `curl: (35) TLS connect error: error:0A000410:SSL routines::ssl/tls alert handshake failure` |

curl is a different TLS client from Chrome, so a success in curl does not prove the browser can connect. Next, repeat the request and open the site in a browser from a machine on another network. The [SSL checker](/tools/ssl-checker/) runs the handshake from outside your network too. If it fails from some places and not others, read [why we ping from different regions](/blog/why-we-ping-from-different-regions/). Our lab compared clients on one network; we did not reproduce a failure that depends on the network.

If the site fails only on one computer, look at that computer first: antivirus or a company proxy that inspects HTTPS, a VPN, or a browser extension. We did not reproduce those.

If you do not run the site, stop here. Send its owner the URL, the code from the error page, and what curl printed. Steps 3 and 4 are for whoever runs the server.

## 3. Fix "sent an invalid response"

Find out what answers on that port. Request it over plain `http://`, with the port the browser used:

```
curl -sS -i http://example.com:443/
```

| curl printed | What answered in our test |
| --- | --- |
| `HTTP/1.1 200 OK` | A web server speaking plain HTTP on the HTTPS port. Fix the listener below |
| `curl: (1) Received HTTP/0.9 when not allowed` | Our SSH-banner server produced this. Find which service owns the port |
| `HTTP/1.1 400 Bad Request` with `The plain HTTP request was sent to HTTPS port` | Our working nginx HTTPS listener answered this. If the browser still fails, check that the browser and curl reach the same server; a proxy in front is one possibility we did not test |

If the port is nginx serving plain HTTP, its access log shows the browser's TLS greeting as a garbled request with status 400:

```
grep -F '\x16\x03' /var/log/nginx/access.log
```

```
"\x16\x03\x01\x06\x18\x01\x00\x06\x14\x03\x03+\xEDbo\xF1\x1A\x9C5…" 400 157 "-" "-"
```

We cut the request bytes short here. That line was the only trace. With nginx's default settings, the error log had nothing.

Then fix the listener:

- **nginx.** Add `ssl` to the `listen` line, with a certificate and key:

  ```
  listen 443 ssl;
  ssl_certificate     <path>/fullchain.pem;
  ssl_certificate_key <path>/privkey.pem;
  ```

  The file names are the usual Let's Encrypt ones; our lab used its own certificate. We changed `listen 8001;` to `listen 8001 ssl;`, restarted nginx, and Chromium loaded the page with a 200.
- **A dev server on localhost.** Open it with `http://`. In our test `http://localhost:4200/` loaded from the same server that failed over `https://`. If you need HTTPS locally, turn on the dev server's own HTTPS option; we did not test those.
- **A proxy or load balancer in front.** Check every hop. A listener that passes port 443 straight through to an HTTP-only port sends the browser plain HTTP in the same way. We tested direct connections only.

After the change, open the original `https://` URL again and repeat the `curl -sS https://...` request from step 2.

## 4. Fix "uses an unsupported protocol"

Ask the server for TLS 1.2:

```
openssl s_client -connect example.com:443 -servername example.com -tls1_2 -brief </dev/null
```

| openssl printed | What it meant in our test |
| --- | --- |
| `CONNECTION ESTABLISHED`, `Protocol version: TLSv1.2` | TLS 1.2 works with OpenSSL's default ciphers |
| `ssl_choose_client_version:unsupported protocol` | The server did not offer TLS 1.2. Ours allowed only TLS 1.0 |
| `ssl/tls alert handshake failure` (alert 40) | TLS 1.2 was allowed, but no cipher matched. Ours offered only CAMELLIA or ARIA |

Run it again with `-tls1_3`. The five servers we tried this on had no TLS 1.3, and all five answered `tlsv1 alert protocol version` (alert 70).

In nginx, allow both current versions and remove a hand-picked cipher list:

```
ssl_protocols TLSv1.2 TLSv1.3;
```

Our failing nginx had `ssl_protocols TLSv1.2;` and `ssl_ciphers CAMELLIA128-SHA:@SECLEVEL=0;`, and Chromium showed `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`. With the `ssl_protocols` line above and no `ssl_ciphers` line, Chromium loaded the page, and `-tls1_2` connected. nginx 1.27 with no `ssl_protocols` line also accepted TLS 1.2 and 1.3. Reload nginx after the change and run the two `openssl` commands again.

The line under the heading tells you where to look. For "sent an invalid response", check what answers on the port; for "uses an unsupported protocol", check which TLS versions and ciphers the server allows.

## Watch the handshake from outside

The error page tells one visitor that HTTPS failed; a check from outside tells you when it starts failing.

In QuickStatus.dev, click **Add check**, choose **Website or API**, and enter the `https://` URL. Every run does the TLS handshake. **Verify the certificate** is on by default, so an expired, self-signed or wrong-name certificate also fails the run. **Mark down after** 3 failed runs in a row is the default. Free checks run every 5 minutes from one region; Pro checks run every minute from up to 5 regions.

A failed handshake fails the run, and the result shows the error from the check's HTTP client. In a local test with httpx 0.28.1, the client the probes use, our faults read `[SSL: WRONG_VERSION_NUMBER] wrong version number` for plain HTTP and `[SSL: TLSV1_ALERT_PROTOCOL_VERSION] tlsv1 alert protocol version` for TLS 1.0.

Three limits apply. The check is one TLS client, not Chrome, so a server that accepts some clients and refuses others can pass the check and still fail an older browser. It cannot see faults on the visitor's side, such as antivirus that inspects HTTPS. And we ran the client library locally for this post, not a production check against these faults.

A listener change or a certificate swap can break HTTPS for every visitor at once. [Start with 10 free checks](/pricing/) and let one try the handshake every few minutes.
