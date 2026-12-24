---
title: "TTFT: time the first token, not the first byte"
seo_title: "TTFT (time to first token): how to measure it"
description: "TTFT is the wait from sending a prompt to the first token of the answer. A short script to measure it, and what slowed it from 43 ms to seconds in our tests."
section: Monitoring
cover:
  label: "TTFT"
  chain:
    steps:
      - { text: "headers", state: skip }
      - { text: "thinking", state: skip }
      - { text: "answer", state: ok }
next:
  - slug: ai-api-uptime-monitoring
    when: "I need to know when the AI API is down"
  - slug: tts-api-latency-monitoring
    when: "It is a voice API that is slow"
  - slug: ollama-vs-llama-cpp
    when: "I am choosing what to run the model with"
date: "2026-12-23"
validated: "2026-12-23"
# Target keyword: ttft (secondary: time to first token, ttft meaning, tokens per second).
# Page one on 2026-12-23: IBM, Redis, NVIDIA NIM docs, ClickHouse, Together docs, Cerebras, Clarifai, Tensormesh. Definitions and tuning advice; none shows headers, first event and first token arriving at different times, or a proxy holding the stream.
---

TTFT (time to first token) is the time from sending a prompt to an LLM until the first token of its answer arrives. To measure it, stream the response and time the first event whose answer text is not empty. The response headers, and the model's thinking, can both arrive before that. An app that shows the thinking can count from there instead.

We ran `llama3.2:1b` and `qwen3:0.6b` on Ollama 0.40 on an Apple M3 Pro laptop, first directly and then behind a relay and nginx, and changed one thing at a time. The absolute times belong to that setup. Larger models and other hardware will give different ones.

## 1. Measure it with a script

Save this as `ttft.py`. It uses only the standard library; we ran it on Python 3.7 and 3.11. The examples also need Ollama running with those two models pulled.

```
import json, os, sys, time, urllib.request

url, model, prompt = sys.argv[1:4]
body = {"model": model, "stream": True, "stream_options": {"include_usage": True},
        "messages": [{"role": "user", "content": prompt}]}
request = urllib.request.Request(url, json.dumps(body).encode(), {
    "Content-Type": "application/json",
    "Authorization": "Bearer " + os.environ.get("API_KEY", "none")})

seen, tokens = {}, 0
start = time.perf_counter()
def mark(name):
    seen.setdefault(name, time.perf_counter() - start)

with urllib.request.urlopen(request, timeout=120) as response:
    mark("headers")
    for line in response:
        if not line.startswith(b"data:") or b"[DONE]" in line:
            continue
        mark("first event")
        event = json.loads(line[5:])
        tokens = (event.get("usage") or {}).get("completion_tokens", tokens)
        for choice in event.get("choices", []):
            delta = choice["delta"]
            if delta.get("reasoning") or delta.get("reasoning_content"):
                mark("first reasoning token")
            if delta.get("content"):
                mark("first answer token")
    mark("total")

for name, seconds in seen.items():
    print(f"{name:22} {seconds * 1000:7.0f} ms")
first = seen.get("first reasoning token", seen.get("first answer token"))
if first and tokens > 1:
    print(f"{'tokens per second':22} {(tokens - 1) / (seen['total'] - first):7.0f}")
if "first answer token" not in seen:
    print("no answer text in the stream")
```

Give it a chat completions URL, a model and a prompt:

```
python3 ttft.py http://127.0.0.1:11434/v1/chat/completions qwen3:0.6b "What is 17 times 6?"
```

When you compare runs, change the first words of the prompt each time. A server can reuse a prompt it has just seen, which makes the second run look much faster (step 4).

For a hosted API that uses the same streaming format, change the URL and put your key in `API_KEY`. We ran it against Ollama only.

## 2. Read the right line

The command above printed this. `qwen3:0.6b` is a reasoning model, so it thinks before it answers:

```
headers                     67 ms
first event                 67 ms
first reasoning token       67 ms
first answer token        2475 ms
total                     3457 ms
tokens per second          181
```

| Line | What it tells you |
| --- | --- |
| Headers | Something accepted the request. That can be a proxy, before the model has done any work |
| First event | The stream started. It may hold no text: the first chunk in OpenAI's [streaming reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events) has an empty `content` |
| First reasoning token | The model is thinking. Use this line if your app shows the thinking |
| First answer token | TTFT for an app that shows only the answer. If it is missing, the stream had no answer text and you have no measurement |
| Tokens per second | An estimate: the token count the server reports, over the time from the first token to the end. For `qwen3:0.6b` the count included the thinking. It is missing if the server reports no usage |

The first line is the one to distrust. We put a small relay in front of Ollama, one that starts its own response before it calls the model, and asked `llama3.2:1b` the same kind of question both ways:

| Path | Headers | First answer token |
| --- | --- | --- |
| Direct to Ollama | 43 ms | 43 ms |
| Through the relay | 9 ms | 44 ms |

