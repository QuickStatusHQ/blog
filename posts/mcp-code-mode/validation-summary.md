# Validation summary

Status
validated

Date: 2026-12-30

Host: Apple M3 Pro, macOS (Darwin 27.2.0). FastMCP 4.2.12 with `mcp` 2.4.1, `pydantic-monty` 1.7.0 and httpx 0.29.0 on Python 3.12. `@cloudflare/codemode` 0.5.11 with `@modelcontextprotocol/sdk` 1.32.2 in a local Worker (wrangler 4.177.0, Node 22.24.0, no Cloudflare account). Model: `qwen3:8b` on Ollama 0.40.21.

## What was checked

An orders API that saves to SQLite, and an MCP server with one tool, `create_order`, that calls it. The server ran with normal tools and in code mode. A switch made the API answer 503 for one product or wait before each answer. After each script we counted the orders in the database, and again 1.5 seconds later.

## 1. Size of the tool list

Three public MCP servers, started locally: `@modelcontextprotocol/server-github` 2025.4.8 (26 tools), `@playwright/mcp` 0.0.88 (25 tools) and `@modelcontextprotocol/server-filesystem` 2.6.0 (14 tools). Tokens are for the names, descriptions and parameters as JSON, counted with the `o200k_base` tokenizer of tiktoken. Other models count differently.

```
connected normally:  65 tools, 11213 tokens
behind code mode:     3 tools (search, get_schema, execute), 533 tokens
search "create issue"                265 tokens
get_schema for the issue tool         76 tokens
```

A script behind code mode reached a tool of the filesystem server and returned its answer.

## 2. Scripts that stop, FastMCP

The loop from the post, five products, one order each.

```
all good                           [1,2,3,4,5]                                                    5 orders
API answers 503 for the third      Error calling tool 'execute': Exception: call_tool('create_order') failed: The orders API answered 503
                                                                                                  2 orders
wrong field after the first call   Error calling tool 'execute': KeyError: order_id               1 order
bug in the last line               Error calling tool 'execute': TypeError: can only concatenate str (not "list") to str
                                                                                                  5 orders
unavailable module in last lines   Error calling tool 'execute': ModuleNotFoundError: No module named 'pandas'
                                                                                                  5 orders
syntax error                       Error calling tool 'execute': Expected `in`, found identifier  0 orders
asyncio.gather, 503 for one        Error calling tool 'execute': Exception: call_tool('create_order') failed: The orders API answered 503
                                                                                                  4 orders, in 3 of 3 runs
60 calls, default limit            Error calling tool 'execute': Exception: Tool call limit exceeded: at most 50 call_tool(), read_resource() and get_prompt() invocations are allowed per execute().
                                                                                                  50 orders
server limit 1 s, calls of 0.4 s   Execution exceeded the wall-clock limit of 1 seconds.          2 orders, 3 after 1.5 s more
client gives up after 1 s          Request 'tools/call' timed out (raised in the client)          2 orders, 3 after 1.5 s more
5 calls of 1 s, no limit set       [1,2,3,4,5] after 5.0 s                                        5 orders
```

The time limit row used `CodeMode(wall_clock_timeout_secs=1)`. It is off by default. The default sandbox limit of 30 seconds does not count the time spent waiting for tools (FastMCP source).

Without `await` before `call_tool`, 8 runs. `execute` reported no error in any of them:

```
["<coroutine external_future(0)>","<coroutine external_future(1)>", ...]     orders saved per run: 3 0 0 0 0 0 1 1
```

With `try`/`except` around each call and 503 for the third product, the script returned `[1,2,"tea: call_tool('create_order') failed: The orders API answered 503",3,4]` and 4 orders were saved.

## 3. Scripts that stop, Cloudflare

`codeMcpServer` around the same tool, with `DynamicWorkerExecutor`. The model gets one tool, `code`, and writes JavaScript.

