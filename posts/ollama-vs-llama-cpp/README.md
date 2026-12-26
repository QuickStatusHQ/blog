---
title: "Ollama vs llama.cpp: similar speed, different defaults"
seo_title: "Ollama vs llama.cpp: speed, memory and which to use"
description: "With the same model file and matched settings, Ollama and llama.cpp ran within 3% of each other. By default, Ollama also cut our long prompts without an error."
section: Monitoring
cover:
  label: "ollama"
  chain:
    steps:
      - { text: "app", state: plain }
      - { text: "Ollama", state: ok }
      - { text: "llama.cpp", state: ok }
next:
  - slug: time-to-first-token
    when: "The first token takes too long"
  - slug: ai-api-uptime-monitoring
    when: "I also call hosted AI APIs"
  - slug: lm-studio-vs-ollama
    when: "I would rather have an app"
date: "2026-12-24"
validated: "2026-12-24"
# Target keyword: ollama vs llama cpp (secondary: llama.cpp vs ollama, ollama vs llama.cpp performance).
# Page one on 2026-12-24: a forum thread, LumaDock, atomic.chat, a DevGenius post, llama-cpp.com, Hacker News, peekaboolabs.ai, Towards AI, ertas.ai. Snippets disagree on speed; none seen comparing the same file with the same flags, or the default context, queueing and health behaviour.
---

Use Ollama if you want to download and switch models by name. Use llama.cpp if you want to run one model file directly, get an error by default when a prompt is too long, or require an API key. Speed is a poor reason to choose: with the same model file and the main settings matched, the two ran within 3% of each other in our test.

We ran Ollama 0.40.21 and llama.cpp 1.2.0 on an Apple M3 Pro laptop with 18 GB of memory. Both loaded the same `llama3.2:3b` file. We did not test NVIDIA cards or larger models, so expect other numbers there.

## 1. Check what Ollama is running

Start a model, then ask Ollama what is loaded. The first command downloads the model if you do not have it:

```
ollama run llama3.2:3b "Say hi"
ollama ps
```

```
NAME           ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
llama3.2:3b    a80c4f17acd5    2.6 GB    100% GPU     4096       llamacpp    4 minutes from now
```

`llamacpp` under RUNNER means Ollama started llama.cpp for you. On our machine the process list showed a program called `llama-server`, the same server llama.cpp ships, with these options among others:

```
llama-server --model <file> -c 4096 -np 1 -b 512 -ub 512 --context-shift --keep 4
```

`-c` is the context size in tokens and `-np` is how many requests run at once. Those two explain most of what follows.

