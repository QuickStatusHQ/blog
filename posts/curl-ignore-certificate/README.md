---
title: "curl -k ignores the certificate, and hides what broke"
seo_title: "curl ignore certificate: use -k, and what it skips"
description: "Add -k and curl skips the certificate check. We tried it on 10 faults: it got past 5 certificate errors and none of the 5 connection errors."
section: Troubleshooting
cover:
  label: "curl -k"
  chain:
    steps:
      - { text: "curl", state: ok }
      - { text: "cert", state: skip }
      - { text: "server", state: ok }
next:
  - slug: ssl-handshake-failed
    when: "It still fails with -k"
  - slug: connection-refused
    when: "curl says it could not connect"
  - slug: a-200-that-is-still-down
    when: "curl says 200, users see errors"
date: "2026-12-22"
validated: "2026-12-22"
# Target keyword: curl ignore certificate (secondary: curl ignore ssl, curl insecure, curl skip ssl verification).
# Page one on 2026-12-22: Server Fault, Warp, ReqBin, Scrapfly, Stack Overflow, a PHP gist, catonmat, Unix & Linux SE, Unix Tutorial, a video. Most snippets stop at -k; none shows which failures -k does not get past or what it hides.
---

To make curl ignore the certificate, add `-k`, or its long form `--insecure`. The connection is still encrypted, but curl no longer checks who is on the other end, so in a script or a health check it hides a fault you would want to know about.

We ran curl 8.24 and 7.88, both built with OpenSSL, against 10 faults on a test network, first trusting our own test CA and then with `-k`. Both versions gave the same exit codes.

```
curl -k https://example.com/
```

## 1. Compare the request with and without -k

Run it without `-k` first. This prints the HTTP status, or the error with curl's exit code in brackets:

```
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/
```

If the code is 60, add `-k` and run it again. Leave out tokens and passwords, for the reason in step 3. In our test `-k` got past all five faults that gave exit code 60, and changed nothing for 35, 7 and 6:

| Fault | Certificate check on | Check off |
| --- | --- | --- |
| Certificate expired | `(60) ... certificate has expired` | HTTP 200 |
| Certificate not valid yet | `(60) ... certificate is not yet valid` | HTTP 200 |
| Self-signed certificate | `(60) ... self-signed certificate` | HTTP 200 |
| Certificate is for another name | `(60) ... no alternative certificate subject name matches` | HTTP 200 |
| Intermediate certificate missing | `(60) ... unable to get local issuer certificate` | HTTP 200 |
| Server offers only TLS 1.0 | `(35) ... tlsv1 alert protocol version` in 8.24, `legacy sigalg disallowed or unsupported` in 7.88 | Same error |
| Port speaks plain HTTP | `(35) ... wrong version number` | Same error |
| Server rejects that hostname | `(35) ... tlsv1 unrecognized name` | Same error |
| Nothing listens on the port | `(7) Failed to connect` | Same error |
| Hostname does not resolve | `(6) Could not resolve host` | Same error |

If `-k` gives you a status, the certificate is the problem, and step 2 has the fix. If the error stays, stop here: read [SSL handshake failed](/blog/ssl-handshake-failed/) for exit code 35, or [Connection refused](/blog/connection-refused/) for 7.

If you use `-s` to silence curl, keep the `-S`. With `-s` alone, an expired certificate printed nothing, and only the exit code showed the failure.

## 2. Fix the cause instead

Each exit 60 message has a fix that keeps the check on.

**Self-signed certificate.** Copy the certificate file from the server itself and trust only that one:

```
curl --cacert server.pem https://app.test/
```

In our test this returned 200 for the self-signed server and still refused a different one.

**A private or company CA.** The message is `unable to get local issuer certificate`, the same as for a missing intermediate. Pass the root certificate with `--cacert`, or set it once for a shell:

```
export CURL_CA_BUNDLE=/path/to/company-root.pem
```

To trust it for the whole machine on Debian, copy it in with a `.crt` extension and rebuild the store, as root:

```
cp company-root.pem /usr/local/share/ca-certificates/company-root.crt
update-ca-certificates
```

After that, plain `curl` returned 200 for our private CA and still refused an expired certificate it had signed.