curl's `time_starttransfer` has the same problem. We sent it prompts of 2,000 words. Straight to Ollama, curl reported about 1,080 ms. Through the relay it reported 3 ms or less, for the same model and prompt length.

## 3. Without a script: ask for one token

If the model does not reason before it answers, a request that is not streamed and stops after one token comes close to TTFT. Any tool that can time a POST can send it:

```
curl -s -o /dev/null -w '%{time_total}\n' http://127.0.0.1:11434/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2:1b","max_tokens":1,"messages":[{"role":"user","content":"Reply with: ok"}]}'
```

In our `llama3.2:1b` tests the two agreed within 3 ms (medians of 6 runs each):

| Prompt | Streamed TTFT | Total time with `max_tokens` 1 |
| --- | --- | --- |
| 10 words | 27 ms | 28 ms |
| 500 words | 273 ms | 274 ms |
| 2,000 words | 1,072 ms | 1,069 ms |

With a reasoning model this measures the wrong thing. `qwen3:0.6b` spent its one token on thinking and returned an empty `content`. Newer OpenAI models also want `max_completion_tokens` instead of `max_tokens`; [what to probe on an AI API](/blog/ai-api-uptime-monitoring/) has a small request for each provider.

## 4. Find what makes it slow

First run the script twice: against the model server, and against your public URL. If only the public URL is slow, go to step 5.

If the model server is slow too, compare it with what slowed ours. Each row is `llama3.2:1b` except the reasoning one. Values are medians of 5 runs, except the 5,452 ms, which is from 10.

| What changed | TTFT before | TTFT after |
| --- | --- | --- |
| Prompt grew from 43 to 4,033 tokens | 51 ms | 2,310 ms |
| The same 4,033-token prompt, sent again | 2,310 ms | 29 ms |
| The model was not in memory | 43 ms | 595 ms |
| Three other requests were ahead of it | 45 ms | 3,575 ms |
| The model reasoned before answering | 50 ms | 5,452 ms |
| nginx 1.28 in front, default settings | 43 ms | 789 ms |

Tokens per second hardly moved for the first four rows: the medians stayed between 85 and 93. A dashboard that tracks only tokens per second would show none of those delays.

**Long prompt.** The model reads the whole prompt before it writes. Send less of it, or make the start reusable. Our server reused work from a prompt it had just seen, as long as the start was the same. With 2,000 fixed words, changing a number at the end gave 37 ms. Changing the same number at the start gave 1,077 ms. Put fixed instructions first, and anything that changes, such as a date or a user name, last. OpenAI's [caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) gives the same advice.

**Model not in memory.** Ollama unloads a model after 5 minutes by default ([FAQ](https://docs.ollama.com/faq)). Set `OLLAMA_KEEP_ALIVE` to a longer time (we used 30 minutes), or to `-1` to keep it loaded. Our 595 ms is for a 1.3 GB model whose file was probably still in the system's file cache. Expect more from a larger model or a cold disk.

**Waiting in line.** We set Ollama to one request at a time, which its FAQ gives as the default for most backends. Four requests sent together got their first tokens at 45, 1,190, 2,312 and 3,575 ms, and each then ran at full speed. To see if this is your problem, time one request alone, then the same kind of request sent four at a time. `OLLAMA_NUM_PARALLEL` raises the limit; we did not test a higher value. vLLM's [metrics](https://docs.vllm.ai/en/latest/usage/metrics.html) include a `vllm:time_to_first_token_seconds` histogram, which we did not test either.

**Reasoning.** The 10 runs ranged from 2.9 to 39.6 seconds for the same kind of question. With `"reasoning_effort": "none"` in the request, the first answer token came after 50 ms. If you need the reasoning, show the user that the model is thinking.

## 5. Check the proxy

If TTFT is low on the model server and high through your domain, a proxy may be holding the stream. We put nginx in front of Ollama:

| nginx | TTFT | Total |
| --- | --- | --- |
| 1.28.0, default settings | 789 ms | 1,123 ms |
| 1.28.0, `proxy_http_version 1.1` | 43 ms | 1,167 ms |
| 1.28.0, `proxy_buffering off` | 44 ms | 1,152 ms |
| 1.30.9, default settings | 45 ms | 1,178 ms |
| 1.30.9, `proxy_http_version 1.0` | 796 ms | 1,176 ms |

By default, nginx 1.28 speaks HTTP/1.0 to the server behind it. Ollama answers that without chunked encoding, and the text reached us in bursts. Switching to HTTP/1.1 or turning buffering off removed the delay. A backend that always sends chunks was not delayed: uvicorn behind the same nginx gave 44 ms. nginx 1.29.7 changed the default to 1.1 ([changelog](https://nginx.org/en/CHANGES)). If yours is older and the script shows a delay through it, add this to the `location` and run the script again:

```
proxy_http_version 1.1;
```

`proxy_buffering off;` on its own fixed it too.

The total time is about the same in every row, so a check on total time will not find this. The script does: its tokens per second went from 92 to 299, because most of the text arrived at once.

Time the first answer token, not the first byte. When it is slow, find out first whether the delay is in the model server or in front of it.
