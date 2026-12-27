---
title: "How to test a remote MCP server with curl"
seo_title: "How to test an MCP server: 3 curl requests"
description: "Send an initialize request, not a GET. Of the 547 servers in our test that worked without a token, 79% answered a plain GET with an error code."
section: Troubleshooting
cover:
  label: "405"
  fanout:
    center: "MCP"
    nodes:
      - { text: "GET", state: fail }
      - { text: "initialize", state: ok }
      - { text: "tools/list", state: ok }
next:
  - slug: ai-agent-uptime-monitoring
    when: "What else does my agent depend on?"
  - slug: when-403-means-up
    when: "An error code that does not mean down"
  - slug: mcp-vs-api
    when: "Do I need an MCP server, or just the API?"
date: "2026-12-17"
validated: "2026-12-17"
# Target keyword: how to test mcp server (secondary: test remote mcp server, mcp server health check, mcp server 405).
# Page one on 2026-12-17: Inspector walkthroughs, dev posts, MCP.so listings. The Inspector is the official answer for local servers; nobody covers GET against the handshake with data.
# Handshake counts across the registry already exist (digitalapplied.com, 2026-11-05), so this post does not lead with one.
# Data: public/data/mcp-http-vs-handshake-2026-12.json. scripts/research/mcp-survey-report.py prints every survey number here. See validation/how-to-test-an-mcp-server.md.
---

Send the server an `initialize` request with POST, confirm with `notifications/initialized`, then ask for `tools/list`. If you get a list of tools back, it works. Do not judge it by opening the URL in a browser or sending a GET: an MCP server can answer that with `405` and be perfectly healthy.

We tested 1,000 servers from the official MCP registry both ways. Of the 547 that listed their tools, only 116 answered a plain GET with `200`.

## 1. Send initialize

```
curl -sS -i https://mcp.deepwiki.com/mcp \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

That is a public server, so you can run it as it is and then swap in your own URL. A working server returns `200` and a `result` with its name and version. Both types in the `Accept` header are required.

| You get | What it means |
| --- | --- |
| `200` with a `result` | The handshake works. Go to step 2 |
| `401` | The server wants a token. Add `-H 'Authorization: Bearer ...'` |
| `403` | The server or a firewall in front of it refused you. A token may not help |
| `404` | Wrong path. Try `/mcp`, or check the server's docs |
| `301` or `308` | The URL has moved. Use the address in `Location` |
| `200` with an HTML page | Something in front of the server answered |
| `-32601` Method not found | The server may only support the newer protocol. Go to step 4 |

A wrong path was the most common problem we saw: 31 of the 88 servers that failed returned `404` at the address in their own registry entry.

## 2. Confirm the handshake

The protocol [requires the client to send this notification](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle) after a successful `initialize`. If the first reply had an `Mcp-Session-Id` header, send it back as a header on this request and the next one.

```
curl -sS -i https://mcp.deepwiki.com/mcp \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Expect `202` with an empty body. It has no `id` because it is a notification, so there is no result to read.

## 3. List the tools

```
curl -sS https://mcp.deepwiki.com/mcp \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Check that the tools you need are in the list. A deploy that drops a tool leaves the server up and breaks every agent that calls it.

## 4. Try the newer protocol

The [2026-07-28 version of MCP](https://modelcontextprotocol.io/specification/2026-07-28/changelog) removed the `initialize` handshake. Servers on that version answer `server/discover` instead:

```
curl -sS https://mcp.deepwiki.com/mcp \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: server/discover' \
  -d '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

An answer here tells you which versions the server offers. It does not prove that its tools work on the new version.

Of the 547 servers that listed their tools after `initialize`, 180 also answered this, about a third. Only 2 of the 1,000 answered this and failed the older handshake. For now, test `initialize` first.

## Why a GET gives the wrong answer

MCP over HTTP uses POST. Up to the 2025-11-25 version, a server that does not offer a stream over GET [must answer it with `405 Method Not Allowed`](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports). So the error is correct behavior.

That breaks ordinary uptime checks in both directions:

| What the server did | Servers | GET returned 200 | GET returned any code below 500 |
| --- | --- | --- | --- |
| Listed its tools | 547 | 116 | 547 |
| Asked for a token (`401`) | 347 | 11 | 347 |
| Refused us (`403`) | 6 | 0 | 6 |
| Failed | 88 | 9 | 53 |

"Failed" covers everything else: a wrong path, a redirect, a timeout, a DNS or TLS error, a server error, or a reply that is not MCP. We left out 12 servers that rate-limited us.

A check that expects `200` would report 431 of the 547 working servers as down. A check that accepts anything below 500 would report 53 of the 88 failing ones as up. Neither tells you whether an agent can use the server.

The numbers come from one round of requests to each of the 1,000 servers on December 17, 2026, from one location, without a token. They are one address each from 1,000 random hostnames in the [official registry](https://registry.modelcontextprotocol.io), so a host with many servers counts once. The [dataset](/data/mcp-http-vs-handshake-2026-12.json) has every result, without hostnames.

## Test a local server

These requests only reach servers on the internet. For one that runs on your machine over stdio, use the official [MCP Inspector](https://github.com/modelcontextprotocol/inspector):

```
npx @modelcontextprotocol/inspector
```

## Setting it up in QuickStatus.dev

The free [MCP server tester](/tools/mcp-checker/) runs steps 1 to 3 from the browser and shows the step that failed. It never calls a tool.

To keep watching, click **Add check**, then **MCP server**, and paste the URL. List the tools your agents need under **Expected tools**, so the check fails when one disappears. Add a token under **Authorization** if the server needs one.

Both use `initialize`. A server that only supports the 2026-07-28 version will show as failed.

An agent finds out that a server is broken in the middle of a task. [MCP server monitoring](/mcp-server-monitoring/) lets you find out first.
