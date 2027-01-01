---
title: "MCP code mode: when the script fails halfway"
seo_title: "MCP code mode: what it is, and when a script fails"
description: "In MCP code mode, an agent writes one script instead of calling tools one by one. See what a stopped script leaves behind, and which fix worked for us."
section: Monitoring
cover:
  label: "2 of 5"
  chain:
    steps:
      - { text: "script", state: ok }
      - { text: "orders", state: ok }
      - { text: "error", state: fail }
next:
  - slug: idempotency-key
    when: "The reply was lost. Is the order saved?"
  - slug: mcp-elicitation
    when: "A person must approve the action"
  - slug: microvm-vs-container
    when: "Where should the agent's code run?"
date: "2026-12-30"
validated: "2026-12-30"
# Target keyword: mcp code mode (secondary: code mode mcp).
# Page one on 2026-12-28: Cloudflare (blog and docs), FastMCP docs, dev.to, the UTCP repo on GitHub, a forum thread, StackOne, Speakeasy. Mostly about saving tokens; in the pages we could read, none shows a script that stops after some of its calls went through.
---

In MCP code mode, an agent writes one script that calls the tools, instead of calling them itself one by one. When our script stopped halfway, the orders it had already placed stayed in the database, and the error did not mention them. When the customer asked to try again, the agent ran the whole script again and ordered two products twice.

We put a small orders API behind an MCP server in code mode, using FastMCP 4.2.12. We stopped scripts in different ways and counted the orders that were saved, then ran the main cases again on Cloudflare's package, `@cloudflare/codemode` 0.5.11. After that, a local model, `qwen3:8b`, placed the orders itself, and we tried three ways to stop it from ordering twice. Only one of them got every order right in our test.

## 1. Check that you need code mode

An MCP server normally lists every tool with its description and parameters. In code mode it lists a few fixed tools. In FastMCP they are `search`, `get_schema` and `execute`. We connected three public servers (GitHub, Playwright and filesystem) and counted the tokens in that list with the `o200k_base` tokenizer:

| | Tools in the list | Tokens in the list |
| --- | --- | --- |
| Connected normally | 65 | 11,213 |
| Behind code mode | 3 | 533 |

That is only the list. A whole conversation can still cost more. Our agent in step 3 had one small tool. It used 3,459 input tokens per conversation on average in code mode, where it also got longer instructions, and 1,728 with normal tools.

## 2. See what a stopped script leaves behind

We gave this script to the `execute` tool. It orders five products:

```
results = []
for sku in ["coffee", "sugar", "tea", "milk", "cups"]:
    order = {"customer": "cust_77", "sku": sku, "quantity": 1}
    saved = await call_tool("create_order", order)
    results.append(saved["id"])
return results
```

We made the API refuse the tea. The agent got this error:

```
Error calling tool 'execute': Exception: call_tool('create_order') failed: The orders API answered 503
```

The coffee and the sugar were already ordered, and nothing in the error says so. The other errors do not mention the saved orders either:

| What stopped the script | What the agent gets | Orders saved |
| --- | --- | --- |
| The API refused the third order | `The orders API answered 503` | 2 of 5 |
| Five calls at the same time, one refused | `The orders API answered 503` | 4 of 5 |
| A mistake in the last line of the script | `TypeError: can only concatenate str (not "list") to str` | 5 of 5 |
| A time limit of 1 second on the server | `Execution exceeded the wall-clock limit` | 2 of 5, and 3 when we counted again 1.5 seconds later |
| More calls than the default limit of 50 | `Tool call limit exceeded` | 50 of 60 |
| A missing `await` before `call_tool`, 8 runs | No error. The answer is `["<coroutine ...>", ...]` | 0 to 3 of 5 |

In the third row all the work is done, and the agent hears that it failed. In the last row it hears of no error, but orders are missing.

Cloudflare's package saved the same number of orders in the first four rows. Without `await` it returned an error and saved nothing, in 3 of 3 runs.

## 3. Watch what the agent does next

Next, `qwen3:8b` got the request for the five products. In code mode we also told it the name of the order tool and how to call it from a script, so this tests the retry and not the search for a tool. The API refused the tea again. Then the API was repaired, and the customer wrote "Please try again."

