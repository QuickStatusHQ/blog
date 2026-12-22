# Validation summary

Status
validated

Date: 2026-12-22

Host: Docker Desktop on ARM (aarch64). nginx 1.27.5 (`nginx:1.27`) as the server, reached as `app.test` on one Docker network. Clients: curl 8.24.0 with OpenSSL 3.5.10 (`curlimages/curl`), and curl 7.88.1 from Debian 12 with OpenSSL 3.0.22 (`debian:12`, emulated amd64) for section 1 and OpenSSL 3.0.16 (`nginx:1.27`, arm64) for the rest. Certificates made with OpenSSL 3.5.10.

## What was checked

A lab root signed an intermediate, which signed the server certificates. nginx served one fault per port. Every port was requested with the lab root passed in `--cacert`, then with `-k`.

## 1. Exit codes with and without -k

curl 8.24.0. curl 7.88.1 gave the same exit code in every row.

```
                 --cacert ca.pem                                                                  -k
good             0   200                                                                          0   200
expired          60  SSL certificate problem: certificate has expired                             0   200
not yet valid    60  SSL certificate problem: certificate is not yet valid                        0   200
self-signed      60  SSL certificate problem: self-signed certificate                             0   200
wrong name       60  SSL: no alternative certificate subject name matches target hostname 'app.test'   0   200
no intermediate  60  SSL certificate problem: unable to get local issuer certificate              0   200
TLS 1.0 only     35  tlsv1 alert protocol version                                                 35  same
plain HTTP port  35  wrong version number                                                         35  same
name rejected    35  tlsv1 unrecognized name                (ssl_reject_handshake on)             35  same
port closed      7   Failed to connect to app.test:8499 after 0 ms: Could not connect to server   7   same
no such host     6   Could not resolve host: nope.invalid                                         6   same
```

curl 7.88.1 reported the TLS 1.0 server as `legacy sigalg disallowed or unsupported`, also exit 35, and wrote `target host name` instead of `target hostname`.

A server with a good certificate from the lab root, requested with neither `--cacert` nor `-k`: exit 60, `unable to get local issuer certificate`.

`curl -s` (no `-S`) against the expired server: exit 60 and no output.

Encryption with `-k`, from `curl -kv`: `SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384` in both versions.

`curl -sS -o /dev/null -w '%{http_code}\n'` printed the `(60)` error without `-k` and `200` with it.

## 2. Alternatives to -k

```
--cacert self.pem, self-signed server            0   200
--cacert self.pem, a different server            60  unable to get local issuer certificate
CURL_CA_BUNDLE=ca.pem, good server               0   200
by IP address, --cacert ca.pem                   60  no alternative certificate subject name matches target IPv4 address
--resolve app.test:8441:<ip>, --cacert ca.pem    0   200
```

System store on Debian 12, root copied to `/usr/local/share/ca-certificates/lab-root.crt`:

```
before                          60  unable to get local issuer certificate
update-ca-certificates          1 added, 0 removed; done.
after, good server              0   200
after, expired server           60  certificate has expired
```

`openssl s_client -connect ... -servername app.test`, lines with ` s:`:

```
no intermediate   0 s:CN=app.test
good              0 s:CN=app.test
                  1 s:CN=Lab Intermediate
```

Expired certificate replaced with a valid one under a running nginx 1.27.5, curl with `--cacert ca.pem`:

```
before                       60  certificate has expired
file replaced, no reload     60  certificate has expired
after nginx -s reload        0   200
```

`nginx -t && nginx -s reload` was run on a second swap: `syntax is ok`, `test is successful`, then 200.

Not yet valid, two causes, same message `(60) SSL certificate problem: certificate is not yet valid`:

```
start date Feb  1 2027, client clock Dec 22 2026       (curl 8.24.0)
start date Dec 22 2026, client clock set to Dec 1 2026 with faketime   (curl 7.88.1)
```

## 3. What -k gives away

A server with a self-signed certificate for `app.test`, logging the request headers. The first request, without `-k` and with `Bearer lab-token-1`, ended with exit 60 and left no log line. The second, with `-k`:

```
8443 "GET / HTTP/1.1" auth="Bearer lab-token-2" cookie="session=lab"
```

Redirect from the good server to the expired one with `-L`: exit 60 without `-k`, 200 with `-k`.

`insecure` in `~/.curlrc`: the expired server returned 200. With `curl -q` first: exit 60. With `--no-insecure`: exit 60.

Pinned key, `-k --pinnedpubkey sha256//...`:

```
right server   0   200
other server   90  SSL: public key does not match pinned public key
```

The hash came from the certificate file: `openssl x509 -in live.pem -pubkey -noout | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary | openssl base64`.

## 4. Certificate details with -k

`curl -sSk -o /dev/null -w '%{certs}' https://app.test/ | grep -E '^(Subject|Issuer|Start date|Expire date):'` on the expired server (curl 7.88.1 printed the same fields):

```
Subject:CN = app.test
Issuer:CN = Lab Intermediate
Start date:Sep  1 00:00:00 2026 GMT
Expire date:Nov 30 00:00:00 2026 GMT
```

The intermediate's fields follow.

`%{ssl_verify_result}` with `-k`, with and without `--cacert ca.pem`: 20 for the good, expired, not yet valid, wrong-name and no-intermediate servers, 18 for the self-signed one. Without `-k` the good server gave 0 and the expired one 10.

## 5. Docker health check

Two `nginx:1.27` containers with the expired certificate, health check every second, 2 retries, state read after 6 seconds:

```
curl -fsSk https://app.test:8442/                            healthy    exit 0
curl -fsS --cacert /pki/ca.pem https://app.test:8442/        unhealthy  exit 60  certificate has expired
```

## 6. Finding -k in scripts

`grep -rnE 'curl.*[ "](-[a-zA-Z]*k[a-zA-Z]*|--insecure)([ "]|$)' .` with GNU grep 3.8 and macOS grep, on a file with twelve lines:

```
matched       curl -k https://a
matched       curl -sk https://a
matched       curl -fsSk https://a
matched       curl -kL https://a
matched       curl -ksS https://a
matched       curl https://a -k
matched       curl --insecure https://a
matched       CMD ["curl", "-k", "https://a"]
not matched   curl -sS https://a
not matched   curl --keepalive-time 2 https://a
not matched   curl https://a/x-kit
not matched   curl -o my-disk https://a
```

## 7. Not run

- Issuing a renewal through a public CA.
- `grep` on commands split over several lines. It reads one line at a time.

- Windows (Schannel) and macOS builds of curl, and curl built with other TLS libraries.
- `update-ca-certificates` outside Debian 12, and the matching commands on Red Hat, Alpine and macOS.
- `-k` through an HTTPS proxy.
