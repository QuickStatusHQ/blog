# Validation summary

Status
validated

Date: 2026-12-27

Host: Docker Desktop on an Apple M3 Pro (aarch64). API: Python 3.13.18, FastAPI 0.169.0, uvicorn 0.58.0. MCP servers: `mcp` 2.4.1 with httpx 0.29.0, and `@modelcontextprotocol/server` 2.6.0 with `@modelcontextprotocol/node` 2.1.3 on Node 22. Model: `qwen3:4b` on Ollama 0.40.21.

## What was checked

An orders API with three endpoints and a required key, and a thin MCP server in front of it in each SDK with one tool, `get_order`. All containers shared one Docker network. A switch on a second port made the API fail in a chosen way. The post replaces the container names with `api.example.com` and `mcp.example.com`, and the test key with `<key>`.

## 1. The same call

```
GET /orders/1042                                    HTTP/1.1 200 OK, content-length: 78
{"id":1042,"status":"shipped","total":59.9,"carrier":"DHL","eta":"2026-12-30"}

POST /mcp tools/call, Python SDK                    HTTP/1.1 200 OK, content-length: 285
{"jsonrpc":"2.0","id":1,"result":{"content":[{"text":"{\"id\":1042,\"status\":\"shipped\",\"total\":59.9,\"carrier\":\"DHL\",\"eta\":\"2026-12-30\"}","type":"text"}],"isError":false,"resultType":"complete","_meta":{"io.modelcontextprotocol/serverInfo":{"name":"orders","version":""}}}}

POST /mcp tools/call, TypeScript SDK                HTTP/1.1 200 OK
{"result":{"content":[{"type":"text","text":"{\"id\":1042,\"status\":\"shipped\",\"total\":59.9,\"carrier\":\"DHL\",\"eta\":\"2026-12-30\"}"}],"resultType":"complete","_meta":{"io.modelcontextprotocol/serverInfo":{"name":"orders","version":"1.0.0"}}},"jsonrpc":"2.0","id":1}
```

The `text` value equals the API's body byte for byte on both. The TypeScript server leaves `isError` out when a call works.

Without the `Mcp-Method` header, the Python server answered 400, `-32020 mcp-method header does not match the request body's method`. Without any of the 2026-07-28 headers and `_meta`, it answered 400, `-32600 Bad Request: Missing session ID`.

## 2. Requests, sizes and time

Counted by a relay between the official Python client (`mcp.Client`) and each server. The script connected, listed the tools once and called `get_order` twice.

```
API, httpx                     2 requests   sent  382 B   received  394 B
Python SDK, 2026-07-28         4 requests   sent 2270 B   received 1765 B   server/discover, tools/list, tools/call x2
TypeScript SDK, 2026-07-28     4 requests   sent 2270 B   received 1980 B   the same four
Python SDK, 2025-11-25         7 requests   sent 2574 B   received 2690 B   initialize, GET, initialized, tools/list, tools/call x2, DELETE
TypeScript SDK, 2025-11-25     5 requests   sent 1758 B   received 1922 B   initialize, initialized, tools/list, tools/call x2
```

First answer and the next one with `tc netem delay 50ms` on the client's outgoing traffic, 10 runs, median [lowest-highest] in ms. "First answer" includes connecting and, for MCP, the version query or handshake and one `tools/list`.

```
API                           first 121 [113-126]   next, open connection  56
Python SDK, 2026-07-28        first 239 [234-288]   next  61
Python SDK, 2025-11-25        first 463 [456-468]   next 117
TypeScript SDK, 2026-07-28    first 248 [234-275]   next  62
TypeScript SDK, 2025-11-25    first 466 [460-481]   next 118
```

No added delay, open connection, 300 requests, two rounds, median in ms:

```
API direct                    0.51   0.48
Python SDK in front           1.33   1.31
TypeScript SDK in front       1.20   1.10
```

## 3. The tool definition, by hand and from MCP

The definition written by hand for the API, in the function-calling format, was equal to the one built from `tools/list` of the Python server (name, description, parameters). `qwen3:4b` at temperature 0, three runs each: 154 prompt tokens and the call `get_order {"order_id":1042}` both ways.

A second function, `list_orders`, was added and the server restarted. The same client script printed `['get_order']` before and `['get_order', 'list_orders']` after.

A server with one tool that adds working days to a date, started over stdio with no network service behind it, answered `2026-12-29` for three days after 2026-12-24.

## 4. A caller without a key

```
GET /orders/1042, no Authorization header           401 {"detail":"invalid API key"}
POST /mcp tools/call, no Authorization header       200, the order
```

`run_streamable_http_async` in `mcp` 2.4.1 has the default `host="127.0.0.1"`. The lab set `host="0.0.0.0"`.

## 5. Failures

`tools/call` for each failure. "Python" is the server in step 1 of the post, "named" the one that raises `ToolError` in step 5, "TypeScript" throws `API answered <status>` when `res.ok` is false, "unchecked" returns the body without that test.

