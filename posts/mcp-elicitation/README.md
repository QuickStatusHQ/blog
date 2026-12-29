---
title: "MCP elicitation: what happens when nobody answers"
seo_title: "MCP elicitation: what it is, and when nobody answers"
description: "An MCP server can stop and ask the user a question. See what Claude Code and Codex answer when nobody is there, and how to keep the request."
section: Monitoring
cover:
  label: "cancel"
  chain:
    steps:
      - { text: "refund?", state: ok }
      - { text: "nobody", state: skip }
      - { text: "cancel", state: fail }
next:
  - slug: idempotency-key
    when: "My agent might run a tool twice"
  - slug: how-to-test-an-mcp-server
    when: "Does my MCP server work at all?"
  - slug: cron-job-not-running
    when: "Did my nightly job run at all?"
date: "2026-12-29"
validated: "2026-12-29"
# Target keyword: mcp elicitation (secondary: elicitation mcp, what is mcp elicitation, mcp elicitation example).
# Page one on 2026-12-28: the MCP specification (twice), Nango, FastMCP docs, the GitHub blog, dev.to, a .NET article, AI SDK docs, HoneyHive. In the six we could read, none covers an agent that runs with nobody there to answer.
---

MCP elicitation lets a server pause a tool and ask the user a question, such as "Refund order 1042 for $58.00?". When nobody was there, `claude -p` and `codex exec` answered `cancel` within a few milliseconds, and Claude Code sends the same answer when you press Esc. So save the request before you ask, and act only on a clear approval.

We built a small MCP server with a refund tool that asks first, using the Python SDK (`mcp` 2.4.1). The refund is an empty function, `issue_refund`, so no money moved. We called the tool from Claude Code 2.1.358, Codex 0.180.0, OpenCode and four Python libraries with nobody there, and left a question open for more than ten minutes. Then we changed the server so that it keeps the request.

To run the commands yourself, start the server from step 4 first and use `http://127.0.0.1:9000` in place of `https://mcp.example.com`.

## 1. See what a question looks like

This command calls the refund tool and says that the client can show questions:

```
curl -sS https://mcp.example.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/call' \
  -H 'Mcp-Name: refund_order' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"refund_order","arguments":{"order_id":1042},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientInfo":{"name":"curl","version":"1"},"io.modelcontextprotocol/clientCapabilities":{"elicitation":{}}}}}'
```

The server sends back a question instead of the refund. We added line breaks, shortened the `requestState` and left out `_meta`:

```
{"jsonrpc":"2.0","id":1,"result":{
  "resultType":"input_required",
  "inputRequests":{"__main__:ask":{"method":"elicitation/create","params":{
    "message":"Refund order 1042 for $58.00?","mode":"form",
    "requestedSchema":{"properties":{},"type":"object"}}}},
  "requestState":"v1.Vxi-ZGQkFyc9..."}}
```

Normally, the client shows the question and then calls the same tool again, with the `requestState` and one of three answers:

| Answer | What it means in the specification | What we did in Claude Code |
| --- | --- | --- |
| `accept` | The user approved | Chose Accept |
| `decline` | The user said no | Chose Decline, which was already selected |
| `cancel` | The user closed the question without choosing | Pressed Esc |

A question can also have fields to fill in. The specification does not allow a form to ask for passwords, API keys or card details. For those, the server sends a link to a page of its own, which is called URL mode.

This is how it works since [the July 2026 version of MCP](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation). Before that, the server sent the question while the tool was still running. Older Python examples do this with `ctx.elicit()`, and with Claude Code 2.1.358 it failed:

```
Cannot send 'elicitation/create': this transport context has no back-channel for server-initiated requests.
```

In Python, use a resolver, as in step 4. It worked with clients on the new and the older versions.

## 2. Call the tool with nobody there

We ran each client the way a script or a nightly job would. For Claude Code that is `claude -p`, with the address of the server in `mcp.json`:

```
{"mcpServers":{"orders":{"type":"http","url":"https://mcp.example.com/mcp"}}}
```

```
claude -p "Refund order 1042 with the refund_order tool." \
  --mcp-config mcp.json --allowedTools mcp__orders__refund_order
```

If Claude cannot connect, [test the server with curl](/blog/how-to-test-an-mcp-server/) first.

Our first server always asked and saved nothing. It was the server from step 4 without the database and without the check for clients that cannot ask. We called it 12 times with `claude -p`, and versions of the step 4 server 32 times:

