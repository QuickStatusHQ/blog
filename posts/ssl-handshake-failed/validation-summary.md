# Validation summary

Status
validated

Date: 2026-12-18

Host: one `alpine:3.20` container on ARM (aarch64): OpenSSL 3.3.7, curl 8.14.1 (OpenSSL backend), Python 3.12.13, nginx 1.26.3.

## What was checked

A lab CA signed an intermediate, which signed a leaf for `tls.test`. One `openssl s_server -www` per failure; nginx for the server-name case; `python3 -m http.server` for plain HTTP. Each was called with curl (`--cacert ca.pem --resolve tls.test:PORT:127.0.0.1`), `openssl s_client -servername tls.test -brief`, and Python `ssl.create_default_context(cafile=...)`.

## 1. Handshake alerts

```
server -tls1_3, curl --tls-max 1.2       curl (35) TLS connect error: error:0A00042E:SSL routines::tlsv1 alert protocol version     s_client: SSL alert number 70
server -tls1 (SECLEVEL=0)                curl (35) ... tlsv1 alert protocol version    Python: [SSL: TLSV1_ALERT_PROTOCOL_VERSION]
server -tls1_2 -cipher AES128-SHA        curl default: 200, s_client default: connected, Python: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handshake failure
  curl --ciphers ECDHE-RSA-AES128-GCM-SHA256 --tls-max 1.2      curl (35) ... ssl/tls alert handshake failure      s_client: SSL alert number 40
server -Verify 1 (client cert required)  curl (56) OpenSSL SSL_read: ... tlsv13 alert certificate required    s_client: SSL alert number 116    Python: [SSL: TLSV13_ALERT_CERTIFICATE_REQUIRED]
python http.server on the port           curl (35) ... wrong version number    Python: [SSL: WRONG_VERSION_NUMBER]
nginx ssl_reject_handshake on (default)  right name: 200 "ok"; wrong name: curl (35) ... tlsv1 unrecognized name; IP / -noservername: same, s_client: SSL alert number 112
```

## 2. Certificate verification errors

```
leaf only, no intermediate   curl (60) SSL certificate problem: unable to get local issuer certificate      s_client: verify error:num=20
expired leaf (notAfter Dec 17 2026)   curl (60) SSL certificate problem: certificate has expired        s_client: verify error:num=10
self-signed                  curl (60) SSL certificate problem: self-signed certificate                     s_client: verify error:num=18
good cert, asked for other.test   curl (60) SSL: no alternative certificate subject name matches target hostname 'other.test'
```

Python 3.12, same servers, copied from the same 2026-12-18 run (the client script printed one Python line per server; not rerun):

```
leaf only     SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1010)
expired       SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1010)
self-signed   SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1010)
other.test    SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for 'other.test'. (_ssl.c:1010)
```

## 3. Server logs

nginx ran with the default `error_log` level and wrote no lines for the rejected handshakes (wrong name and no name). The `s_server` instances ran with `-quiet`, which hides their output, so they say nothing about what a server logs.

## 4. Not run

- Browsers, Java, and Windows clients were not tested.
- Browser intermediate fetching (AIA), wrong client clock, Let's Encrypt file names, and the fixes in section 4 were not tested.