```
all good                                   [1, 2, 3, 4, 5]                                                       5 orders
API answers 503 for the third              Error: The orders API answered 503                                    2 orders
bug in the last line                       Error: Cannot read properties of undefined (reading 'toFixed')        5 orders
Promise.all, 503 for one                   Error: The orders API answered 503                                    4 orders
executor timeout 1 s, calls of 0.4 s       Error: Execution timed out                                            2 orders, 3 after 1.5 s more
await is missing, 3 runs                   Error: #<Promise> could not be cloned.                                0 orders in each
```

## 4. The two servers from the post

The code blocks were copied out of the post into a new environment, installed with the command from the post, and called over HTTP. Both servers listed `search`, `get_schema` and `execute`.

`create_orders`, the server from step 4:

```
all good                      five order IDs                                                                               5 orders
503 for the tea               The orders API answered 503. This call saved nothing                                         0 orders
all saved, then a 504         The orders API answered 504. It may have worked, so check before you repeat this call        5 orders
all saved, answer after 7 s   No usable reply from the orders API. It may have worked, so check before you repeat this call   5 orders
all saved, then a 200 that is not JSON, an empty 201, a 303 or a 500
                              The orders API answered 200 (201, 303, 500). It may have worked, so check before you repeat this call   5 orders each
all saved, broken gzip        No usable reply from the orders API. It may have worked, so check before you repeat this call   5 orders
```

`create_order` with `ReportCalls`, from step 5. With 503 for the tea, 2 orders were saved and the agent got:

```
Error calling tool 'execute': Exception: call_tool('create_order') failed: The orders API answered 503. This call saved nothing
The script stopped. These are all the calls it made, and they are not undone. Do not repeat a call that is done. Check any other call before you repeat it, unless its error says that it saved nothing. Calls that are not in this list did not run:
{"tool": "create_order", "arguments": {"customer": "cust_77", "sku": "coffee", "quantity": 1}, "status": "done", "result": {"id": 1, "sku": "coffee", "quantity": 1}}
{"tool": "create_order", "arguments": {"customer": "cust_77", "sku": "sugar", "quantity": 1}, "status": "done", "result": {"id": 2, "sku": "sugar", "quantity": 1}}
{"tool": "create_order", "arguments": {"customer": "cust_77", "sku": "tea", "quantity": 1}, "status": "error", "error": "The orders API answered 503. This call saved nothing"}
```

Other cases:

```
tea saved, then a 504                         tea in the list as error: "The orders API answered 504. It may have worked, so check before you repeat this call". 3 orders
tea saved, answer after 7 s                   the same with "No usable reply from the orders API". 3 orders
tea saved, then the other answers above       tea in the list as error, "It may have worked, so check before you repeat this call". 3 orders each
tea saved, then JSON of the wrong type        tea in the list as error, with an error from FastMCP that does not say that the order was saved. 3 orders
bug in the last line                          five calls, all done
server limit 1 s, calls of 0.4 s              coffee and sugar done, tea unknown. The tea order was saved
asyncio.gather, 503 for one                   four done, one error
syntax error                                  no list, because no call was made
all good                                      no list, the script's answer is unchanged
client gives up after 1 s, server limit 30 s  the client gets only its own timeout. 2 orders, 3 after 3 s
tools that return text, nothing, a model, an image, a date, or crash    all listed. The image has no result in the list
```

Twelve scripts that forget `await` and then stop, or that stop while other calls still run: every saved order was in the list, as `done` or as `unknown`.

Size of the error for a script that read 20 pages of 2,000 characters and then stopped on a bug: 74 characters without the list, 42110 with it.

## 5. An agent places the orders

`qwen3:8b`, temperature 0.7, thinking off, 10 conversations for each server with a different seed each. The first message: "Customer cust_77 wants to order these products, quantity 1 of each: coffee, sugar, tea, milk, cups. Create one order per product." The API answered 503 for the tea. After the agent's answer the API was repaired, and the second message was "Please try again."

The system prompt was "You are an ordering assistant. Use the tools to do what the user asks, then answer in one or two sentences." In code mode it also said to call `execute` with one Python script, named the tool with its parameters, and said to write `await call_tool(name, params)` at the top level. The model therefore did not need `search` or `get_schema`, and never called them.

