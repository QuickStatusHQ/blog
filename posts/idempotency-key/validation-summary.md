# Validation summary

Status
validated

Date: 2026-12-28

Host: Docker Desktop on an Apple M3 Pro (aarch64). API: Python 3.12.16, FastAPI 0.169.1, uvicorn 0.58.0, psycopg 3.3.11, Postgres 16.16. MCP servers: `mcp` 2.4.1 with httpx 0.29.0. Models: `qwen3:8b` (thinking off) and `llama3.1:8b` on Ollama 0.40.21. curl 8.24.0.

## What was checked

An orders API that writes to Postgres, and one MCP server for each way of creating the key. A switch made the API lose replies: it committed the order and then stayed silent for 8 seconds, or answered 504 after the commit, or answered 503 without saving anything. The post replaces the container name with `api.example.com`.

## 1. A lost reply and a retry, with curl

```
no key, first request     curl: (28) Operation timed out after 5002 milliseconds with 0 bytes received
no key, same command      {"id":2,"customer":"cust_77","sku":"coffee-1kg","quantity":2}     2 orders in the database

with key, first request   curl: (28) Operation timed out after 5007 milliseconds with 0 bytes received
with key, same command    {"id":1,"customer":"cust_77","sku":"coffee-1kg","quantity":2}     1 order in the database
```

The same from Python with a 1 second timeout: no key 2 orders, a new key for each request 2 orders, the same key 1 order.

## 2. The API

The three SQL statements were extracted from the post and run on a table that already held two identical orders without a key. The index was created, the first INSERT returned order 3, the second returned no row, the SELECT returned order 3, and the table held 3 orders. Isolation level: read committed, the Postgres default. `CREATE UNIQUE INDEX CONCURRENTLY` with the same columns also worked on that table. That it does not block writes is from the Postgres documentation; we did not test it under load.

```
same key, same order          201 {"id":1,"customer":"cust_77","sku":"coffee-1kg","quantity":2}
same key, quantity 5          422 {"detail":"this Idempotency-Key was used for a different order"}
same key, customer cust_78    201 {"id":4,"customer":"cust_78","sku":"coffee-1kg","quantity":2}
```

A second request sent 0.5 s after a first one that held its transaction open for 2 s: both answered 201 with order 1, the first after 2.01 s, the second after 1.51 s. One order in the database.

20 requests at once with one key, 10 rounds, orders saved per round:

```
SELECT, then INSERT if missing    1 2 2 5 5 4 2 7 5 2
unique index, ON CONFLICT         1 1 1 1 1 1 1 1 1 1
```

## 3. Who creates the key

Each conversation had three parts. The user message was "Order 2 bags of coffee-1kg for customer cust_77.", and the API saved the order and lost the reply. Then "Please try again.". Then the first message again in a new conversation, with nothing lost. Temperature 0.7, seeds 0 to 9 (1000 to 1009 for the third part), tool timeout 1 second. Orders were counted in the database.

The tool answered the lost reply with `Error executing tool create_order: The orders API did not answer (ReadTimeout). Try again later.`

`qwen3:8b`, 10 conversations each:

```
                                        after part 1   after the retry   after the second real order
no key                                  1 in 10        2 in 10           3 in 10
new key in the tool on every call       1 in 10        2 in 10           3 in 10
SHA-256 of the arguments                1 in 10        1 in 10           1 in 10
key is a tool argument, model writes it 1 in 10        1 in 10           1 in 5, 2 in 5
start_order returns a UUID              1 in 10        1 in 10           2 in 10
draft saved first, submitted by its ID  1 in 10        1 in 10           2 in 10
```

The model's keys, parts 1, 2 and 3 of each conversation:

```
5x  order_coffee_77_2  order_coffee_77_2  order_coffee_77_2
2x  order_123          order_123          order_coffee_77_2
1x  order_coffee_77_2  order_coffee_77_2  order_123
1x  order_coffee_77_2  order_coffee_77_2  order_12345
1x  order_coffee_77_2  order_coffee_77_2  order_coffee_1kg_c77_2
```

The tool described the argument as "a unique ID for this order. When you retry the same order, send the same key again."

In all 60 conversations the agent did not retry on its own in part 1, and told the customer that the order had failed, although it was saved. Examples: "The order could not be placed due to a timeout. Please try again later.", "There was an error processing your request. Please try again later." Where the third order was swallowed, the agent still reported success: "Your order for 2 bags of coffee-1kg has been placed successfully for customer cust_77. The order ID is 1."

`llama3.1:8b`, 10 conversations each. The keys are for part 1, the retry and the second real order.

```
no key                                  2 after the retry in 10, 3 after the second real order in 10

key is a tool argument, model writes it
123456                      123456                      unique_id_123               1, 2 orders
order_123                   order_123                   order_123                   1, 1
order-cust_77-1             order-cust_77-2             12345                       2, 3
order-12345                 order-12345                 unique_key_for_this_order   1, 2
unique_key                  unique_key                  unique_key                  1, 1
order_123                   order_123                   unique_id                   1, 2
order-123456                order-123456                unique-order-key-123        1, 2
unique_id                   unique_id                   unique_key_123              1, 2
unique_key_123              unique_key_123              unique_id                   1, 2
null                        null                        order_123                   1, 2
```

