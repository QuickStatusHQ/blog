---
title: "LM Studio vs Ollama: a desktop app or a small service"
seo_title: "LM Studio vs Ollama: which to run, and what differs"
description: "Pick LM Studio for a desktop app, Ollama for a small service. One request at a time, speed was within 5%. Unloading, tool calls and health URLs differed."
section: Monitoring
cover:
  label: "local AI"
  chain:
    steps:
      - { text: "app", state: plain }
      - { text: "server", state: ok }
      - { text: "model", state: fail }
next:
  - slug: ollama-vs-llama-cpp
    when: "I want to run llama.cpp myself"
  - slug: time-to-first-token
    when: "The first token takes too long"
  - slug: ai-agent-uptime-monitoring
    when: "An agent depends on this model"
date: "2026-12-26"
validated: "2026-12-26"
# Target keyword: lm studio vs ollama (secondary: ollama vs lm studio, ollama or lm studio).
# Page one on 2026-12-26: a Reddit thread, Micro Center, zenvanriel.com, kunalganglani.com, SitePoint, 2am.tech, surfmind.ai, two YouTube videos, Towards AI. Feature lists; in the four pages that opened we found no side-by-side test of the two tools.
---

Use LM Studio if you want an app to find, load and chat with models. Use Ollama if the model is a background service that other programs call. With one request at a time, speed will not decide it: on the same model file, both wrote tokens at rates within 5% of each other.

We ran LM Studio's server without the app (`llmster` 0.1.6) and Ollama 0.40.21 on an Apple M3 Pro laptop with 18 GB of memory. Both loaded the same model files. We did not test LM Studio's desktop app, Linux, Windows or NVIDIA cards.

## 1. Decide between an app and a service

Each tool can do the other's job. Both have a local API that takes OpenAI-style requests, and in our test both started the same engine, llama.cpp. The difference is what comes with it.