| | Orders before the retry | Orders after the retry |
| --- | --- | --- |
| Normal tools | 4 | 5, one of each product |
| Code mode | 2 | 7, coffee and sugar twice |

We ran 10 conversations with each server, and all 10 ended the same way. With normal tools, the agent saw one answer per product, and it ordered only the tea again. In code mode it saw one error, told the customer that the orders API was unavailable, and later ran the whole script again. It never mentioned the extra orders.

This is one small model, and it wrote the same script every time. A larger model may be more careful, but it gets the same error.

We also added a sentence to the description of `execute`: put each change in its own `try`/`except`, and return what worked. The model ignored it, and all 10 conversations ended with 7 orders. When we wrote such a script by hand, it saved four orders and named the tea as the one that failed.

## 4. Put orders that belong together into one tool

This fix worked in our test. The script makes one call, and that call saves all the orders or none. Your API has to support that, for example with one database transaction. Ours did, at `/orders/batch`.

An error does not always mean that nothing was saved. A lost reply or an empty answer can hide an order that went through. So the server below says "saved nothing" only for the answers in `SAVED_NOTHING`, and "it may have worked" for every other problem. Our API sends `503` when it refuses an order. Add other answers only if your API saves nothing when it sends them:

```
import os

import httpx
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
from fastmcp.experimental.transforms.code_mode import CodeMode
from pydantic import BaseModel

SAVED_NOTHING = {503}
CHECK = "It may have worked, so check before you repeat this call"

api = httpx.AsyncClient(base_url=os.environ["API_URL"])
mcp = FastMCP("orders", transforms=[CodeMode(wall_clock_timeout_secs=30)])


async def send(path: str, body: dict):
    answer = "No usable reply from the orders API"
    try:
        reply = await api.post(path, json=body)
        answer = f"The orders API answered {reply.status_code}"
        if reply.status_code not in SAVED_NOTHING:
            return reply.raise_for_status().json()
    except (httpx.HTTPError, ValueError) as error:
        raise ToolError(f"{answer}. {CHECK}") from error
    raise ToolError(f"{answer}. This call saved nothing")


class Line(BaseModel):
    sku: str
    quantity: int


@mcp.tool
async def create_orders(customer: str, lines: list[Line]) -> list[dict]:
    """Create one order per line, or none at all if any line fails."""
    orders = [line.model_dump() for line in lines]
    return await send("/orders/batch", {"customer": customer, "lines": orders})


if __name__ == "__main__":
    mcp.run(transport="http", port=9000)
```

Save it as `server.py`, and change the path and the fields to match your API:

```
pip install "fastmcp[code-mode]==4.2.12" httpx==0.29.0
API_URL='https://api.example.com' python server.py
```

We ran the conversations from step 3 again with this server. In all 10 there were no orders before the retry and 5 after it, one of each product.

A reply can still get lost. We let the API save all five orders and then answer `504`. The script stopped with this error:

```
The orders API answered 504. It may have worked, so check before you repeat this call
```

This server has no tool for that check. [An idempotency key](/blog/idempotency-key/) makes it safe to send the same request again. We did not test one inside a script.

## 5. Tell the agent what the script already did

Sometimes the calls go to different systems, and no single call can cover them. The server still sees every call that a script makes, so it can add them to the error. Put this in the same `server.py`, above `api = `:

```
import json
from contextvars import ContextVar

from fastmcp.server.middleware import Middleware

script_calls: ContextVar[list | None] = ContextVar("script_calls", default=None)

STOPPED = (
    "The script stopped. These are all the calls it made, and they are not undone. "
    "Do not repeat a call that is done. Check any other call before you repeat it, "
    "unless its error says that it saved nothing. "
    "Calls that are not in this list did not run:"
)


class ReportCalls(Middleware):
    """When a script stops with an error, tell the model what its calls did."""

    async def on_call_tool(self, context, call_next):
        calls = script_calls.get()
        if calls is None:
            return await self.run_script(context, call_next)
        call = {
            "tool": context.message.name,
            "arguments": context.message.arguments,
            "status": "unknown",
        }
        calls.append(call)
        try:
            result = await call_next(context)
        except ToolError as error:
            call.update(status="error", error=str(error))
            raise
        call.update(status="done", result=result.structured_content)
        return result

    async def run_script(self, context, call_next):
        calls = []
        token = script_calls.set(calls)
        try:
            return await call_next(context)
        except ToolError as error:
            if not calls:
                raise
            made = "\n".join(json.dumps(call) for call in calls)
            raise ToolError(f"{error}\n{STOPPED}\n{made}") from error
        finally:
            script_calls.reset(token)
```