| Client | Says that it can ask | What the server got |
| --- | --- | --- |
| Claude Code, `claude -p` | Yes | `cancel` after 1 to 5 ms, in 44 of 44 runs |
| Codex, `codex exec` | Yes | `cancel` after 4 and 6 ms, in 2 of 2 runs |
| OpenCode 1.19.6, `opencode run` | No | No answer. The server refused the call |
| OpenAI Agents SDK, LangChain MCP adapters, FastMCP client and Pydantic AI, default settings | No | No answer. The server refused the call |

One of the 44 runs had `--permission-prompts none`. The refusals are from the first server. The server from step 4 gives those clients a text instead. Codex and OpenCode ran with a scripted model that always calls the refund tool. Codex does not run a tool in this mode until you approve that tool in its configuration, so we did that first.

When a client cannot ask and the tool always does, the Python SDK refuses the call. This is part of the error:

```
{"code":-32021,"message":"Client did not declare the form elicitation capability required by resolver '__main__:ask'"}
```

For the other two there is no error. Esc and `claude -p` both send `{"action":"cancel"}`. Our first server told the agent `The user closed the question without answering.` We asked Claude Code (Haiku 5.5) for a line for the job log. All 10 runs wrote that the approval prompt was closed, although no prompt was ever shown:

```
2026-12-29 - Refund for order 1042 not processed: approval prompt was closed without an answer.
```

All 10 runs also ended with exit code 0. A scheduler sees a job that worked, and nobody hears about the refund. Other jobs can [fail just as quietly](/blog/cron-job-not-running/).

