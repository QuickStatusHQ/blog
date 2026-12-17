# Validation summary

Status
validated

Date: 2026-12-17

Host: mcp.deepwiki.com, registry.modelcontextprotocol.io

## What was checked

The four curl requests were run against a public server. The counts come from one request sequence to each of 1,000 registry servers, from one location, with no credentials. No tool was called and no server is named.

## 1. The requests

```
GET                 405
initialize          HTTP/2 200, text/event-stream
                    protocolVersion 2025-06-18, serverInfo DeepWiki 4.0.2, no session id
initialized         HTTP 202
tools/list          ask_wiki_question, read_wiki_contents, read_wiki_structure
server/discover     HTTP 200, supportedVersions ["2026-07-28"]
```

## 2. Sample

Active registry entries with an untemplated Streamable HTTP address, 46,614 hostnames. 1,000 hostnames, one address each, random seed 20261217. Protocol offered: 2025-06-18. GET follows up to 5 redirects and sends `Accept: */*`.

```
                          servers   GET 200   GET below 500   GET 5xx   no response   discover ok
listed tools                  547       116             547         0             0           180
401                           347        11             347         0             0             0
403                             6         0               6         0             0             0
rate limited (429)             12         0              12         0             0             0
failed                         88         9              53        10            25             2
```

GET on the 547 that listed tools: 405 on 318, 200 on 116, 401 on 49, 406 on 40, 400 on 13, 404 on 7, 403 on 2, 402 on 1, 429 on 1.

Failed, by first failing step: 404 at the listed address 31, timeout 12, redirect 8, DNS 8, TLS 6, other HTTP or protocol errors 23.

"Listed tools" means `initialize`, `notifications/initialized` and `tools/list` all succeeded and at least one tool came back. It does not mean the tools work.

## 3. A correction to our own tool

A first run used the code behind our free checker unchanged. It failed 12 servers because it cut event-stream lines at 64 KB, and a long tool list is sent as one line. The checker was fixed on December 17, 2026. The survey script reads whole lines, and the numbers above are from a second full run with that change. No server in it failed for that reason.

## 4. Limits

One location, one round, one afternoon. A server that was down at that moment counts as failed.

## 5. Data

Every survey figure above is computed from [mcp-http-vs-handshake-2026-12.json](https://quickstatus.dev/data/mcp-http-vs-handshake-2026-12.json).
