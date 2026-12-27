---
title: "MCP vs API: one sits in front of the other"
seo_title: "MCP vs API: the difference, and when to use each"
description: "Do you need an MCP server, or is your API enough? We put one in front of a small API, compared the two, then broke the API to see what an agent would say."
section: Monitoring
cover:
  label: "MCP"
  chain:
    steps:
      - { text: "agent", state: ok }
      - { text: "MCP", state: ok }
      - { text: "API", state: fail }
next:
  - slug: how-to-test-an-mcp-server
    when: "Does my MCP server work at all?"
  - slug: ai-agent-uptime-monitoring
    when: "What else does my agent depend on?"
  - slug: a-200-that-is-still-down
    when: "It returns 200 and is still broken"
date: "2026-12-27"
validated: "2026-12-27"
# Target keyword: mcp vs api (secondary: api vs mcp, mcp server vs api).
# Page one on 2026-12-27: CircleCI, a Reddit thread, Red Hat, Mitiga, a video, Dash0, TrueFoundry, StackOne, Auth0. Explainers; in the six vendor pages we read, two show sample code or JSON and none shows output from a real run or what a failure looks like on each side.
---

An API is how programs call your service. An MCP server gives AI agents a standard way to find tools and call them, and those tools can pass the work on to an API you already have. Use the API from code you write, and add an MCP server in front of it when agents you did not write, such as Claude or Cursor, should use your service too.

The choice depends mostly on who makes the call:

| Your case | Use |
| --- | --- |
| Your code calls a known endpoint | The API |
| You control the agent and can keep its tool definitions up to date yourself | The API |
| Claude, Cursor or a customer's agent should use your service | An MCP server in front of the API |
| Several of your agents share the same tools | An MCP server in front of the API |
| You want agents to use a function that needs no service, such as date arithmetic | An MCP server alone |

MCP does not replace the API: a tool that calls your API fails when the API does. An MCP server alone is enough when its tools need no service, as in the last row.

To see the difference, we built a small orders API and put an MCP server in front of it. We asked both for the same order, measured the extra time, tried both without a key, and then made the API fail. We built the MCP server twice, with the official SDKs for Python (2.4.1) and TypeScript (2.6.0).

## 1. Put an MCP server in front of an API

Our API returns an order at `GET /orders/1042`. This MCP server turns that into a tool an agent can call. It is the whole server, in Python. To use it with your own API, save it as `server.py` and change the path, the argument and the docstring:

```
import os

import httpx
from mcp.server import MCPServer

api = httpx.AsyncClient(
    base_url=os.environ["API_URL"],
    headers={"Authorization": f"Bearer {os.environ['API_KEY']}"},
)
mcp = MCPServer("orders")


@mcp.tool()
async def get_order(order_id: int) -> dict:
    """Get one order: status, total, carrier and delivery date."""
    reply = await api.get(f"/orders/{order_id}")
    reply.raise_for_status()
    return reply.json()


if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=9000)
```

```
pip install mcp==2.4.1 httpx==0.29.0
API_URL='https://api.example.com' API_KEY='<key>' python server.py
```

It answers at `http://127.0.0.1:9000/mcp`, only on your own machine. Ours also set `host="0.0.0.0"` so that the other test containers could reach it.

To call the API, a developer reads your docs and writes the request. An agent asks the MCP server instead: `tools/list` returns each function's name, arguments and docstring. We added a second function, restarted the server and ran the same client script again. Its list of tools before and after:

```
['get_order']
['get_order', 'list_orders']
```

You can also skip MCP and write the definition into your own agent. We did, with the same wording. The model, `qwen3:4b`, got an identical definition and made an identical call both ways. What MCP saves is writing the definition and the request code again in every agent.

## 2. Ask both for the same order

The host names here are examples. For the server above, use `http://127.0.0.1:9000/mcp`.

First the API:

```
curl -sS https://api.example.com/orders/1042 \
  -H 'Authorization: Bearer <key>'
```

```
{"id":1042,"status":"shipped","total":59.9,"carrier":"DHL","eta":"2026-12-30"}
```

Then the MCP server:

