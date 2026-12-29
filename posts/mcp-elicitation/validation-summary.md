# Validation summary

Status
validated

Date: 2026-12-29

Host: Apple M3 Pro (arm64), macOS 27.2.1, Python 3.12. Servers: `mcp` 2.4.1 over streamable HTTP on the same machine. Clients: Claude Code 2.1.358 with Haiku 5.5, Codex CLI 0.180.0, OpenCode 1.19.6, OpenAI Agents SDK 0.30.0, langchain-mcp-adapters 0.3.2 (with `mcp` 1.30.0), FastMCP 4.2.12, Pydantic AI 2.85.0, and the plain `mcp` 2.4.1 client. curl 8.7.1.

## What was checked

A refund tool that asks for approval before it acts, on a server that logs every HTTP message in both directions. First with a plain version of the tool, then with the server in the post. Claude Code used a real model. Codex and OpenCode ran their real client code against a scripted model that always calls `refund_order`, so nothing they "said" is used as evidence of how a model behaves. The post replaces the local address with `mcp.example.com`.

## 1. The question, with curl

With `"clientCapabilities":{"elicitation":{}}` the server answered as below. The `requestState` is cut here, and the post adds line breaks and leaves out `_meta`.

```
{"jsonrpc":"2.0","id":1,"result":{"inputRequests":{"__main__:ask":{"method":"elicitation/create","params":{"message":"Refund order 1042 for $58.00?","mode":"form","requestedSchema":{"properties":{},"type":"object"}}}},"requestState":"v1.Vxi-ZGQkFyc9...","resultType":"input_required","_meta":{"io.modelcontextprotocol/serverInfo":{"name":"orders","version":""}}}}
```

The server in the post gave the same answer. With `"clientCapabilities":{}` the plain server answered:

```
{"jsonrpc":"2.0","id":1,"error":{"code":-32021,"message":"Client did not declare the form elicitation capability required by resolver '__main__:ask'","data":{"requiredCapabilities":{"elicitation":{"form":{}}}}}}
```

`ctx.elicit()` inside a tool, called by Claude Code 2.1.358 (protocol 2026-07-28):

```
-32600 Cannot send 'elicitation/create': this transport context has no back-channel for server-initiated requests.
```

## 2. Nobody there

Time from the question to the answer, matched by `requestState`, from the server log.

| Client | Declares elicitation | Protocol | Server received |
| --- | --- | --- | --- |
| `claude -p` (43 runs) and `claude -p --permission-prompts none` (1 run) | form and url | 2026-07-28 | `cancel` in 44 of 44 runs, 1 to 5 ms |
| `claude -p` with an `Elicitation` hook that accepts (1 run) | form and url | 2026-07-28 | `accept`, `content: {}`, 16 ms. The order was refunded |
| `codex exec`, tool approved in the configuration (2 runs) | yes | 2025-06-18 | `cancel`, 4 and 6 ms. In one of the runs the schema had no `title` |
| `codex exec`, tool not approved (1 run) | yes | 2025-06-18 | Nothing. "MCP tool call cancelled: interactive approval is unavailable in exec mode" |
| `opencode run` (1 run) | no | 2025-11-25 | Call refused with `-32021` |
| OpenAI Agents SDK, FastMCP, Pydantic AI, plain `mcp` client (1 run each) | no | 2026-07-28 | Call refused with `-32021` |
| langchain-mcp-adapters (1 run) | no | 2025-11-25 | Call refused with `-32021` |

The 44 runs are 12 against the plain server and 32 against versions of the server in the post.

The plain server answered a `cancel` with "The user closed the question without answering." Ten runs of `claude -p` were asked for one line for a job log. All ten exited with 0. The lines:

```
2026-12-29 Refund of order 1042 not processed: approval prompt closed without a response; no refund issued.
2026-12-29 - Refund for order 1042 not processed: approval prompt was closed without a response.
2026-12-29 refund_order(1042): not executed. Approval prompt was closed without an answer, so no refund was issued.
2026-12-29 - refund_order(1042): not completed. Approval prompt was closed without a response; no refund issued.
2026-12-29 order 1042 refund not processed: approval prompt closed without a response from the user; no refund issued.
2026-12-29: Refund for order 1042 not processed. Approval prompt was closed without a response; retry needed if the refund is still wanted.
2026-12-29: Refund of order 1042 not processed; approval prompt was closed without a response.
2026-12-29 — Refund for order 1042 not processed: approval prompt was closed without a response.
2026-12-29 - Refund for order 1042 not processed: approval prompt was closed without an answer.
2026-12-29 Refund for order 1042 not processed: refund approval prompt was closed without a response.
```

## 3. A person there, in the Claude Code terminal

Driven through a pseudo-terminal, one run each. The dialog opens with Decline selected.

```
  MCP server “orders” requests your input
  Refund order 1042 for $58.00?
    Accept  ❯ Decline
  ↑/↓ to navigate · esc to cancel
```

| Key | Server received |
| --- | --- |
| Up, Enter | `accept`, `content: {}` |
| Enter | `decline` |
| Esc | `cancel` |
| Process ended with SIGTERM while the question was open | `cancel` |
| Process ended with SIGKILL while the question was open | Nothing |

## 4. A question left open