**Certificate is for another name.** Calling our server by its IP address gave this error. Keep the real name and tell curl where to connect:

```
curl --resolve app.test:443:203.0.113.10 https://app.test/
```

With a private CA, add `--cacert` as above. Our test did.

**Intermediate certificate missing.** Fix this on the server, which should send its own certificate followed by the intermediate. To see what it sends now:

```
echo | openssl s_client -connect app.test:443 -servername app.test 2>/dev/null | grep ' s:'
```

Our certificates have one intermediate, so the correct server printed two lines. The broken one printed only its own.

**Certificate expired.** Renew it, then reload the server. We replaced the expired file under a running nginx and curl still got `certificate has expired`. After a reload it returned 200:

```
nginx -t && nginx -s reload
```

**Certificate not valid yet.** Compare the certificate's start date (step 4) with `date -u` on the machine running curl. If the start date has passed, that machine's clock is behind: a valid certificate gave this same error when we set curl's clock back three weeks. If the start date is in the future, the server needs a certificate that is valid today.

## 3. Know what -k gives away

**Your token goes to whoever answers.** We put a server with a self-signed certificate at the address of the real one and sent it a request with a bearer token. Without `-k`, curl exited with 60 and the server logged no request. With `-k`, the token and the session cookie were in the wrong server's log:

```
"GET / HTTP/1.1" auth="Bearer lab-token-2" cookie="session=lab"
```

**It covers redirects too.** With `-L`, `-k` also accepted an expired certificate on the server it was redirected to.

**It can be on without you typing it.** A line that says `insecure` in `~/.curlrc` has the same effect as typing `-k`. Put `-q` first (`curl -q ...`) to ignore that file, or add `--no-insecure` to check the certificate for one request.

If you have to use `-k`, pin the server's public key, and curl still refuses a server whose key does not match. Make the hash from the certificate file on the server, not from what the network sends you:

```
openssl x509 -in server.pem -pubkey -noout | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary | openssl base64
curl -k --pinnedpubkey "sha256//<base64 hash>" https://app.test/
```

The right server returned 200. The wrong one failed with exit code 90, `public key does not match pinned public key`.

## 4. Read the certificate while ignoring it

`-k` is useful for looking at a broken certificate. This prints the dates and names the server sent:

```
curl -sSk -o /dev/null -w '%{certs}' https://app.test/ | grep -E '^(Subject|Issuer|Start date|Expire date):'
```

For our expired server it began:

```
Subject:CN = app.test
Issuer:CN = Lab Intermediate
Start date:Sep  1 00:00:00 2026 GMT
Expire date:Nov 30 00:00:00 2026 GMT
```

Do not use `%{ssl_verify_result}` for this. With `-k`, both of our curl versions returned 20 for the expired server, for the wrong name, and for a server whose certificate was fine. For a public site, the [SSL checker](/tools/ssl-checker/) shows the same details in a browser.

## 5. Take -k out of health checks

We gave two containers the same expired certificate and a different Docker health check command:

| Health check | Docker's status |
| --- | --- |
| `curl -fsSk https://app.test/` | `healthy` |
| `curl -fsS --cacert ca.pem https://app.test/` | `unhealthy`, `certificate has expired` |

To find the common forms in scripts and Dockerfiles:

```
grep -rnE 'curl.*[ "](-[a-zA-Z]*k[a-zA-Z]*|--insecure)([ "]|$)' .
```

It matches `-k`, `-fsSk`, `-kL`, `--insecure` and the `["curl", "-k", ...]` form in a Dockerfile. It does not see a command split over several lines.

If a request works only with `-k`, the certificate is what broke. Fix that, then run the same request with the check on.

## Watch the certificate from outside

A command you run by hand checks the certificate once; a check that runs on a schedule catches the next renewal that fails.

In QuickStatus.dev, click **Add check**, choose **Website or API**, and enter the `https://` URL. Under **HTTPS**, **Verify the certificate** is on by default, so an invalid or expired certificate fails the check. **Warn before the certificate expires** is set to 14 days, and sends an alert without counting against uptime. The check connects from the public internet, so it cannot reach a server that only answers on your private network.

If an expired certificate brought you here, set the warning before the next one is due. [Start with 10 free checks](/pricing/).