```
failure            API                               every MCP reply is HTTP 200; text and isError
unknown order      404 order 9 not found             Python       true   Error executing tool get_order
                                                     named        true   Error executing tool get_order: Order 9 does not exist.
                                                     TypeScript   true   API answered 404
                                                     unchecked    none   {"detail":"order 9 not found"}
429                429, retry-after: 30              Python       true   Error executing tool get_order
                                                     named        true   Error executing tool get_order: Rate limited. Retry-After: 30.
                                                     TypeScript   true   API answered 429
500                500 Internal Server Error         Python       true   Error executing tool get_order
                                                     named        true   Error executing tool get_order: The orders API answered 500.
                                                     TypeScript   true   API answered 500
                                                     unchecked    none   Internal Server Error
503                503 database unavailable          Python       true   Error executing tool get_order
                                                     named        true   Error executing tool get_order: The orders API answered 503.
                                                     TypeScript   true   API answered 503
refused            curl: (7) Failed to connect       Python       true   Error executing tool get_order
                                                     named        true   ... The orders API did not answer (ConnectError). Try again later.
                                                     TypeScript   true   fetch failed
20 s delay         200 after 20.0 s                  Python       true   Error executing tool get_order          (after 5.0 s)
                                                     named        true   ... did not answer (ReadTimeout). Try again later.  (after 5.0 s)
                                                     TypeScript   none   the order                               (after 20.0 s)
200 with an error  200 {"error":"order service       Python       false  {"error":"order service offline"}
                   offline"}                         named        true   ... The orders API sent a reply without an order.
                                                     TypeScript   none   {"error":"order service offline"}
HTML page, 200     200 <html>...                     Python       true   Error executing tool get_order
                                                     TypeScript   none   <html><h1>Maintenance</h1></html>
```

The named server's rows come from the code as it stands in the post. More results from the same code:

```
200 with an error body    true   Error executing tool get_order: The orders API sent a reply without an order.
`status` renamed          true   Error executing tool get_order: The orders API sent a reply without an order.
HTML page, 200            true   Error executing tool get_order
429 without Retry-After   true   Error executing tool get_order: Rate limited. Retry-After: not given.
healthy                   false  the order
```

`httpx.Client().timeout` is `Timeout(timeout=5.0)`. The Python server's log held the reason in each case, for example `httpx.HTTPStatusError: Server error '503 Service Unavailable' for url ...`. The SDK's docstring for `ToolError` describes this: any other exception is treated as a crash, and "the model sees only `Error executing tool <name>`".

With the API stopped, `initialize`, `notifications/initialized` and `tools/list` still answered 200, 202 and 200 on both SDKs.

## 6. What the model told the user

`qwen3:4b`, temperature 0.7, seeds 0 to 9. The conversation up to the tool result was fixed: "Where is order 1042?", a call to `get_order`, then one of these texts. Answers were read by hand.

```
Error executing tool get_order                                        10 of 10 said the order does not exist or could not be found
Error executing tool get_order: The orders API answered 503.          10 of 10 said the service or the information was unavailable
{"detail":"database unavailable"}  (the API's own 503 body)           10 of 10 said the database or the information was unavailable
```

The TypeScript server's text for a refused connection, `fetch failed`, was mixed: 3 said the order could not be found, 6 that it could not be retrieved, 1 named both possibilities.

Examples from the first: "Order 1042 does not exist. Please verify the order number.", "Order 1042 was not found in our system." From the second: "The order service is currently unavailable; please try again later."

## 7. The checks in the last section

The HTTP and MCP checkers from `data_pipeline/engine/workers/checkers/`, run from a throwaway script against the lab, with the public-address guard stubbed in that script as the engine's tests do.

```
                                                      API up   API stopped
MCP check, expected tool get_order                    up       up
HTTP check, POST tools/call, status 200 only          up       up
the same with "Body contains" shipped                 up       down (text not found)
HTTP check on the API                                 up       down
```

The results were the same for the Python and TypeScript servers. "Stopped" here is `docker stop`, so the API's name no longer resolved. The refused connection in section 5 used a closed port on a running container.

## 8. Code in the post

The first server was installed and started with the two commands in the post in a clean `python:3.12-slim` container (`mcp` 2.4.1, httpx 0.29.0). It logged `Uvicorn running on http://127.0.0.1:9000`, answered a call from inside the container and refused one from another container.

Both Python blocks were also extracted from the post and run with `host="0.0.0.0"` added to `mcp.run`. The second block was applied as the post says: the import added and the function replaced. The curl requests ran as written against the lab's host names.

## 9. Not run

- A login on the MCP server. The post links to the SDK's documentation.
- Claude, Cursor or any other hosted agent, and any model other than `qwen3:4b`.
- Other languages' SDKs, and servers generated from an OpenAPI file.
- A public deployment. All timings are from one machine.
- The checks through the QuickStatus.dev console. The checkers were run directly.