Then add `middleware=[ReportCalls()]` to `FastMCP(...)`. We tested it with a tool that saves one order per call. It replaces `create_orders`:

```
@mcp.tool
async def create_order(customer: str, sku: str, quantity: int) -> dict:
    """Create an order for one product."""
    order = {"customer": customer, "sku": sku, "quantity": quantity}
    return await send("/orders", order)
```

Now the same failure looks like this. We shortened the lines:

```
Error calling tool 'execute': ... The orders API answered 503. This call saved nothing
The script stopped. These are all the calls it made, and they are not undone. ...
{... "sku": "coffee" ..., "status": "done", "result": {"id": 1, ...}}
{... "sku": "sugar" ..., "status": "done", "result": {"id": 2, ...}}
{... "sku": "tea" ..., "status": "error", "error": "The orders API answered 503. ..."}
```

This stopped the extra orders, but it did not finish the job. In all 10 conversations the agent ordered only the tea again. The milk and the cups were never ordered, although the report says that calls outside the list did not run. In 6 of the 10, the agent told the customer that all five products were ordered. Only one said that the milk and the cups were still missing.

So do not trust the agent's summary. Compare the saved orders with the request before you call the job done.

Four things to know before you use it:

- **Set the time limit below your client's.** FastMCP has no limit on the total time by default, so the server above sets 30 seconds. When our client gave up first, it got no report at all.
- **`unknown` means that the call was still running when the script stopped.** In our test that order was saved anyway. An `error` can hide a saved order too, so the report asks the agent to check everything that is not `done`, unless the error says that nothing was saved.
- **It repeats results.** One of our scripts read 20 pages and then stopped. The error grew from 74 to 42,110 characters. Leave `result` out for tools that only read.
- **It reports only errors.** A script without `await` still ends without one, so let your scripts return the new order IDs.

Cloudflare's own runtime can [undo calls](https://developers.cloudflare.com/agents/api-reference/codemode/) if you write a `revert` function for each tool. We did not test that.

## 6. Keep approvals out of scripts

Some tools [ask a person first](/blog/mcp-elicitation/), such as a refund. In FastMCP, a script cannot pass that question on. We called the same refund tool both ways. As a normal tool it asked, and the refund went through. From a script nobody was asked, nothing was refunded, and the agent got this:

```
call_tool('refund') failed: the tool asked the client for input (input_required), which execute() cannot carry; call the tool directly so the client can answer
```

That is a safe way to fail, but the agent cannot follow the advice, because `refund` is not in its list of tools. You could offer such a tool from a second server without code mode. We did not test that setup.

When a script stops, assume that some of its calls went through. Give the agent one call that saves everything or nothing, and when a reply is lost, check what was saved before anyone tries again.

## Get an alert when the API behind the scripts is down

A check from outside cannot see a mistake in a script, but it can tell you when the server or the API behind it is down.

You need one check for each. When we turned the orders API off, the MCP server still answered `200` and listed its three tools, so a check on the server alone stayed up.

1. In QuickStatus.dev, click **Add check** and choose **MCP server**. Enter the URL of your MCP server.
2. Under **Expected tools**, enter `execute`. Your own tools, such as `create_order`, are no longer in the list, so a check that still expects them goes down.
3. Add a second check, choose **Website or API**, and enter a health URL of the API that your tools call.

The MCP check lists the tools and never runs a script. The server above listens only on your own machine and has no login, so add a login before you publish it. The check can send its header under **Authorization**. We did not test a published server.

By default a check goes down after 3 failed runs in a row. Free checks run every 5 minutes.

An agent should not be the first to find out that your orders API is down. [Put a free check on it](/pricing/) and get an email instead.
