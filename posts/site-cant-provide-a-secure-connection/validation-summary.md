# Validation summary

Status
validated

Date: 2026-12-21

Host: Docker Desktop 27.4 on ARM (aarch64). One Docker network (`tlslab`) with:

- Servers: nginx 1.27.5 (`nginx:1.27-alpine`); OpenSSL 3.3.7 `s_server` (`alpine:3.21`); a Python 3.12 raw-socket server (`python:3.12-alpine`) for replies that are not TLS.
- Browsers: Chromium 159.0.8154.58 (Alpine package, `node:22-alpine`) and Firefox 161.0.1 (Alpine package), both headless, driven by puppeteer-core 24.43.1 on Node 22.24.0. `--lang=en-US`.
- Command line, in the Chromium image: curl 8.24.0 and `openssl s_client` 3.5.10 (OpenSSL 3.5.10).
- HTTP client used by the check engine: httpx 0.28.1 on Python 3.12.16 with OpenSSL 3.5.10 (`python:3.12-alpine`).
- Certificates: a lab root CA and leaf certificates for `*.lab.test`, made with OpenSSL 3.5.10 (`alpine:edge`). The root was added to Chromium's NSS database (`certutil -A -t "C,,"`) and installed in Firefox through an enterprise policy, so only the deliberate certificate faults fail verification.

## What was checked

The post counts 18 failures: the 17 failed Chromium navigations in section 1 (nginx `listen 8001;` and `listen 443;` without `ssl` counted separately) and the nginx `ssl_ciphers` CAMELLIA setup in section 7. The nginx client-certificate setup, which answered HTTP 400, is not counted. Firefox ran 9 of them.

Each fault ran on its own port. Chromium opened `https://<host>:<port>/`; the navigation error is what Puppeteer reported, and the page text is `document.body.innerText` of Chromium's error page (Details opened where the page has it). Firefox ran the main cases; its codes come from the WebDriver BiDi navigation error, and the plain-HTTP page text from a screenshot. curl, `openssl s_client` and httpx ran against the same ports. Then three faults were fixed and reopened in Chromium. Container addresses are on a private lab network.

## 1. Chromium 159: error page per fault

```
fault                                                     code                                 page text
nginx listen 8001; (no ssl), opened as https              net::ERR_SSL_PROTOCOL_ERROR          This site can’t provide a secure connection / nginx.lab.test sent an invalid response.
nginx listen 443; (no ssl), opened as https               net::ERR_SSL_PROTOCOL_ERROR          This site can’t provide a secure connection / plain.lab.test sent an invalid response.
node http server on 127.0.0.1:4200, https://localhost:4200 net::ERR_SSL_PROTOCOL_ERROR         This site can’t provide a secure connection / localhost sent an invalid response.
raw server replies "SSH-2.0-OpenSSH_9.9\r\n" and closes  net::ERR_SSL_PROTOCOL_ERROR          This site can’t provide a secure connection / raw.lab.test sent an invalid response.
s_server -tls1 (TLS 1.0 only, SECLEVEL=0)                 net::ERR_SSL_VERSION_OR_CIPHER_MISMATCH  This site can’t provide a secure connection / ossl.lab.test uses an unsupported protocol.
s_server -tls1_1 (TLS 1.1 only, SECLEVEL=0)               net::ERR_SSL_VERSION_OR_CIPHER_MISMATCH  (same text)
s_server -tls1_2 -cipher CAMELLIA128-SHA                  net::ERR_SSL_VERSION_OR_CIPHER_MISMATCH  (same text)
s_server -tls1_2 -cipher ARIA128-GCM-SHA256               net::ERR_SSL_VERSION_OR_CIPHER_MISMATCH  (same text)
  Details, on all four:  Unsupported protocol / The client and server don't support a common SSL protocol version or cipher suite.
s_server -tls1_2 -cipher AES128-SHA                       HTTP 200 (negotiated TLSv1.2, AES128-SHA)
nginx ssl_reject_handshake on, name not hosted            net::ERR_SSL_UNRECOGNIZED_NAME_ALERT This site can’t be reached / The webpage at https://other.lab.test:8002/ might be temporarily down or it may have moved permanently to a new web address.
  same port, hosted name app.lab.test                     HTTP 200
s_server -tls1_3 -Verify 1 (client certificate required)  net::ERR_BAD_SSL_CLIENT_AUTH_CERT    Access to ossl.lab.test was denied / ossl.lab.test didn’t accept your login certificate, or one may not have been provided.
nginx ssl_verify_client on                                HTTP 400                             400 Bad Request / No required SSL certificate was sent / nginx/1.27.5
raw server reads the ClientHello and closes               net::ERR_CONNECTION_CLOSED           This site can’t be reached / raw.lab.test unexpectedly closed the connection.
raw server reads the ClientHello and resets (SO_LINGER 0) net::ERR_CONNECTION_RESET            This site can’t be reached / The connection was reset.
raw server reads the ClientHello and never answers        net::ERR_TIMED_OUT after 30,016 ms   This site can’t be reached / raw.lab.test took too long to respond.
nginx, expired certificate                                net::ERR_CERT_DATE_INVALID           Your connection is not private
nginx, self-signed certificate                            net::ERR_CERT_AUTHORITY_INVALID      Your connection is not private
nginx, certificate for other.example                      net::ERR_CERT_COMMON_NAME_INVALID    Your connection is not private
nothing listening on the port                             net::ERR_CONNECTION_REFUSED          This site can’t be reached / nginx.lab.test refused to connect.
nginx TLS, no ssl_protocols line                          HTTP 200
nginx ssl_protocols TLSv1.3                               HTTP 200
```