An `accept` does not prove that a person was there either. Claude Code has [a hook that answers for the user](https://code.claude.com/docs/en/hooks#elicitation). We set it to accept, and the server called `issue_refund` with nothing on the screen. If a person must approve, send a link to a page of your own through URL mode, and check there who approves. We did not test that.

A `decline` can also come from nobody. We did not test Cursor, but a Cursor support engineer [confirmed in November 2026](https://forum.cursor.com/t/cursor-agent-declares-mcp-form-elicitation-but-declines-every-elicitation-create-without-showing-it/177509) that the Cursor CLI says it can ask, cannot show the question, and answers `decline`.

## 3. Leave the question open

When a person is there but does not answer, Claude Code keeps the question on the screen. We left it open for ten minutes, and the server got nothing in that time.

In a second run we chose Accept after ten and a half minutes. The server refused the answer:

```
{"code":-32602,"message":"Invalid or expired requestState"}
```

By default, the Python SDK accepts an answer for 10 minutes. After the error, Claude Code called the tool again and showed the same question a second time.

On older versions of the protocol, `ctx.elicit()` waits inside the tool. A client that gave up after 10 seconds told the server, and the tool stopped. When we killed a client, only the connection closed, and more than twelve minutes later the tool was still waiting.

## 4. Save the request before you ask

This server saves the request, asks, and calls `issue_refund` only after an `accept`. A `cancel`, a client that cannot ask, a late answer or a lost client all leave the request saved.

It is an example and not a finished payment tool. Know these three things before you add a real payment call:

- It trusts every `accept`, also one from a hook.
- The same approval can arrive twice. We sent an accepted answer a second time, and the server called `issue_refund` again. Send [an idempotency key](/blog/idempotency-key/) made from the order ID, so that your payment API can ignore the repeat.
- A `decline` removes the request. If your users have the Cursor CLI, delete the `db.execute` line under `case DeclinedElicitation():`. Then declined requests stay saved too.

```
import sqlite3
import time
from typing import Annotated

from mcp.server import MCPServer
from mcp.server.mcpserver import (
    AcceptedElicitation,
    Context,
    DeclinedElicitation,
    Elicit,
    ElicitationResult,
    Resolve,
)
from pydantic import BaseModel
from starlette.requests import Request
from starlette.responses import JSONResponse

MAX_WAIT_SECONDS = 30 * 60

mcp = MCPServer("orders")
db = sqlite3.connect("approvals.db", isolation_level=None)
db.execute("CREATE TABLE IF NOT EXISTS waiting (order_id INTEGER PRIMARY KEY, since REAL)")


class Approval(BaseModel):
    pass


def issue_refund(order_id: int) -> None:
    """Call your payment API here, with an idempotency key such as f"refund-{order_id}"."""


async def ask(order_id: int, ctx: Context) -> Elicit[Approval] | None:
    # Saved before asking: a client that goes away never sends an answer.
    db.execute("INSERT OR IGNORE INTO waiting VALUES (?, ?)", (order_id, time.time()))
    client = ctx.client_capabilities
    if client is None or client.elicitation is None:
        return None
    return Elicit(f"Refund order {order_id} for $58.00?", Approval)


@mcp.tool()
async def refund_order(
    order_id: int, answer: Annotated[ElicitationResult[Approval], Resolve(ask)]
) -> str:
    """Refund an order. Asks the user to approve it first."""
    match answer:
        case AcceptedElicitation(data=Approval()):
            issue_refund(order_id)
            db.execute("DELETE FROM waiting WHERE order_id = ?", (order_id,))
            return f"Order {order_id} is refunded."
        case DeclinedElicitation():
            db.execute("DELETE FROM waiting WHERE order_id = ?", (order_id,))
            return f"The refund for order {order_id} was not approved. Nothing was refunded."
        case _:
            return (
                f"Order {order_id} is not refunded. No approval was received, so the refund "
                "is saved and waits for a person. Do not try again in this session."
            )


@mcp.tool()
async def waiting_refunds() -> list[int]:
    """List the orders whose refund waits for a person to approve it."""
    return [row[0] for row in db.execute("SELECT order_id FROM waiting ORDER BY since")]


@mcp.custom_route("/healthz/approvals", methods=["GET"])
async def approvals_health(request: Request) -> JSONResponse:
    count, oldest = db.execute("SELECT count(*), min(since) FROM waiting").fetchone()
    late = count > 0 and time.time() - oldest > MAX_WAIT_SECONDS
    return JSONResponse(
        {"status": "late" if late else "ok", "waiting": count}, status_code=503 if late else 200
    )


if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=9000)
```

Save it as `server.py` and start it. It answers at `http://127.0.0.1:9000/mcp`, only on your own machine.

```
pip install mcp==2.4.1
python server.py
```

Keep the first `case` as it is. Our `ask` returns `None` when the client cannot ask, and the SDK counts that as accepted. With a plain `case AcceptedElicitation():`, the server called `issue_refund`.

In the last 10 of our `claude -p` runs, on exactly this code, `issue_refund` was never called, and all 10 log lines said that the refund is saved and waits for approval. Codex, OpenCode and the four libraries got the same text from the tool. When we stopped Claude Code with `kill -9` while the question was open, the server got no answer, and the request was still saved.

To approve what waits, a person opens Claude Code as usual and asks:

```
List the refunds that wait for approval, then process each one with refund_order.
```

Claude called `waiting_refunds`, then `refund_order`, and the question appeared on the screen. After we chose Accept, the server called `issue_refund` once and nothing was waiting.

If people need more than 10 minutes to answer, or you run more than one process, replace the line `mcp = MCPServer("orders")`:

```
mcp = MCPServer(
    "orders",
    request_state_security=RequestStateSecurity(
        keys=[os.environ["REQUEST_STATE_KEY"]], ttl=3600
    ),
)
```

Import `os`, and add `RequestStateSecurity` to the imports from `mcp.server.mcpserver`. Then generate one key of [at least 32 bytes](https://py.sdk.modelcontextprotocol.io/v2/handlers/multi-round-trip/) and give the same value to every process:

```
export REQUEST_STATE_KEY=$(openssl rand -hex 32)
```

Without a shared key, an answer that reached a second process failed with the error from step 3. With one, it worked. We did not wait the full hour that `ttl=3600` allows.

## 5. Check how long requests wait

A saved request helps only if somebody looks at it. The route at the end of the server tells you when the oldest one has waited too long:

```
curl -sS -w ' %{http_code}\n' http://127.0.0.1:9000/healthz/approvals
```

```
{"status":"ok","waiting":1} 200
{"status":"late","waiting":1} 503
{"status":"ok","waiting":0} 200
```

These are the answers after an unattended run, after the time limit, and after a person approved the refund. We lowered the limit to a few seconds for this test. The server above uses 30 minutes, so choose one that fits how long a customer can wait. A repeated call for the same order keeps the first time.

A job can finish with exit code 0 while a refund still waits. The age of the oldest saved request tells you, even when nobody reads the job's log.

## Get an alert when a request waits too long

The route knows when a request is late, and a check from outside can tell you. The server above listens only on your own machine, so first publish `/healthz/approvals` through your web server. We did not test that part. The route has no login, so it returns a number and no order details. Keep `/mcp` private, because it has no login either.

1. In QuickStatus.dev, click **Add check** and choose **Website or API**.
2. Enter the public URL of `/healthz/approvals`.
3. Set **Up when** to **Status is 200 OK**. A late request answers `503` and a missing route answers `404`, so the check goes down in both cases.

By default a check goes down after 3 failed runs in a row. Free checks run every 5 minutes, so the alert comes 10 to 15 minutes after your limit.

The check only knows about requests that reached your server. If Codex refuses to run the tool, or the job never starts, nothing is saved. For a job that never starts, add a [**Heartbeat** check](/cron-job-monitoring/).

Your nightly agent can finish without an error while a customer still waits for a refund. [Put a free check on your approvals](/pricing/) and get an alert when one waits too long.