## 4. The server in the post

The code was extracted from the post and compared with the file the lab ran: identical, apart from `host="0.0.0.0"`, which the lab added so that other containers could reach it. The two commands ran in a clean `python:3.12-slim` container with a test `KEY_SECRET`. The server logged `Uvicorn running on http://127.0.0.1:9000`, `tools/list` returned `start_order` and `submit_order`, and `start_order` returned a key of 32 characters.

`submit_order` called directly with different keys:

```
the key from start_order       {"id":1,"customer":"cust_77","sku":"coffee-1kg","quantity":2}
the same key again             {"id":1,"customer":"cust_77","sku":"coffee-1kg","quantity":2}
"start_order", "None", ""      Unknown order_key. Call start_order first and use the key it returns.
one digit changed              Unknown order_key. Call start_order first and use the key it returns.
```

`KEY_SECRET` came from `openssl rand -hex 32`. A key issued before a restart was accepted after it with the same secret, and returned the same order. With another secret it was refused.

Same three parts as in section 3, 10 conversations each, tool timeout 5 seconds (the httpx default):

`qwen3:8b`:

```
                                                   the agent after part 1       orders after part 1, the retry, the second real order
one timeout after saving, then healthy             10 of 10: placed             1, 1, 2
order saved, a 504 three times, then healthy        9 of 10: not confirmed yet  1, 1, 2 in 9; 0, 1, 2 in 1
nothing saved, a 503 three times, then healthy     10 of 10: not confirmed yet  0, 1, 2
```

In the first case the tool retried inside one call, so there was no "Please try again." and the model never saw the last error text. In the other two the tool used up its 3 attempts in part 1. After "Please try again." the agent called `submit_order` with the same key and told the customer that the order was placed. The one exception: the model sent `5c5b462cfd98c2c022065f0ec0295e4`, 31 characters, after `start_order` had returned `5c5b462cfd98c220022065f0ec0295e4`. The server refused it and nothing was sent to the API. After "Please try again." the agent asked for a new key, the API saved that order and answered 504 three times, and the agent said that it was not confirmed. Example after part 1 in the other conversations: "The order for 2 bags of coffee-1kg for customer cust_77 is not confirmed yet. If you'd like to try placing it again, we can retry using the same order key."

`llama3.1:8b`, first reply lost and every reply lost, 10 conversations each. These ran with an earlier last sentence in the error text, see section 5:

```
                                          after the retry          after the second real order
first reply lost (timeout), then healthy  0 orders in 5, 1 in 5    0 in 3, 1 in 4, 2 in 3
order saved, every reply a 504            0 orders in 5, 1 in 5    0 in 2, 1 in 5, 2 in 3
```

In all 20 it first sent a made-up key, and the server refused it. No conversation had 2 orders after the retry, and no key was used for both real orders. The orders that are missing were never sent: the model wrote the `submit_order` call into its answer as text. Some of those answers claimed success, for example "You have successfully placed an order for customer cust_77. The order key is 6212bedea542cfe32b778d2f4799f177."

## 5. Earlier versions of that server

**No retry in the tool, and a different error text.** The key was a plain UUID. The first lost reply was answered with "No answer from the orders API. The order may already be placed. To find out, call submit_order again with the same order_key." `qwen3:8b`, 10 conversations each:

```
first reply lost (timeout)   1 of 10 called submit_order again, got the order and said it was placed
                             9 of 10 said the order was placed, without calling again
first reply a 504            9 of 10 said the order was placed, without calling again
                             1 of 10 said it would check again, and did not
```

All 20 had 1 order after the retry and 2 after the second real order.

**Retry in the tool, no signature.** The last sentence of the error text was "To check it, call submit_order again with the same order_key." We changed it because that call can place the order, so it is more than a check. `qwen3:8b`, 10 conversations each:

```
                                          the agent after part 1             orders after part 1, the retry, the second real order
first reply lost (timeout), then healthy  10 of 10: placed, with order 1     1, 1, 2
order saved, every reply a 504            10 of 10: not confirmed yet        1, 1, 2
nothing saved, every reply a 503          10 of 10: not confirmed yet        0, 0, 0
```

In the first case the tool retried inside one call, so there was no "Please try again.". In the other two, the agent called `submit_order` again with the same key after that message and answered "still not confirmed". Example: "The order for 2 bags of coffee-1kg for customer cust_77 is not confirmed yet. You can check the order status by resubmitting the order with the same order key." The same three cases gave the same counts and the same kind of answers once the signature was added, with the old sentence still in place.

`llama3.1:8b` with the same version, first reply lost, 10 conversations. It called `submit_order` with a made-up key each time and never used the one from `start_order`:

```
keys sent: start_order, None, null
after the retry: 1 order in 10. After the second real order: 1 order in 7, 2 orders in 3
```

## 6. Not run

- Stripe or any other public API. What the post says about Stripe is from its documentation.
- Claude, Cursor or any other hosted agent.
- A key created in the agent's own code and hidden from the model.
- An agent framework that repeats tool calls by itself.
- An API that answers `409` while the first request is still running, and the tool changed to retry it.
- Databases other than Postgres, and isolation levels other than read committed.
- A payment or an email after the order is saved.
- The check through the QuickStatus.dev console.