Chromium's page uses a curly apostrophe (`can’t`).

The 3DES case was dropped: Alpine's OpenSSL 3.3.7 has no `DES-CBC3-SHA` (`no cipher match`).

## 2. Firefox 161

```
nginx listen without ssl          SSL_ERROR_RX_RECORD_TOO_LONG   Secure Connection Failed / An error occurred during a connection to nginx.lab.test:8001. SSL received a record that exceeded the maximum permissible length.
SSH banner reply                  PR_END_OF_FILE_ERROR           The connection was reset / Error code: PR_END_OF_FILE_ERROR
TLS 1.0 only                      SSL_ERROR_PROTOCOL_VERSION_ALERT
CAMELLIA only                     SSL_ERROR_NO_CYPHER_OVERLAP
name not hosted                   SSL_ERROR_UNRECOGNIZED_NAME_ALERT
client certificate required       SSL_ERROR_RX_CERTIFICATE_REQUIRED_ALERT
closes after ClientHello          PR_END_OF_FILE_ERROR
resets after ClientHello          PR_CONNECT_RESET_ERROR
expired certificate               SEC_ERROR_EXPIRED_CERTIFICATE
good server                       HTTP 200
```

## 3. curl 8.24.0 and openssl s_client 3.5.10

curl ran as `curl -sS --cacert /pki/ca.pem -o /dev/null https://<host>:<port>/` (the lab CA instead of a public one); openssl as `openssl s_client -connect <host>:<port> -servername <host> -brief -CAfile /pki/ca.pem </dev/null`.

```
nginx listen 443 (no ssl)   curl: (35) TLS connect error: error:0A00010B:SSL routines::wrong version number
SSH banner reply            curl: (35) TLS connect error: error:0A00010B:SSL routines::wrong version number
TLS 1.0 only                curl: (35) TLS connect error: error:0A00042E:SSL routines::tlsv1 alert protocol version      openssl: ... SSL alert number 70
CAMELLIA only               curl: (35) TLS connect error: error:0A000410:SSL routines::ssl/tls alert handshake failure  openssl: ... SSL alert number 40
name not hosted             curl: (35) TLS connect error: error:0A000458:SSL routines::tlsv1 unrecognized name          openssl: ... SSL alert number 112
client certificate (1.3)    curl: (56) OpenSSL SSL_read: OpenSSL/3.5.10: error:0A00045C:SSL routines::tlsv13 alert certificate required, errno 0
closes after ClientHello    curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
resets after ClientHello    curl: (35) Recv failure: Connection reset by peer
never answers               curl: (28) Connection timed out after 15005 milliseconds   (--max-time 15)
```