```
curl -sS https://mcp.example.com/mcp \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/call' \
  -H 'Mcp-Name: get_order' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_order","arguments":{"order_id":1042},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

The Python server answered:

```
{"jsonrpc":"2.0","id":1,"result":{"content":[{"text":"{\"id\":1042,\"status\":\"shipped\",\"total\":59.9,\"carrier\":\"DHL\",\"eta\":\"2026-12-30\"}","type":"text"}],"isError":false,"resultType":"complete","_meta":{"io.modelcontextprotocol/serverInfo":{"name":"orders","version":""}}}}
```

The API's answer is in there unchanged, as a string inside a JSON-RPC message. The TypeScript server sent the same text and left out `isError`.

MCP versions are named by date. In the latest one, [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog), one request is enough if you already know the tool's name. In the previous one, 2025-11-25, the client starts with a handshake, a request called `initialize`. [These three requests](/blog/how-to-test-an-mcp-server/) test a server that way.

## 3. Measure the extra requests and time

The extra layer costs requests and time. How much depends on the MCP version, so we measured the latest (2026-07-28) and the previous one (2025-11-25).

We counted requests between the client and the server it talks to, then delayed the client's outgoing traffic by 50 ms. Times are medians of 10 runs. The first answer includes connecting and, for MCP, finding the server's version and tools:

| | API | MCP, latest version | MCP, previous version |
| --- | --- | --- | --- |
| Requests for two reads | 2 | 4 | 5 or 7 |
| First answer | 121 ms | 239 to 248 ms | 463 to 466 ms |
| Next answer | 56 ms | 61 to 62 ms | 117 to 118 ms |

The MCP columns use the official Python client. Unlike the curl request in step 2, it does not know the tool yet, so its 4 requests are a version query, the tool list and the two calls. The previous version starts with the handshake and took 5 requests to the TypeScript server and 7 to the Python one. Without the delay, on an open connection, the MCP layer added a median of less than 1 ms.

## 4. Call both without a key

Our API refuses the request:

```
{"detail":"invalid API key"}
```

The MCP server in front of it returned the same order to a caller who sent no key at all. It holds the API key itself and adds it to every request, so anyone who can reach the server can use it.

Before you open it to a network, [require a login on the MCP server](https://py.sdk.modelcontextprotocol.io/run/authorization/) and give it a key that can do only what its tools need. We did not test the SDK's login support.

## 5. Make the API fail

We made it fail one way at a time. The last column is the Python server from step 1.

| What we broke | API caller gets | MCP caller gets |
| --- | --- | --- |
| The order does not exist | `404` | `200`, `Error executing tool get_order` |
| Rate limit | `429` with `Retry-After: 30` | `200`, `Error executing tool get_order` |
| The app fails | `500` or `503` | `200`, `Error executing tool get_order` |
| Nothing listens on the port | `curl: (7) Failed to connect` | `200`, `Error executing tool get_order` |
| The app takes 20 s | The order, after 20 s | `200`, `Error executing tool get_order` after 5 s |
| `200` with an error in the body | `200` and the error text | `200` and the error text, not marked as an error |

The `200` is by design. The specification says to [report API failures inside the result](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#error-handling) with `"isError": true`, so the model can read them. The 5 seconds are the default timeout of `httpx`, the library that calls the API. The last row is the usual trap of [a 200 that is still down](/blog/a-200-that-is-still-down/), passed along by one more server.

The identical text is the problem. The Python SDK hides the details of an unexpected exception and writes them to the server's log, so the model is left to guess. We asked `qwen3:4b` "Where is order 1042?", an order that exists, and changed only the text the tool returned. Each text ran 10 times:

| Tool result | What the model told the customer |
| --- | --- |
| `Error executing tool get_order` | 10 of 10: the order does not exist or could not be found |
| The API's own `503` body, `{"detail":"database unavailable"}` | 10 of 10: the database or the information is unavailable |
| `Error executing tool get_order: The orders API answered 503.` | 10 of 10: the service or the information is unavailable |

One of the ten wrong answers read: "Order 1042 does not exist. Please verify the order number." We tested only `qwen3:4b`.

To name the reason, raise `ToolError`, which the SDK passes on. Import it and replace the function:

```
from mcp.server.mcpserver.exceptions import ToolError


@mcp.tool()
async def get_order(order_id: int) -> dict:
    """Get one order: status, total, carrier and delivery date."""
    try:
        reply = await api.get(f"/orders/{order_id}")
    except httpx.TransportError as e:
        raise ToolError(f"The orders API did not answer ({type(e).__name__}). Try again later.")
    if reply.status_code == 404:
        raise ToolError(f"Order {order_id} does not exist.")
    if reply.status_code == 429:
        raise ToolError(f"Rate limited. Retry-After: {reply.headers.get('Retry-After', 'not given')}.")
    if reply.is_error:
        raise ToolError(f"The orders API answered {reply.status_code}.")
    order = reply.json()
    if "status" not in order:
        raise ToolError("The orders API sent a reply without an order.")
    return order
```

The same failures now read differently. Each text still starts with `Error executing tool get_order:`.

| What we broke | What the agent reads after that |
| --- | --- |
| The order does not exist | `Order 9 does not exist.` |
| Rate limit | `Rate limited. Retry-After: 30.` |
| The app fails | `The orders API answered 503.` |
| Nothing listens on the port | `The orders API did not answer (ConnectError). Try again later.` |
| The app takes 20 s | `The orders API did not answer (ReadTimeout). Try again later.` |
| `200` with an error in the body | `The orders API sent a reply without an order.` |

A body that is not JSON, such as an HTML maintenance page, still produced the bare text.

Our TypeScript server threw `API answered 503`, and the SDK passed that message on. Check the status yourself there: `fetch` does not throw on a `500`. A tool that returned the body without checking `res.ok` passed `Internal Server Error` on as a successful result.

## Watch both from outside

In QuickStatus.dev, click **Add check** and add these:

1. **Website or API**, with an API URL that reads real data. Set **Up when** to **Status is 200 OK** and add your key under **Request headers**.
2. **MCP server**, with the MCP URL. List the tools your agents need under **Expected tools**. This check never runs a tool, so in our lab it stayed up while the API was stopped.
3. **Website or API** again, with the MCP URL, if you want to test both together. Under **HTTP request**, choose POST and copy the JSON and headers from [our MCP request](#2-ask-both-for-the-same-order), with one of your read-only tools in both. Under **Assertions**, add **Body contains** with a word that every healthy answer has. The word matters, because the MCP server answers `200` even when the API is down.

The third check needs a server on the latest MCP version (2026-07-28). If your MCP server has a login, add its token to checks 2 and 3.

When your API is down, an agent may tell a customer that their order does not exist. [Put free checks on both](/pricing/) and get an alert when either one goes down.
