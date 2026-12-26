# Validation summary

Status
validated

Date: 2026-12-26

Host: Apple M3 Pro, 18 GB, macOS 27.2. LM Studio's server without the app: `llmster` 0.1.6-1, llama.cpp runtime 2.89.0 (its `llama-server` reports `1.2.0-dev, commit b4db4eb`), MLX runtime 1.16.1. Ollama 0.40.21. Models: `llama3.2:3b` (Q4_K_M, 2,019,377,376 bytes) and `qwen3:4b` (2.5 GB), downloaded with Ollama and copied unchanged into LM Studio's model folder. MLX model: `mlx-community/Llama-3.2-3B-Instruct-4bit` (1.82 GB).

## What was checked

LM Studio was installed into an empty home folder. A separate Ollama server ran on port 11500 with its own model folder. Both used default settings unless a line says otherwise and were called over loopback. The lab Ollama used port 11500 because 11434 was taken; the post shows 11434. Paths are shortened to `<file>`.

## 1. What each one starts

First request to LM Studio with no model loaded: 200 after 25.1 s (the first load after the install).

```
IDENTIFIER               STATUS    SIZE       CONTEXT    PARALLEL    TTL
llama-3.2-3b-instruct    IDLE      2.02 GB    8192       4           60m / 1h

llama-server --model <file> --host 127.0.0.1 --jinja --chat-template-file <file> --ctx-size 8192 --n-gpu-layers 999999 --batch-size 2048 --ubatch-size 512 --parallel 4 --flash-attn auto --kv-unified ...

NAME           SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
llama3.2:3b    2.6 GB    100% GPU     4096       llamacpp    4 minutes from now

llama-server --model <file> --host 127.0.0.1 --no-jinja --chat-template chatml -c 4096 -np 1 -b 512 -ub 512 --context-shift --keep 4 ...
```

Listening addresses: `127.0.0.1:1234` for LM Studio. Ollama's default `127.0.0.1:11434` was in use by another Ollama on the same machine.

## 2. Idle cost

macOS footprint after unloading every model, and disk use:

```
LM Studio   516 MB llmster + 58 MB + 26 MB helper processes
Ollama      22 MB ollama serve

LM Studio   3.1 GB extensions + 643 MB llmster + 341 MB internal files, models not counted
Ollama      708 MB Ollama.app
```

## 3. Killing the servers

Both server processes were started by hand and killed with SIGKILL. 12 s later both ports refused connections. `lms daemon up` started `llmster` again, and port 1234 still refused connections. After `lms server start` it answered 200.

## 4. Unloading

```
Same pair of files on both, loaded by requests, two rounds
  LM Studio  llama3.2:3b  0.2 s (was loaded)  loaded: llama3.2:3b
             qwen3:4b     8.1 s               loaded: qwen3:4b
             llama3.2:3b  1.1 s               loaded: llama3.2:3b
             qwen3:4b     0.9 s               loaded: qwen3:4b
  Ollama     llama3.2:3b  6.9 s               loaded: llama3.2:3b
             qwen3:4b     7.1 s               loaded: both
             llama3.2:3b  0.0 s               loaded: both
             qwen3:4b     0.0 s               loaded: both
LM Studio, llama3.2:3b with `lms load`, then the MLX model by a request
  loaded: llama3.2:3b (no ttl), MLX (ttl 3600)
LM Studio, "ttl": 15 in the request
  loaded: llama3.2:3b (ttl 15); 20 s later: nothing
```

Idle timers with default settings, one request each and then nothing but status calls:

```
17:28:43 last requests sent   Ollama: loaded   LM Studio: remaining_ttl_seconds 3600
17:33:44 Ollama unloaded after 300 s
17:33:45 LM Studio: still loaded, remaining_ttl_seconds 3298
```

The LM Studio timer was stopped there. In every later request `remaining_ttl_seconds` was back at 3600.

## 5. Tool calls

One tool, `get_order(order_id)`. The script ran the tool and sent the result back, at most 4 requests per question, temperature 0. Six questions, such as "Which carrier has order 7319?". An answer counted as right if it was text and contained the fact asked for.

```
llama3.2:3b   Ollama                  6 of 6   requests 2 2 2 2 2 2
llama3.2:3b   LM Studio, same file    2 of 6   requests 4 4 4 4 4 4
llama3.2:3b   LM Studio, MLX          5 of 6   requests 2 2 2 4 4 2
qwen3:4b      Ollama                  6 of 6   requests 2 2 2 2 2 2
qwen3:4b      LM Studio, same file    6 of 6   requests 2 2 2 2 2 2
```

LM Studio's fourth answer was usually text about the JSON of the call ("This JSON represents a function call to `get_order` ..."). The two that counted as right read like that too, but contained the fact.

The two templates differ in two ways. `ollama show llama3.2:3b --template` prints the tool list only when the user's message is the last one, and adds "When you receive a tool call response, use the output to format an answer to the orginal user question." The template stored in the model file prints the list whenever the request has tools, and has no such sentence. The prompt tokens the servers reported fit that:

```
prompt tokens per request, first question
  Ollama      180, 114
  LM Studio   207, 257, 307, 357
```

The same questions to LM Studio, `llama3.2:3b`, with the requests changed:

