---
title: "SSL handshake failed: the alert name says why"
seo_title: "SSL handshake failed: causes and the exact errors"
description: "Run one openssl command and read the alert: protocol version, handshake failure, unrecognized name. We broke TLS 10 ways and recorded curl, openssl and Python."
section: Troubleshooting
cover:
  label: "TLS"
  chain:
    steps:
      - { text: "TCP", state: ok }
      - { text: "hello", state: ok }
      - { text: "handshake", state: fail }
      - { text: "HTTP", state: skip }
next:
  - slug: curl-ignore-certificate
    when: "I want curl to skip the certificate"
  - slug: why-we-ping-from-different-regions
    when: "It fails only from some places"
  - slug: site-cant-provide-a-secure-connection
    when: "Chrome says it can't provide a secure connection"
date: "2026-12-18"
validated: "2026-12-18"
# Target keyword: ssl handshake failed (secondary: ssl handshake failed meaning, ssl certificate expired, tls certificate expired, ssl connection could not be established).
# Page one on 2026-12-18: HubSpot, Let's Encrypt community, Elastic, Apigee, DZone, SiteGround, TheSSLStore, Sectigo, Kinsta. Cause lists; none shows the error text each cause produces.
---

An SSL handshake fails when the client and the server cannot agree on how to encrypt the connection, or when one of them refuses what the other sent. The error names the reason, usually as a TLS alert: `protocol version`, `handshake failure`, `unrecognized name`, or `certificate required`. Reproduce it with one command, read the alert, and you know which side to fix.

We broke a TLS server 10 ways with OpenSSL 3.3 and nginx, then connected with curl 8.14, `openssl s_client`, and Python 3.12, and recorded what each one said.

## 1. Reproduce it with openssl

```
openssl s_client -connect example.com:443 -servername example.com -brief </dev/null
```

`-servername` sends the hostname, as a browser does. Without it, some servers refuse the connection, which is one of the causes below. curl shows the same error more briefly:

```
curl -sv https://example.com/ -o /dev/null
```

## 2. Match the error to the cause

| Cause | curl | openssl alert |
| --- | --- | --- |
| No TLS version in common (server allows only 1.3 and the client at most 1.2, or the server allows only 1.0) | `(35) ... tlsv1 alert protocol version` | `alert number 70` |
| No cipher in common | `(35) ... ssl/tls alert handshake failure` | `alert number 40` |
| Server does not host that name, or no name was sent | `(35) ... tlsv1 unrecognized name` | `alert number 112` |
| Server requires a client certificate | `(56) ... tlsv13 alert certificate required` | `alert number 116` |
| The port speaks plain HTTP, not TLS | `(35) ... wrong version number` | `wrong version number` |

Python's `ssl` module reported the same names in capitals: `TLSV1_ALERT_PROTOCOL_VERSION`, `SSLV3_ALERT_HANDSHAKE_FAILURE`, `TLSV13_ALERT_CERTIFICATE_REQUIRED`, `WRONG_VERSION_NUMBER`.

Client defaults differ. The server that offered only one old cipher worked with curl and `openssl s_client` at their defaults, and failed in Python with `handshake failure`. curl failed the same way once we limited it to a modern cipher. "It works with curl" does not prove another client can connect.

## 3. Certificate errors are a different message

A bad certificate usually does not show up as a handshake alert. The client finishes the handshake, checks the certificate, and stops with a verification error:

| Certificate problem | curl (exit 60) | Python |
| --- | --- | --- |
| Expired | `certificate has expired` | `CERTIFICATE_VERIFY_FAILED ... certificate has expired` |
| Intermediate certificate missing | `unable to get local issuer certificate` | `... unable to get local issuer certificate` |
| Self-signed | `self-signed certificate` | `... self-signed certificate` |
| Name does not match | `no alternative certificate subject name matches target hostname` | `Hostname mismatch, certificate is not valid for ...` |

Apps and browsers often show all of these as a generic "SSL error" or "handshake failed", so run the command above to see which one it is.

## 4. Fix the side the alert points at

**Protocol version.** Allow TLS 1.2 and 1.3 on the server. In nginx that is `ssl_protocols TLSv1.2 TLSv1.3;`. If the server is fine and the client is old, the client needs updating: a server that offers only TLS 1.0 was refused by every modern client in our test.

**Handshake failure.** Remove hand-picked cipher lists from the server and use the defaults of a current TLS library. Old lists copied from a guide years ago are the usual cause.

**Unrecognized name.** The client must send the hostname the server has a certificate for. Connecting by IP address sends no name. When testing a server by IP, keep the name and point it at the IP:

```
curl --resolve example.com:443:203.0.113.10 https://example.com/
```

On the server, make sure a `server` block with the certificate exists for every name that points at it.

**Certificate required.** The server is set up for mutual TLS. Send a client certificate (`--cert` and `--key` in curl), or turn the requirement off if it was never meant to apply to this client.

**Wrong version number.** Something on that port answers in plain HTTP. Check the port, and check that a proxy in front is not forwarding HTTPS traffic to an HTTP-only listener.

**Missing intermediate.** Serve the full chain: your certificate followed by the intermediate. With Let's Encrypt that is `fullchain.pem`, not `cert.pem`. Browsers sometimes fill the gap themselves, which is why it can work in one browser and fail in curl, an app, or an API client.

**Expired.** Renew the certificate, then confirm the new expiry date is what the server actually serves:

```
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -enddate
```

Also check the client's clock. A wrong date makes a valid certificate look expired or not yet valid.

Do not expect the server's log to help. In our test, nginx rejected handshakes for names it does not host and logged nothing at its default error level. The client's error is where the reason is.

A failed handshake has a name. Run one `openssl s_client` command, read the alert, and fix the side it points at.

## Leave a check on the certificate

The fix is done once. Expiry comes back every few months, and a missing intermediate can come back with the next renewal.

In QuickStatus.dev, a **Website or API** check on an `https://` URL verifies the certificate on every run. **Verify the certificate** is on by default, so an expired, untrusted, or mismatched certificate marks the check down. Under **HTTPS**, **Warn before the certificate expires** sends one alert at each step, 14 days before expiry by default, or 7 or 30. The warning does not count against uptime.

An expired certificate takes a whole site down at once, and the warning costs nothing. [Start with 10 free checks](/pricing/).
