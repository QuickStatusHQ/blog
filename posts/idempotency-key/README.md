---
title: "Idempotency key: how to stop an agent from ordering twice"
seo_title: "Idempotency key: what it is and how AI agents should use it"
description: "An agent can place an order, lose the reply and place it again. See how an idempotency key prevents that, and why the agent should not write the key itself."
section: Monitoring
cover:
  label: "1 key"
  chain:
    steps:
      - { text: "order", state: ok }
      - { text: "timeout", state: fail }
      - { text: "retry", state: ok }
next:
  - slug: mcp-vs-api
    when: "Does my agent need an MCP server?"
  - slug: mcp-elicitation
    when: "Can a person approve the order first?"
  - slug: mcp-code-mode
    when: "My agent places many orders in one script"
date: "2026-12-28"
validated: "2026-12-28"
# Target keyword: idempotency key (secondary: idempotency key header, what is an idempotency key).
# Page one on 2026-12-28: Stripe, MDN, Google Cloud, alekseialeinikov.com, Postmark, Mastercard, morling.dev, Temporal. API and payment guides; in the six we could read, none covers an AI agent repeating a tool call or compares ways to create the key for one.
---

An idempotency key is a unique ID that you send with a request, so that the API can recognize a repeat. If the API supports it, you can send the same order again with the same key and still get one order. Create one key per order in code, and do not ask an AI model to write it.

We built a small orders API on Postgres 16 and an MCP server (`mcp` 2.4.1) that lets an agent use it. Then we made the API save an order and lose the reply, and counted the orders after a retry. The agent ran on two local models, `qwen3:8b` and `llama3.1:8b`.

## 1. See how one order becomes two

We sent an order to our test API. It saved the order and then waited 8 seconds before it answered, so curl gave up after 5. If you repeat this, use a test API of your own, because each request can create a real order:

```
curl -sS -m 5 https://api.example.com/orders \
  -H 'Content-Type: application/json' \
  -d '{"customer":"cust_77","sku":"coffee-1kg","quantity":2}'
```

```
curl: (28) Operation timed out after 5002 milliseconds with 0 bytes received
```

From this side, a saved order and a lost request look the same. We ran the command again and the API answered:

```
{"id":2,"customer":"cust_77","sku":"coffee-1kg","quantity":2}
```

That was order 2. Order 1 was already in the database.

Then we cleared our test database and sent the order with a key, twice:

```
curl -sS -m 5 https://api.example.com/orders \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: 5f0c1d8e' \
  -d '{"customer":"cust_77","sku":"coffee-1kg","quantity":2}'
```

The first request timed out as before. The second returned `"id":1`, and the database held one order.

## 2. Teach your API to recognize a repeat

If the API is not yours, go to step 3. If it is, store the key with the order and let the database refuse a second copy. We tested this on Postgres with its default isolation level, `read committed`:

```
ALTER TABLE orders ADD COLUMN idempotency_key text;
CREATE UNIQUE INDEX orders_idempotency_key ON orders (customer, idempotency_key);
```