```
system message with that sentence                    1 of 6   requests 4 4 4 4 4 3
no `tools` in the request that carries the result    3 of 6   requests 2 2 2 2 2 2
both                                                 5 of 6   requests 2 2 2 2 2 2
```

The scoring looks for a keyword. One of the 3 in the second row contained the carrier's name but said it could not find it.

## 6. MCP through LM Studio's API

`POST /api/v1/chat` with an `integrations` entry of type `ephemeral_mcp`:

```
server_url http://127.0.0.1:8765/mcp    400 URL resolves to a non-public address. We only allow public addresses for dynamic remote MCP connections.
"integrations": ["mcp/orders"]          403 Permission denied to use plugin 'mcp/orders'. Ensure that the server configuration allows plugin usage ...
our public MCP server, no token         500 Streamable HTTP error: Error POSTing to endpoint: {"detail":"Authorization required"}
```

The second request used the same local server from `mcp.json`. The third server lists its tools without a token and refuses calls without one. No call succeeded. Both `/v1/chat/completions` endpoints ignored an `integrations` field and answered 200 without a tool.

## 7. Long prompts, parallel requests, other defaults

A door code at the start, random words, then "What is the door code?". One request per size.

```
words   LM Studio                                       Ollama
3000    200, 3056 tokens, "4817"                        200, 3046 tokens, "4817"
5000    200, 5056 tokens, "4817"                        200, 2050 tokens, "I don't see a door code mentioned in the text."
9000    400 request (9056 tokens) exceeds the           200, 2050 tokens, "I don't see a door code mentioned in the text."
        available context size (8192 tokens)
```

Four requests at once, 150 output tokens each, two runs: LM Studio 4.2 and 4.0 s, Ollama 10.8 and 10.5 s. Four prompts of about 3,050 tokens at once took about 20 s on both.

Unknown model name: LM Studio 200, with the loaded model's name in the `model` field of the answer; Ollama 404 `model 'nope:1b' not found`. For a known name, both returned the name that was asked for. `Authorization: Bearer wrong`: 200 on both.

## 8. Speed

`llama3.2:3b` (Q4_K_M, the same file on both) and the MLX model. Streamed, temperature 0, 128 output tokens, a new random start for every prompt. 4 rounds of 3 requests, model unloaded before each round, order reversed every other round. n=12: median (lowest-highest).

```
                        Ollama               LM Studio            LM Studio, MLX
short prompt, tok/s     58.0 (53.5-58.7)     56.2 (55.7-58.0)     67.7 (67.1-68.0)
long prompt, tok/s      53.8 (52.8-54.7)     51.4 (50.3-52.6)     61.5 (60.9-62.4)
short, first token ms   54 (43-64)           55 (45-64)           99 (90-117)
long, first token ms    2395 (2372-2401)     2429 (2395-2441)     2657 (2629-2686)
load, 4 rounds, s       0.91 1.36 0.60 1.39  1.67 1.68 0.63 1.67  4.80 3.45 4.59 4.10
```

Prompt tokens: 36 and 1538 in Ollama, 46 and 1548 in LM Studio, 47 and 1549 with MLX. Load is the time of the first one-token request after unloading.

## 9. Health URLs

The model process was frozen with SIGSTOP, then killed with SIGKILL. 3 s limit on GET requests, 6 s on the chat request.

```
                            healthy             frozen              killed
LM Studio /health           200, error body     200, error body     200, error body
LM Studio /v1/models        200                 200                 200
LM Studio /api/v1/models    200, loaded         200, loaded         200, not loaded
LM Studio chat              200                 no answer           200 in 0.6 s
Ollama /                    200                 200                 200
Ollama /health              404                 404                 not run
Ollama /v1/models           200                 200                 200
Ollama /api/ps              200, loaded         200, loaded         200, loaded
Ollama chat                 200                 no answer           200 in 0.6 s
```

Paths that do not exist, healthy server: LM Studio `/health`, `/healthz`, `/docs`, `/nope` 200 with `{"error":"Unexpected endpoint or method. (GET /health)"}` and the like; `/api/v1/nope` 404. Ollama `/health` and `/nope` 404.

## 10. Commands in the post

`lms daemon up`, `lms server start` and `lms load <model>` ran as written. The curl request was sent to LM Studio on 1234 and to the lab Ollama on 11500 with the same JSON body and each tool's model name. Both returned 200, `"finish_reason": "length"` and the model's name in `model`.

Read, not tested: Ollama's default context size by VRAM, the licence pages (LM Studio's blog post and app terms, Ollama's LICENSE file), both systemd files, `OLLAMA_KEEP_ALIVE`, and LM Studio's API tokens.

## 11. Not run

- LM Studio's desktop app and its chat window, and Ollama's app settings.
- Linux, Windows, NVIDIA or AMD GPUs, and models that do not fit in memory. The two systemd files were read in the docs, not run.
- A successful MCP tool call through LM Studio, the "Allow calling servers from mcp.json" setting, and LM Studio's API tokens.
- The end of LM Studio's 60-minute timer.
- `OLLAMA_KEEP_ALIVE` in this lab. The TTFT post used it.
- The tool-call changes with a model that needs several tools in a row.
- Models that Ollama runs on MLX.
- A public deployment of either server, or a proxy with a key in front of Ollama.