```
openssl s_client -connect ossl.lab.test:7001 -servername ossl.lab.test -tls1_2 -brief </dev/null    (TLS 1.0-only server)
...:error:0A000102:SSL routines:ssl_choose_client_version:unsupported protocol:ssl/statem/statem_lib.c:2407:

openssl s_client -connect ossl.lab.test:7011 -servername ossl.lab.test -tls1_2 -brief </dev/null    (s_server -tls1_2, default ciphers)
CONNECTION ESTABLISHED
Protocol version: TLSv1.2
Ciphersuite: ECDHE-RSA-AES256-GCM-SHA384

openssl s_client ... -tls1_3 against the same TLS 1.2 server
...:error:0A00042E:SSL routines:ssl3_read_bytes:tlsv1 alert protocol version:...:SSL alert number 70

nginx 1.27.5 with no ssl_protocols line: -tls1_2 -> Protocol version: TLSv1.2; -tls1_3 -> Protocol version: TLSv1.3
```

## 4. httpx 0.28.1 (the check engine's HTTP client)

The engine records `str(exc)` of the exception as the run's error (`probe_error_message` in `data_pipeline/engine/workers/checkers/http.py`). These are those strings from a local run, not from a production probe:

```
plain HTTP on the port (python -m http.server, https://localhost:8080/)  ConnectError: [SSL: WRONG_VERSION_NUMBER] wrong version number (_ssl.c:1011)
SSH banner reply                                                         ConnectError: [SSL: WRONG_VERSION_NUMBER] wrong version number (_ssl.c:1011)
TLS 1.0 only                                                             ConnectError: [SSL: TLSV1_ALERT_PROTOCOL_VERSION] tlsv1 alert protocol version (_ssl.c:1011)
CAMELLIA only                                                            ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handshake failure (_ssl.c:1011)
name not hosted                                                          ConnectError: [SSL: TLSV1_UNRECOGNIZED_NAME] tlsv1 unrecognized name (_ssl.c:1011)
closes after ClientHello                                                 ConnectError: [SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1011)
expired certificate                                                      ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1011)
never answers (timeout 10 s)                                             ConnectTimeout: _ssl.c:994: The handshake operation timed out
```

## 5. nginx logs for the plain-HTTP port

With nginx's default log settings (`listen 443;`, no `ssl`), the access log had the ClientHello as a request line with status 400, and the error log had nothing:

```
grep -F '\x16\x03' (docker logs)
172.19.0.6 - - [21/Dec/2026:09:42:06 +0000] "\x16\x03\x01\x06\x18\x01\x00\x06\x14\x03\x03+\xEDbo\xF1\x1A\x9C5\xD6c\x94|[lkb\x80\x15\x91\x90)\xBEj\xE2p\xF6\xFB\x00\x90*e+ I\x19'L\xA4/\xE6v\x12\xC7\x11\x10\xEC\xF8/\xCB\xBC\xD7\x9Ed\xCE\x1D\x83j!V\xFE\x1F\xD3U\x16y\x00<\x13\x02\x13\x03\x13\x01\xC0,\xC00\x00\x9F\xCC\xA9\xCC\xA8\xCC\xAA\xC0+\xC0/\x00\x9E\xC0$\xC0(\x00k\xC0#\xC0'\x00g\xC0" 400 157 "-" "-"
```

With `error_log ... info`, nginx also wrote `client sent invalid method while reading client request line`. The rejected unknown name logged `handshake rejected while SSL handshaking` and the certificate faults logged `SSL_do_handshake() failed (... alert certificate unknown:SSL alert number 46)`, both at `[info]` only.

## 6. Fixes, reopened in Chromium 159

