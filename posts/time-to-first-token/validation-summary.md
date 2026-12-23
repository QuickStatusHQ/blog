# Validation summary

Status
validated

Date: 2026-12-23

Host: Apple M3 Pro, 18 GB, macOS 27.2.1. Ollama 0.40.21 with `llama3.2:1b` (1.3 GB) and `qwen3:0.6b` (522 MB), both 100% on GPU, `OLLAMA_NUM_PARALLEL=1`, `OLLAMA_CONTEXT_LENGTH=8192`, `OLLAMA_KEEP_ALIVE=30m`. nginx 1.28.0 and 1.30.9 built from the nginx.org source with `--with-select_module`. Relay: Starlette 1.3.1, uvicorn 0.49.0, httpx 0.28.1. Script run on Python 3.7.9 and 3.11.13.

## What was checked

A separate Ollama server was started for the test, on port 11535 instead of the default 11434 shown in the post. The script in the post was run against it directly, through a relay that streams the answer, and through nginx. Every prompt started with a random number unless the row says otherwise, so a cached prompt could not make a run look fast. Times are in ms: median [lowest-highest]. Everything ran on one machine over loopback, so no network time is included.

## 1. Which moment each tool sees

```
direct                      n=5  headers  43 [38-47]  first answer token 43 [38-47]  total 1080  tokens/s 92
relay, headers first        n=5  headers   9 [8-11]   first answer token 44 [42-50]  total 1081  tokens/s 92
relay, waits for upstream   n=5  headers  44 [44-47]  first answer token 45 [44-47]  total 1173  tokens/s 92
```

"Headers first" returns a `StreamingResponse` before it calls the model. "Waits for upstream" calls the model first.

The sample output in the post is the command in the post, direct to Ollama, on Python 3.7.9:

```
headers                     67 ms
first event                 67 ms
first reasoning token       67 ms
first answer token        2475 ms
total                     3457 ms
tokens per second          181
```

On Python 3.11.13 the same command gave 38, 38, 38, 3683 and 4559 ms, and 179 tokens per second. Against a stub that streams only an empty `content`, the script printed `no answer text in the stream`.

curl 8.7.1 `%{time_starttransfer}`, new 2,000-word prompt each run, in seconds:

```
direct               1.085446  1.072070  1.074699
relay, headers first 0.002954  0.002823  0.001260   (total 1.086138  1.111642  1.099203)
```

## 2. One token, not streamed

```
10 words    streamed TTFT 27 [27-29]        max_tokens 1 total 28 [27-28]
500 words   streamed TTFT 273 [272-274]     max_tokens 1 total 274 [272-276]
2000 words  streamed TTFT 1072 [1069-1081]  max_tokens 1 total 1069 [1064-1075]
```

n=6 each, alternating order. The curl command in the post, run 4 times: 0.087136, 0.014686, 0.014513 and 0.014065 s. The first run was the first use of the model after another one. `qwen3:0.6b` with `max_tokens` 1 returned `"content":""`, `"finish_reason":"length"`, `"completion_tokens":1`.

## 3. Prompt length and cache

```
43 tokens, new prompt      n=5  TTFT 51 [45-69]         tokens/s 91
43 tokens, sent again      n=5  TTFT 23 [22-25]         tokens/s 91
533 tokens, new prompt     n=5  TTFT 285 [278-285]      tokens/s 92
533 tokens, sent again     n=5  TTFT 26 [21-27]         tokens/s 91
2033 tokens, new prompt    n=5  TTFT 1072 [1065-1116]   tokens/s 88
2033 tokens, sent again    n=5  TTFT 29 [26-30]         tokens/s 88
4033 tokens, new prompt    n=5  TTFT 2310 [2303-2324]   tokens/s 85
4033 tokens, sent again    n=5  TTFT 29 [29-31]         tokens/s 85
```

2,000 fixed words with one changing number:

```
number at the end          n=5  TTFT 37 [30-167]
number at the start        n=5  TTFT 1077 [1074-1093]
```

## 4. Model not loaded

The model was unloaded with `keep_alive: 0` before each cold run.

```
cold                       n=5  TTFT 595 [588-626]      tokens/s 93
next request               n=5  TTFT 43 [37-45]         tokens/s 92
```

The model file had been read moments before, so it was probably still in the operating system's file cache.

## 5. Four requests at once, one slot

```
served 1st                 n=5  TTFT 45 [38-47]         tokens/s 91
served 2nd                 n=5  TTFT 1190 [988-1325]    tokens/s 91
served 3rd                 n=5  TTFT 2312 [2116-2475]   tokens/s 91
served 4th                 n=5  TTFT 3575 [3371-3710]   tokens/s 91
alone                      n=5  TTFT 42 [36-58]         tokens/s 91
```

## 6. Reasoning

`qwen3:0.6b`, a short question about train times:

```
default                    n=10 first reasoning token 100 [54-214]  first answer token 5452 [2922-39616]
reasoning_effort "none"    n=5  first answer token 50 [45-54], no reasoning in the stream
```

## 7. nginx in front of Ollama

```
1.28.0 defaults                 n=5  TTFT 789 [788-808]  total 1123  tokens/s 299
1.28.0 proxy_http_version 1.1   n=5  TTFT 43 [41-45]     total 1167  tokens/s 92
1.28.0 proxy_buffering off      n=5  TTFT 44 [41-49]     total 1152  tokens/s 93
1.30.9 defaults                 n=5  TTFT 45 [41-46]     total 1178  tokens/s 92
1.30.9 proxy_http_version 1.0   n=5  TTFT 796 [786-809]  total 1176  tokens/s 270
```

A shorter answer through 1.28.0 defaults arrived as 29 events in 1 burst. Direct, 9 events came in 8 arrivals.

Ollama's reply to an HTTP/1.0 request has no `Transfer-Encoding` header. Its reply to HTTP/1.1 is chunked. The relay (uvicorn) sends chunks to both, and nginx 1.28.0 with default settings did not delay it (TTFT 44 [39-47]). The nginx 1.29.7 changelog entry reads: the default value for "proxy_http_version" is "1.1".

A first nginx run used a conda-forge build of 1.31.11 on macOS. Its totals fell on whole seconds in every mode, including with buffering off, which is a fault of that build's event loop on this system. Those numbers were thrown away.

## 8. Checked in documentation, not run

- Ollama FAQ: models stay loaded for 5 minutes by default, `OLLAMA_KEEP_ALIVE` accepts `-1`, and `OLLAMA_NUM_PARALLEL` defaults to 1 except with MLX on Metal.
- OpenAI streaming reference: the first example chunk has `"delta":{"role":"assistant","content":""}`.
- OpenAI prompt caching guide: stable instructions first, changing content at the end.
- vLLM metrics page: `vllm:time_to_first_token_seconds` is a histogram.

## 9. Not run

- Any hosted API (OpenAI, Anthropic, Gemini and others), vLLM, and larger models.
- NVIDIA GPUs, and more than one request slot (`OLLAMA_NUM_PARALLEL` above 1).
- Load balancers and proxies other than nginx, the `X-Accel-Buffering` header, and compression.
- Network distance and TLS setup time.