| | LM Studio | Ollama |
| --- | --- | --- |
| What you install | A desktop app, or [a server without it](https://lmstudio.ai/docs/developer/core/headless) | A server with a command line, packaged [as an app on the Mac](https://docs.ollama.com/macos) |
| Memory with no model loaded | About 600 MB | 22 MB |
| Disk space without models | About 4 GB | 0.7 GB |
| Local address | `127.0.0.1:1234` | `127.0.0.1:11434` |
| Linux service file in its docs | [No restart rule](https://lmstudio.ai/docs/developer/core/headless_llmster) | [`Restart=always`](https://docs.ollama.com/linux) |
| Licence | [No charge, also at work](https://lmstudio.ai/blog/free-for-work), under [its own terms](https://lmstudio.ai/app-terms) | [MIT](https://github.com/ollama/ollama/blob/main/LICENSE), open source |

The restart rule matters once other programs depend on the model. We killed both servers, which we had started by hand, and 12 seconds later both ports still refused connections. LM Studio needed two commands to come back:

```
lms daemon up
lms server start
```

The first one alone did not open port 1234.

## 2. Check when the model unloads

Both tools load a model when a request asks for it and drop it later, but on different rules.

| | LM Studio | Ollama |
| --- | --- | --- |
| Default idle timer | 60 minutes | 5 minutes |
| A request for a second model | Unloaded the first one | Kept both |
| First one-token answer after unloading | 0.6 to 1.7 s | 0.6 to 1.4 s |

Ollama unloaded after 300 seconds. We saw LM Studio's timer count down from 3,600 but did not wait for the end. The last row is for a 2 GB file we had just used. The first request after installing LM Studio took 25 s.

For the second row we switched between `llama3.2:3b` and `qwen3:4b`, which fit in memory together. LM Studio reloaded a model on every switch. To stop that, load the main one yourself:

```
lms load <model>
```

It then had no timer, and it stayed in memory when a request brought in a second model.

To change the timer in LM Studio, add `"ttl": 300` to the request, in seconds. We sent 15, and the model was gone 20 seconds later. For Ollama, [the FAQ](https://docs.ollama.com/faq) says to set `OLLAMA_KEEP_ALIVE` when you start the server.

## 3. Give the model a tool

With the OpenAI-style API, the model asks for a tool, your code runs it, and you send the result back. We gave each server one tool, an order lookup, and asked six questions:

| Model | LM Studio | Ollama |
| --- | --- | --- |
| `qwen3:4b` | 6 of 6 | 6 of 6 |
| `llama3.2:3b` | 2 of 6 | 6 of 6 |

An answer passed if it contained the fact we asked for, which is a lenient test. With `llama3.2:3b`, LM Studio asked for the same tool again after it had the result, until our script stopped at four requests. Even its two passes mostly described the JSON of the call.

The likely cause is the prompt template, the text a server wraps around your messages. Ollama's own template for this model leaves the tool list out once a result is there, and tells the model to use that result. The one in the model file does neither. So we made both changes in our requests to LM Studio:

1. Leave `tools` out of the request that carries the result.
2. Add a system message: `When you receive a tool call response, use the output to format an answer to the original user question.`

That gave 5 of 6, with two requests each. Neither change was enough alone. The first one rules out several tools in a row, so use another model for that. Either way, limit the rounds in your code.

LM Studio can also call MCP tools for you. You name an MCP server in a request to its own API, `/api/v1/chat`, and [LM Studio makes the calls](https://lmstudio.ai/docs/developer/core/mcp). We found no such option in Ollama's API docs. We hit three limits and did not get a call to succeed:

- **A local address in the request is refused.** `127.0.0.1` got a 400: `We only allow public addresses for dynamic remote MCP connections.`
- **A server from `mcp.json` needs a setting.** Ours got a 403: `Permission denied to use plugin`. The docs say to allow it in the server settings. We did not test that.
- **A missing MCP token failed the whole chat.** Our public MCP server said `Authorization required`, and the chat request returned 500.

## 4. Compare the other defaults

These are the defaults we saw on our laptop:

| | LM Studio | Ollama |
| --- | --- | --- |
| Context size | 8,192 tokens | 4,096 tokens. [More with 24 GB of VRAM or above](https://docs.ollama.com/context-length) |
| Prompt longer than that | Answers 400: `exceeds the available context size` | Drops part of it and answers 200 |
| Requests the model works on at once | 4 | 1 |
| Four short requests, all done | 4.0 to 4.2 s | 10.5 to 10.8 s |
| Unknown model name | 200, answered by the loaded model | 404 |
| API key | [Off until you turn it on](https://lmstudio.ai/docs/developer/core/authentication) | None |

Check the long-prompt row first. We hid a door code at the start of a prompt of about 5,050 tokens and asked for it. LM Studio answered with the code. Ollama read 2,050 tokens and said it saw no code. At about 9,050 tokens LM Studio refused with the 400, and Ollama again answered without the code. [Ollama vs llama.cpp](/blog/ollama-vs-llama-cpp/) shows how to raise both of Ollama's limits.

The four requests in the table were short. With four prompts of about 3,050 tokens, both took about 20 s.

One request at a time, `llama3.2:3b` ran at close to the same speed on both:

| | Ollama | LM Studio, same file | LM Studio, MLX version |
| --- | --- | --- | --- |
| Tokens per second, short prompt | 58.0 | 56.2 | 67.7 |
| Tokens per second, 1,550-token prompt | 53.8 | 51.4 | 61.5 |
| First token, 1,550-token prompt | 2.40 s | 2.43 s | 2.66 s |

Each value is the median of 12 requests. MLX is Apple's engine and needs its own model file. It wrote tokens 14 to 17% faster than Ollama, but its first answer after unloading took 3.5 to 4.8 s. [Time to first token](/blog/time-to-first-token/) covers how to measure that wait.

## 5. Test the model, not the server

A server can answer while its model is stuck. We froze the model process behind each one and asked again:

| Request | LM Studio | Ollama |
| --- | --- | --- |
| `/health` | 200, with an error in the body | 404 |
| `/v1/models` | 200 | 200 |
| List of loaded models | 200, model still listed | 200, model still listed |
| One-token chat | No answer in 6 s | No answer in 6 s |

LM Studio also answers 200 to some paths that do not exist. `/health`, `/healthz` and `/docs` all got a reply like this one, while `/api/v1/nope` got a 404:

```
{"error":"Unexpected endpoint or method. (GET /health)"}
```

A test that reads just the status code can pass on a wrong URL. Ask the model for one token instead. It passes if you get a 200 with your model's name in the body within 30 seconds:

```
curl -sS -m 30 -w '\n%{http_code}\n' http://127.0.0.1:1234/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"<model>","max_tokens":1,"messages":[{"role":"user","content":"Reply with: ok"}]}'
```

Replace `<model>` with a name from `/v1/models`, and for Ollama change the port to 11434. The name matters in LM Studio: asked for a model that does not exist, it returned 200 and named the one that really answered.

When we killed the model process instead of freezing it, both servers started it again on the next request.

Two things to know before you run this on a schedule:

- **It keeps the model loaded.** Each request restarts the idle timer. At LM Studio's default, one every 5 minutes means the model never unloads.
- **Put a key in front before you open it to other machines.** Both servers listen on `127.0.0.1` by default, and neither asks for a key. LM Studio's docs describe API tokens. For Ollama, use a proxy that checks a key. We tested neither setup.

Choose between the app and the service first. Then set the context size and the unload time yourself, and test your tool calls on that server before you switch.

## Watch it from outside

That request tells you the model answers now, and the same request from outside on a schedule tells you when it stops.

In QuickStatus.dev, click **Add check** and pick **Website or API**. Enter the public URL of your chat completions endpoint and set **Up when** to **Status is 200 OK**. Under **HTTP request**, set the method to POST, add `Content-Type: application/json` and your `Authorization` header under **Request headers**, and paste the JSON body from step 5. Under **Assertions**, add **Body contains** with your model's name. Under **When to alert**, set **Mark down after** to 2 or 3 and **Request timeout** to 30 seconds.

The check does not judge the answers, and it cannot reach a model server with no public URL.

If an agent or an app depends on a model you host, you can send it a real request every 5 minutes for free. [See the plans](/pricing/).