On Apple silicon, Ollama runs some models on MLX, a different engine, [since version 0.40](https://github.com/ollama/ollama/releases/tag/v0.40.0). If RUNNER does not say `llamacpp`, the results below may not apply to your model.

## 2. Compare speed with the same settings

You do not have to download the model again for llama.cpp. Ask Ollama where the file is:

```
ollama show llama3.2:3b --modelfile | grep '^FROM'
```

Then give that path to llama.cpp. A model that Ollama runs on MLX may be stored in another format, so this may not work for those.

We tested llama.cpp in two setups. One used its defaults, `llama-server -m <path>`. The other copied four of Ollama's options:

```
llama-server -m <path> -c 4096 -np 1 -b 512 -ub 512
```

Each speed and first-token value is the median of 12 streamed requests, with temperature 0, 128 output tokens and a new prompt start each time. Memory is the process footprint macOS reported after those requests.

| | Ollama | llama.cpp, Ollama's options | llama.cpp, defaults |
| --- | --- | --- | --- |
| Tokens per second, short prompt | 59.2 | 59.6 | 57.2 |
| Tokens per second, 1,550-token prompt | 55.2 | 55.4 | 52.3 |
| First token, short prompt | 77 ms | 75 ms | 104 ms |
| First token, 1,550-token prompt | 2,354 ms | 2,353 ms | 2,429 ms |
| Memory of the model process | 1.0 GB | 1.0 GB | 9.8 GB |

The first two columns are within 3% of each other in every row. The memory row does not count the 2 GB model file, which the system maps from disk.

The prompts were not identical. The same short question came to 47 tokens in llama.cpp and 37 in Ollama, because llama.cpp used the template inside the model file, which adds today's date, and Ollama used its own, which does not.

If you find a large speed difference on your machine, compare the context size, the number of parallel requests and the model file before you blame the tool. The [script in our TTFT post](/blog/time-to-first-token/) ran against both.

## 3. Compare the defaults

These are the defaults of the two versions we ran, with this model.

| | Ollama | llama.cpp (`llama-server`) |
| --- | --- | --- |
| Address | `127.0.0.1:11434` ([docs](https://docs.ollama.com/faq)) | `127.0.0.1:9931` |
| Context size | 4,096 tokens with less than 24 GB of GPU memory, more above that ([docs](https://docs.ollama.com/context-length)) | 84,224 tokens in our test. It adjusts the size to fit memory ([docs](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)) |
| Requests at once | 1 | 4 |
| Prompt longer than that context | Drops part of it and answers 200 | Answers 400: `exceeds the available context size` |
| Idle model | Unloaded after 5 minutes | Stays loaded, according to its `--help` |
| Unknown model name | 404 | Ignores the name and answers with the loaded model |
| API key | None. It accepted a request with a wrong key | Optional, with `--api-key` |

Two of these can hurt you without an error message.

**Ollama can drop part of your prompt.** We put six facts at the start of a prompt of about 5,100 tokens and asked for one of them at the end. We did that 12 times per setup:

| Setup | Tokens the model read | Right answers |
| --- | --- | --- |
| Ollama, context of 4,096 (the default) | 2,050 | 0 of 12 |
| Ollama, context of 16,384 | about 5,100 | 12 of 12 |
| llama.cpp, defaults | about 5,100 | 12 of 12 |

The default gave 0 of 12 through both the OpenAI-style API and Ollama's own, and every OpenAI-style request returned 200. To spot this, compare `usage.prompt_tokens` in the response with the size of the prompt you sent. In Ollama's own API the field is `prompt_eval_count`.

**llama.cpp can take most of your memory.** With its default context, the process used 9.8 GB on top of the 2 GB model file. With `-c 4096` it used 1.1 GB, and with `-c 16384` it used 2.4 GB.

## 4. Fix the default that hurts you

For Ollama, set a larger context and allow parallel requests when you start the server:

```
OLLAMA_CONTEXT_LENGTH=16384 OLLAMA_NUM_PARALLEL=4 ollama serve
```

If Ollama runs as an app or a service, set the variables [the way its FAQ describes](https://docs.ollama.com/faq) and restart it. Each parallel request gets its own full context, so this took 7.3 GB in our test. Lower either number if that is too much.

To get an error instead of a cut prompt, send `"truncate": false` to Ollama's own `/api/chat`. Ours then answered 400 with `request (5055 tokens) exceeds the available context size (4096 tokens)`.

For llama.cpp, set the context yourself:

```
llama-server -m <path> -c 16384
```

Parallel requests matter as soon as you have more than one user. We sent four at the same moment, three times per setup. This is the middle run of each, by total time:

| Setup | First token, fastest to slowest | All four done |
| --- | --- | --- |
| Ollama, defaults | 0.07 to 7.93 s | 10.6 s |
| Ollama, 4 parallel, context of 16,384 | 0.20 s for all | 3.8 s |
| llama.cpp, Ollama's options | 0.07 to 8.03 s | 10.7 s |
| llama.cpp, defaults | 0.44 s for all | 4.3 s |

## 5. Test the model, not the server

Both tools have a URL that looks like a health check. We froze the model process, then killed it, and asked again. "No answer" means none within 3 seconds, or 6 seconds for the chat request:

| Request | Model process frozen | Model process killed |
| --- | --- | --- |
| Ollama `/` | 200, `Ollama is running` | 200, `Ollama is running` |
| Ollama `/api/ps` | 200, model still listed | 200, model still listed |
| Ollama, one-token chat | No answer | 200, Ollama started it again |
| llama.cpp `/health` | No answer | Connection refused |
| llama.cpp, one-token chat | No answer | Connection refused |

Ollama's `/` only tells you that Ollama is up. While the model was frozen, it kept answering 200. llama.cpp's `/health` did notice, and it also answered 503 `Loading model` during startup. Once killed, though, `llama-server` stayed down. Run it under something that restarts it, such as a systemd service.

One small request tests the whole path on either tool:

```
curl -sS -m 30 -w '\n%{http_code}\n' http://127.0.0.1:11434/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2:3b","max_tokens":1,"messages":[{"role":"user","content":"Reply with: ok"}]}'
```

For llama.cpp, change the port to 9931. Both returned 200 and a body with `finish_reason`. On Ollama, the first request after 5 idle minutes also has to load the model, so allow time for that. For hosted models, [what to probe on an AI API](/blog/ai-api-uptime-monitoring/) has the same request for each provider.

Whichever you pick, set the context size yourself. It decided more in our tests than the choice of tool: Ollama got 0 of 12 answers right with its default context and 12 of 12 with a larger one.

## Watch it from outside

That request tells you the model works now; the same request on a schedule tells you when it stops.

A check from outside needs a public URL. Do not open Ollama's port to the internet, because anyone who finds it can use it. Put a proxy that requires a key in front of it. With `llama-server`, start it with `--api-key <key>`. In our local test, a chat request without the key got 401, while `/health` stayed open.

In QuickStatus.dev, click **Add check** and pick **Website or API**. Enter your public chat completions URL and set **Up when** to **Status is 200 OK**. Under **HTTP request**, set the method to POST, add `Content-Type: application/json` and your `Authorization` header under **Request headers**, and paste the JSON body from step 5. Under **Assertions**, add **Body contains** with `finish_reason`. Under **When to alert**, set **Mark down after** to 2 or 3 and **Request timeout** to 30 seconds.

The check sends one tiny request. It does not see GPU memory, judge the answers or notice a prompt that was cut. Ollama unloaded our model after 5 idle minutes, so a check may have to wait for it to load. A model server with no public URL is out of its reach.

If people depend on a model you host, you can send it a real request every 5 minutes for free. [See the plans](/pricing/).