Existing orders are not affected: their key is `NULL`, and a unique index allows many of those. On a busy table, use [`CREATE UNIQUE INDEX CONCURRENTLY`](https://www.postgresql.org/docs/16/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY), which does not block new orders while it builds. Then insert each new order like this:

```
INSERT INTO orders (customer, sku, quantity, idempotency_key)
VALUES ('cust_77', 'coffee-1kg', 2, '5f0c1d8e')
ON CONFLICT (customer, idempotency_key) DO NOTHING
RETURNING id, customer, sku, quantity;
```

If a row comes back, the order is new. If nothing comes back, this customer has already used the key, so read that order and return it:

```
SELECT id, customer, sku, quantity FROM orders
WHERE customer = 'cust_77' AND idempotency_key = '5f0c1d8e';
```

Compare it with the request first. The same key with a different order is a mistake in the client, and it should get an error. This is what our API answered:

| Second request | Answer |
| --- | --- |
| Same key, same order | `201` and the first order |
| Same key, different quantity | `422`, `this Idempotency-Key was used for a different order` |
| Same key, different customer | `201` and a new order |
| Same key, while the first request is still running | It waited for the first one, then `201` and the same order |

Do not replace the unique index with a check in your code. We also tried looking for the key first and inserting the order if it was missing. When 20 requests with one key arrived together, that saved up to 7 orders. With the index, it was one order in all 10 rounds.

The key protects only the order itself. If your API charges a card or sends an email after it saves the order, that step needs its own protection. When the next service accepts a key too, pass one on.

## 3. Check the rules of an API that is not yours

The `Idempotency-Key` header is still [an IETF draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/), so APIs differ. We did not test a public one. Look up three things in the documentation:

- **Whether it accepts a key**, and what the header is called.
- **How long it remembers a key.** Stripe's API v1 [can remove a key once it is 24 hours old](https://docs.stripe.com/api/idempotent_requests). After that, the same key starts a new request. If a customer says "try again" two days later, look for the order first.
- **What it answers while the first request is still running.** Our API waited. The IETF draft recommends `409`. If your API uses `409` for this, wait and retry with the same key.

## 4. Decide who creates the key

An agent adds a problem, because the retry may not come from your code. Our tool told the model `The orders API did not answer (ReadTimeout). Try again later.` The order was saved, but in all 60 conversations on `qwen3:8b` the agent reported a problem and told the customer to try again later. One wrote: "The order could not be placed due to a timeout. Please try again later."

The customer then writes "Please try again", and the agent calls the tool a second time. We tried six ways to create the key, with 10 conversations each. After the retry, the same customer came back in a new conversation and ordered the same thing again, this time on purpose. The right numbers are 1 and then 2:

| Who creates the key | Total orders after the retry | Total after the second real order |
| --- | --- | --- |
| Nobody | 2 | 3 |
| The tool, a new one on every call | 2 | 3 |
| The tool, from a hash of the order | 1 | 1, the real order was lost |
| The model | 1 | 1 in 5 conversations, 2 in 5 |
| The server, as the ID of a draft that it saves first | 1 | 2 |
| The server, when the agent asks for a key | 1 | 2 |

The model wrote keys such as `order_coffee_77_2`. It reused them correctly in the retry, but it often wrote the same key for the next real order too. The API returned the old order, and the agent told the customer that the new one was placed. `llama3.1:8b` made this mistake in 2 of 10 conversations. In another one it wrote a new key for the retry and ordered twice.

If you wrote the agent yourself, you can keep the key away from the model. Create it in your code when the customer starts an order, store it with that order, and use it again when the customer says "try again". A new order gets a new key, even if it looks the same. We did not run this version.

## 5. Let the MCP server hand out the key

If other people's agents use [your MCP server](/blog/mcp-vs-api/), you cannot change their code. The last way in the table needs no change on their side, and your MCP server does not have to store anything. It has two tools: `start_order` returns a new key, and `submit_order` places the order with it.

The first version of this server worked with `qwen3:8b`, but `llama3.1:8b` did not use the key it was given. It made one up, such as `start_order` or `None`, in all 10 conversations, and in 7 of them the second real order was lost. So the server now signs each key and refuses any other. The key also makes it safe to retry, so `submit_order` tries 3 times before it reports a problem:

```
import asyncio
import hmac
import os
import secrets

import httpx
from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError

api = httpx.AsyncClient(base_url=os.environ["API_URL"])
SECRET = os.environ["KEY_SECRET"].encode()
mcp = MCPServer("orders")

NOT_CONFIRMED = (
    "The orders API did not confirm the order. Tell the customer that the order is not confirmed yet. "
    "If they want to try again, call submit_order with the same order_key, so that it is not placed twice."
)


def signature(order_id: str) -> str:
    return hmac.new(SECRET, order_id.encode(), "sha256").hexdigest()[:16]


@mcp.tool()
async def start_order() -> str:
    """Get an order key. Call this once for each new order, then call submit_order with the key."""
    order_id = secrets.token_hex(8)
    return order_id + signature(order_id)


@mcp.tool()
async def submit_order(order_key: str, customer: str, sku: str, quantity: int) -> dict:
    """Place an order for a customer.

    order_key: the key from start_order. To retry the same order, send the same key.
    """
    if not hmac.compare_digest(order_key[16:].encode(), signature(order_key[:16]).encode()):
        raise ToolError("Unknown order_key. Call start_order first and use the key it returns.")
    for wait in (0, 1, 2):
        await asyncio.sleep(wait)
        try:
            reply = await api.post(
                "/orders",
                json={"customer": customer, "sku": sku, "quantity": quantity},
                headers={"Idempotency-Key": order_key},
            )
        except httpx.TransportError:
            continue
        if reply.is_success:
            return reply.json()
        if reply.is_client_error:
            raise ToolError(f"The orders API answered {reply.status_code}: {reply.text}")
    raise ToolError(NOT_CONFIRMED)


if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=9000)
```

Save it as `server.py` and change the path and the fields to match your API. The customer is an argument here to keep the example short. In production, take it from the login, so that an agent cannot order for someone else. `KEY_SECRET` can be any long random string, for example from `openssl rand -hex 32`. Keep it the same across restarts, or the server refuses the keys it gave out before.

```
pip install mcp==2.4.1 httpx==0.29.0
API_URL='https://api.example.com' KEY_SECRET='<random string>' python server.py
```

We ran 10 conversations on `qwen3:8b` for each kind of failure. All 30 ended with one order after the retry:

| What the API did | What the agent told the customer first |
| --- | --- |
| Saved the order, timed out once, then worked | The order is placed, in 10 of 10 |
| Saved the order, returned `504` 3 times, then worked | The order is not confirmed yet, in 9 of 10 |
| Saved nothing, returned `503` 3 times, then worked | The order is not confirmed yet, in 10 of 10 |

In the first case the tool's own retry was enough. In the other two, the customer said "Please try again" and the agent sent the same key. The one exception was a copying mistake: the model left out a digit of the key. The server refused it, and the agent asked for a new key before anything was ordered.

The tool stops at any 4xx, so it needs a change if your API answers `409` while an order is in progress.

Be careful with the text of the last error. An earlier version did not retry by itself. After a timeout or a [504](/blog/504-gateway-timeout/), it told the model `The order may already be placed`. In 18 of 20 conversations the agent then told the customer that the order was placed, without checking. Say what is unknown, and say what to tell the customer.

With `llama3.1:8b`, the server refused every made-up key. In 20 conversations no retry created a second order, and no key was used for both real orders. But in 10 of them there was still no order after the retry, because the model wrote the second tool call into its answer as text. Some of those answers even said that the order was placed. [Test your server](/blog/how-to-test-an-mcp-server/) with the models your customers use.

## Watch for slow replies

The key prevents the second order, and a check from outside tells you when your API starts to answer slowly.

1. In QuickStatus.dev, click **Add check** and choose **Website or API**.
2. Enter an API URL that only reads data, such as a product or a test order. A check that sends an order could create real ones.
3. Under **Slow responses**, set **Slow above (ms)** below your tool's timeout. In our test, each request timed out after 5 seconds without a reply, so `3000` leaves some room.

A slow run marks the check **Slow**, not down, and you get an alert after 3 slow runs in a row by default. The check sees only the URL you give it. It cannot tell you that placing an order is slow when reading one is fast, and it does not count duplicate orders.

Customers ask an agent to try again when your API stops answering in time. [Watch your API for free](/pricing/) and get an alert when its replies slow down.