```
nginx listen 8001; -> listen 8001 ssl;                    HTTP 200 "fixed: tls on 8001"
http://localhost:4200/ (same plain dev server)            HTTP 200 "dev server"
s_server -tls1_2 with default ciphers (in place of -tls1)  HTTP 200
```

## 7. Added after the outside review, same day

Same host and images. A second nginx 1.27.5 container (`n2.lab.test`) logged to a real file (`access_log /var/log/nginx/access.log`) and served: `listen 443;` without `ssl`; `listen 8443 ssl;` with `ssl_protocols TLSv1.2; ssl_ciphers CAMELLIA128-SHA:@SECLEVEL=0;`; and `listen 8444 ssl;` with `ssl_protocols TLSv1.2 TLSv1.3;` and no `ssl_ciphers` line.

Chromium 159:

```
https://n2.lab.test/        net::ERR_SSL_PROTOCOL_ERROR              This site can’t provide a secure connection / n2.lab.test sent an invalid response.
https://n2.lab.test:8443/   net::ERR_SSL_VERSION_OR_CIPHER_MISMATCH  This site can’t provide a secure connection / n2.lab.test uses an unsupported protocol.
https://n2.lab.test:8444/   HTTP 200 "fixed"
```

`openssl s_client -connect <host>:<port> -servername <host> -tls1_2 -brief` (then `-tls1_3`), OpenSSL 3.5.10:

```
TLS 1.0-only s_server          -tls1_2: ssl_choose_client_version:unsupported protocol      -tls1_3: tlsv1 alert protocol version (alert 70)
CAMELLIA-only s_server         -tls1_2: ssl/tls alert handshake failure (alert 40)          -tls1_3: tlsv1 alert protocol version (alert 70)
ARIA-only s_server             -tls1_2: ssl/tls alert handshake failure (alert 40)          -tls1_3: tlsv1 alert protocol version (alert 70)
nginx ssl_ciphers CAMELLIA     -tls1_2: ssl/tls alert handshake failure (alert 40)          -tls1_3: tlsv1 alert protocol version (alert 70)
TLS 1.2 s_server, default      -tls1_2: Protocol version: TLSv1.2, ECDHE-RSA-AES256-GCM-SHA384   -tls1_3: tlsv1 alert protocol version (alert 70)
```

`curl -sS -i http://<host>:<port>/` against the port that failed over https (curl 8.24.0):

```
nginx listen 443; (no ssl)        HTTP/1.1 200 OK / Server: nginx/1.27.5
SSH-banner server                 curl: (1) Received HTTP/0.9 when not allowed
nginx listen 443 ssl; (working)   HTTP/1.1 400 Bad Request / <title>400 The plain HTTP request was sent to HTTPS port</title>
```

The access-log file on `n2`:

```
grep -F '\x16\x03' /var/log/nginx/access.log
172.19.0.7 - - [21/Dec/2026:09:47:53 +0000] "\x16\x03\x01\x06\x15\x01\x00\x06\x11\x03\x03X\x9C(\xEBQ\x18\xB24\ ... (7 lines, one per request; shortened here)
```

## 8. Not run

- Safari / WebKit, Edge, and Chrome on Windows, macOS, Android or iOS. Chromium was the Alpine Linux build, headless.
- Visitor-side causes: antivirus or a corporate proxy that inspects HTTPS, VPNs, browser extensions, QUIC/HTTP/3, the system clock.
- Load balancers and CDNs (AWS ALB/NLB, Cloudflare SSL modes) in front of an HTTP-only port; only direct connections were tested.
- Certificate directives other than the lab's own (`ssl_certificate` / `ssl_certificate_key` pointing at `site.pem` / `site.key`); the post's `fullchain.pem` / `privkey.pem` names are the usual Let's Encrypt file names, not a separate run.
- Dev server HTTPS options (for example Angular `ng serve --ssl`) were not run.
- A production QuickStatus.dev probe against these faults: the check messages in section 4 are from httpx run locally.