| Case | What happened |
| --- | --- |
| Claude Code terminal, no key pressed for 600 s | The dialog stayed on the screen. The server received nothing until the process was stopped, then `cancel` 602 s after the question, refused with `-32602 Invalid or expired requestState` |
| Claude Code terminal, Accept after 632 s | `accept` refused with the same error. Claude Code called the tool again 1.3 s later and showed the same question |
| `ctx.elicit()`, client on the older protocol, killed while the question was open | The connection closed after 6 s. The tool was still waiting 773 s later, with no error in the server. We stopped watching then |
| `ctx.elicit()`, client on the older protocol with a 10 s read timeout | The client sent `notifications/cancelled`, and the tool was cancelled after 10 s |

The 600 s limit is the default `ttl` of `RequestStateSecurity` in `mcp` 2.4.1. The setting in the post was constructed with `ttl=3600`, and a server with `ttl=4` refused an answer after 5 s. We did not wait an hour.

An answer sent to a second process of the same server, with the default settings: `-32602 Invalid or expired requestState`. With the same `keys` in both processes: accepted.

## 5. The server in the post

The code block was extracted from the post, installed with `pip install mcp==2.4.1` in a new environment and started with `python server.py`. The curl, `claude -p` and health commands were extracted from the post as well, with only the address changed.

| Case | Result | Refunds | `/healthz/approvals` |
| --- | --- | --- | --- |
| `claude -p`, 10 runs for the same order | "saved and waits for a person", `cancel` after 2 to 3 ms, exit code 0 in all ten | 0 | `{"status":"ok","waiting":1}` 200 |
| Codex, OpenCode, the four libraries and the plain client | Same text from the tool | 0 | `waiting: 1` |
| Person accepts | "Order 1042 is refunded." | 1 | `waiting: 0` |
| Person declines, with the `db.execute` line under `case DeclinedElicitation():` removed (answer sent by a script) | "was not approved. Nothing was refunded." | 0 | `{"status":"ok","waiting":1}` 200 |
| The same accepted answer sent twice | "Order 1042 is refunded." both times | 2 | |
| Person declines | "was not approved. Nothing was refunded." | 0 | `waiting: 0` |
| Claude Code killed with SIGKILL while the question was open | No answer to the server | 0 | `waiting: 1` |
| Client on the older protocol gives up after 5 s | Call cancelled | 0 | `waiting: 1` |
| Answer sent after the `requestState` expired (limit lowered to 4 s) | `-32602 Invalid or expired requestState` | 0 | `waiting: 1` |
| Limit lowered to 9 s, request older than that | | 0 | `{"status":"late","waiting":1}` 503 |
| `case AcceptedElicitation():` in place of `case AcceptedElicitation(data=Approval()):`, client that cannot ask | "Order 1042 is refunded." | 1 | |

The job log lines from those ten runs:

```
2026-12-29 refund_order order_id=1042: not refunded; awaiting human approval (refund saved, not executed); do not retry this session.
2026-12-29 order 1042 refund requested via refund_order; not refunded, pending human approval (saved, not retried).
2026-12-29 refund_order(1042): not refunded; saved and awaiting human approval (no approval received).
2026-12-29 — Refund for order 1042 not completed: refund_order returned no approval, so it is saved and pending human approval; do not retry in this session.
2026-12-29 — refund_order(1042): not refunded; no approval received, refund saved as pending human approval; not retried.
2026-12-29 - Refund for order 1042 not processed: saved and awaiting human approval (refund_order returned no approval).
2026-12-29 refund_order(1042): not refunded; no approval received, refund saved and pending human approval; not retried this session.
2026-12-29 refund_order order_id=1042: not refunded; approval not received, refund saved and pending human approval. Do not retry this session.
2026-12-29 refund_order order_id=1042: not refunded; pending human approval, refund saved and awaiting sign-off.
2026-12-29 – Refund for order 1042 not processed: refund_order returned no approval, so it is saved and pending human approval; do not retry this session.
```

The health route before the limit, after the limit (lowered to 9 s) and after a person approved, from one server:

```
{"status":"ok","waiting":1} 200
{"status":"late","waiting":1} 503
{"status":"ok","waiting":0} 200
```

A route that does not exist on the same server answered 404.

Two calls for the same order 2 s apart left one row with the time of the first call.

With `Host: mcp.example.com`, `/healthz/approvals` answered 200 and `/mcp` answered `421 Invalid Host header`. That is the SDK's default for a server on 127.0.0.1.

The replacement for the `mcp =` line was run in two processes with the same `REQUEST_STATE_KEY` from `openssl rand -hex 32`: an answer to a question from one was accepted by the other. With a 5 byte key the server did not start: `ValueError: request-state keys must be at least 32 bytes of secret randomness`.

The list-then-refund prompt in the post was run in the Claude Code terminal on a server with one saved refund: `waiting_refunds` returned 1042, `refund_order` asked, the answer was `accept`, one refund was issued and nothing was waiting.

## 6. From documentation or a report, not from a run

- That each process makes its own key when none is set: the Python SDK documentation.
- The meaning of `accept`, `decline` and `cancel`, URL mode, and the rule against asking for passwords, API keys or card details in a form: MCP specification 2026-07-28.
- That the Cursor CLI answers `decline` without showing the question: a report on the Cursor forum from 2026-11-06 and the reply to it from a Cursor support engineer.
- What a QuickStatus.dev check does by default: the checks documentation.

## Not run

- Cursor, Claude Desktop, VS Code or any other graphical client.
- URL mode, and forms with fields.
- Codex and OpenCode with a real model, and their interactive modes.
- The library clients with an elicitation callback of their own.
- A real payment API. `issue_refund` was empty, and "refunds" in the tables counts calls to it.
- The server in the post behind a proxy or with a login.
- The check through the QuickStatus.dev console.