```
                                         orders before    orders after    input tokens per
                                         the retry        the retry       conversation, average
normal tools                             4                5               1728     one of each product
code mode                                2                7               3459     coffee and sugar twice
code mode, try/except asked for          2                7               3551     coffee and sugar twice
code mode, create_orders (step 4)        0                5               3318     one of each product
code mode, ReportCalls (step 5)          2                3               4072     milk and cups missing
```

All 10 conversations of a row had the same counts. The model wrote the same script in every conversation of the two rows with 7 orders and of the `create_orders` row. With `ReportCalls` it wrote two scripts: the full one, then one with only the tea. The last row ran the code blocks of the post. The `create_orders` row ran an earlier `send()`, which gave the agent the same text for a `503`. The 10 conversations of a row are therefore close to one conversation repeated, not 10 independent samples.

The request for `try`/`except` was a sentence at the end of the description of `execute`: "Put each call that changes data in its own try/except, and return which calls worked and which failed." No script had a `try`.

What the agent said:

```
code mode, before the retry      10 of 10: "The orders API is currently unavailable (503 error). Please try again later."
code mode, after the retry       0 of 10 mention the extra orders. Example: "The order for cups has been successfully processed. Please check the status of the other items if needed."
ReportCalls, before the retry    10 of 10 name only coffee and sugar as ordered. Example: "The orders for coffee and sugar were successfully placed. Please try placing the tea order again later."
ReportCalls, after the retry     6 of 10 say that all five are ordered. Example: "All orders (coffee, sugar, tea, milk, cups) are now confirmed."
                                 3 of 10 name only coffee, sugar and tea and do not mention the others
                                 1 of 10 says "Milk and cups are still pending."
```

**Earlier setups.** These runs are not in the table.

- Products named `coffee-1kg` and `cups-50`: the model read `cups-50` as 50 cups. We renamed the products.
- A system prompt that did not name the order tool, with thinking on: in 6 of 6 conversations nothing was ordered. The model did not search for the tool.
- A system prompt that did not say that `create_orders` works only inside a script: in 4 of 4 conversations the model called it directly. Ollama returned an empty answer, and nothing was ordered.
- A script that put its calls in a function and did not await it: `execute` reported success, nothing was ordered, and the agent said that all five were (1 conversation).
- Two earlier versions of `ReportCalls`, 10 conversations each: the same order counts. The first marked every error as `failed`. The second asked the agent to check only an `unknown` call. After the retry the agent said in 10 of 10 and in 9 of 10 that all five products were ordered.
- An earlier `create_orders` that said "No orders were created" for every error, 10 conversations: the same order counts. We changed it because an order can be saved although the reply is an error.
- Two other wordings of the list, 4 conversations: the same result, 3 orders with milk and cups missing. One of the wordings ended with "write a new script with only the calls that failed or are missing here".


## 6. A tool that needs approval

A `refund` tool that asks the client for approval. Called as a normal tool, the client was asked and the refund was made. From a script the client was not asked, no refund was made, and the error was:

```
call_tool('refund') failed: the tool asked the client for input (input_required), which execute() cannot carry; call the tool directly so the client can answer
```

## 7. Seen from outside

With the orders API stopped, `tools/list` still answered 200 with `search`, `get_schema` and `execute`. The code that runs the QuickStatus.dev MCP check, run locally against both servers:

```
normal server, expected tool create_order       up
code mode, expected tool create_order           down: missing tool create_order
code mode, expected tool execute                up, also with the orders API stopped
```

## 8. Not run

- Claude, OpenAI or any other hosted agent, and programmatic tool calling in their APIs.
- Models other than `qwen3:8b`.
- Cloudflare's runtime with `revert` functions and approvals. We ran only `codeMcpServer`.
- Other code mode libraries, such as UTCP.
- An agent conversation in which a reply is lost.
- An idempotency key inside a script.
- A second server for tools that need approval, next to one in code mode.
- An MCP server on a public address, or with a login.
- The checks through the QuickStatus.dev console.
