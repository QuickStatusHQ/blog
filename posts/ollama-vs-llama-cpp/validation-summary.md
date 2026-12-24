# Validation summary

Status
validated

Date: 2026-12-24

Host: Apple M3 Pro, 18 GB, macOS 27.2.1, on mains power. Ollama 0.40.21 (its bundled `llama-server` reports `1.1.0-dev, commit 59b716523`). llama.cpp v1.2.0, official macOS arm64 build b13368, SHA-256 checked against the release. Model: `llama3.2:3b` (Q4_K_M, 2,019,377,376 bytes).

## What was checked

A separate Ollama server was started for the test on port 11500, with an empty model folder and default settings. llama.cpp loaded the same file from that folder. One server ran at a time. Both were called through `/v1/chat/completions` over loopback. Paths are shortened to `<file>`.

## 1. What Ollama starts

```
NAME           ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
llama3.2:3b    a80c4f17acd5    2.6 GB    100% GPU     4096       llamacpp    4 minutes from now

llama-server --model <file> --port 53409 --host 127.0.0.1 --no-webui --offline -c 4096 -np 1 --log-verbosity 4 --no-log-prefix --no-log-timestamps --no-jinja --chat-template chatml --flash-attn auto -b 512 -ub 512 --context-shift --keep 4
```

Ollama's log: `vram-based default context total_vram="13.3 GiB" default_num_ctx=4096`.

## 2. Speed, memory and load time

Streamed, temperature 0, 128 output tokens, a new random start for every prompt. 4 rounds of 3 requests, server restarted each round, order reversed every other round. n=12: median (lowest-highest).

```
short prompt (37 tokens in Ollama, 47 in llama.cpp)
ollama                       first token   77 ms (66-85)      59.2 tok/s (58.7-59.4)
llama.cpp, Ollama's options  first token   75 ms (64-83)      59.6 tok/s (58.8-59.9)
llama.cpp, defaults          first token  104 ms (65-128)     57.2 tok/s (55.5-57.4)

long prompt (1543 tokens in Ollama, 1553 in llama.cpp)
ollama                       first token 2354 ms (2352-2373)  55.2 tok/s (52.9-55.4)
llama.cpp, Ollama's options  first token 2353 ms (2351-2355)  55.4 tok/s (54.9-55.6)
llama.cpp, defaults          first token 2429 ms (2427-2455)  52.3 tok/s (51.3-52.4)

                             load, 4 starts (s)         memory (macOS footprint)
ollama                       0.62 0.95 0.59 0.87        1038 MB
llama.cpp, Ollama's options  0.70 0.48 0.67 0.49        1048 MB
llama.cpp, defaults          2.06 1.65 1.58 1.47        9781-9844 MB
```

"Ollama's options" are `-c 4096 -np 1 -b 512 -ub 512`; the other options in section 1 were not copied. The footprint does not count the mapped model file. The first starts of the newly downloaded llama.cpp took about 10 s and are not in the table. The default run logged `n_slots = 4, n_ctx_slot = 84224, kv_unified = 'true'`.

Footprint of llama.cpp with only the context set, 4 slots:

```
            after one short request   after 3 short and 3 long requests, as in the benchmark
-c 4096      610 MB                   1053 MB
-c 16384    1954 MB                   2398 MB
```

The post uses the second column.

## 3. Prompt longer than the context

A 5,065-token request:

```
ollama, defaults                       200, prompt_tokens 2050
llama.cpp -c 4096 -np 1                400 request (5065 tokens) exceeds the available context size (4096 tokens), try increasing it
llama.cpp, defaults, 100,035 tokens    400 request (100035 tokens) exceeds the available context size (84224 tokens), try increasing it
ollama /api/chat, "truncate": false    400 request (5055 tokens) exceeds the available context size (4096 tokens), try increasing it
```

Recall test: six facts, 5,000 filler words, then a question about one fact. Two sets of facts, 12 questions, temperature 0. The first Ollama row used `/v1/chat/completions` and a server with default settings; the next two used `/api/chat` with `num_ctx`.

```
ollama, defaults       right 0/12   prompt tokens 2050        all 12 answered 200
ollama num_ctx 4096    right 0/12   prompt tokens 2050        "There is no door code mentioned in the text."
ollama num_ctx 16384   right 12/12  prompt tokens 5096-5097
llama.cpp defaults     right 12/12  prompt tokens 5106-5107
```

An earlier single question ("What is the door code? Answer with the number, or say you do not know.") got "I don't know." from Ollama even with the whole prompt (5,055 tokens), and the right code from llama.cpp. It could not show the effect of the cut, so the 12-question test replaced it.

## 4. Four requests at once

150 output tokens each, three runs. First-token times in ms.

```
ollama, defaults            82 2871 5774 8493   74 2676 5296 7912   69 2682 5294 7934   wall 11.1 10.5 10.6 s
llama.cpp, Ollama's options 65 3005 5736 8497   67 2689 5310 7919   67 2717 5338 8032   wall 11.1 10.5 10.7 s
llama.cpp, defaults         435 435 435 437     303 303 303 305     285 286 286 290     wall 4.3 4.1 4.4 s
ollama, tuned               308 308 308 309     197 197 197 198     185 185 185 185     wall 3.9 3.8 3.8 s
```

"Tuned" is `OLLAMA_CONTEXT_LENGTH=16384 OLLAMA_NUM_PARALLEL=4`. Ollama then started `llama-server` with `-c 65536 -np 4`; footprint 7349 MB.

## 5. Templates

llama.cpp `/apply-template` for the message "hi" returned a system block with `Cutting Knowledge Date: December 2023` and `Today Date: 24 Dec 2026`. `ollama show --template` has the first line and no date line.

## 6. Health URLs

The model process was frozen with SIGSTOP, then killed with SIGKILL. 3 s limit on GET requests, 6 s on the chat request.

```
                      healthy                  frozen                   killed
ollama /              200 Ollama is running    200 Ollama is running    200 Ollama is running
ollama /api/version   200                      200                      200
ollama /api/ps        200 model listed         200 model listed         200 model listed
ollama /health        404                      404                      404
ollama chat           200                      no answer                200
llama.cpp /health     200 {"status":"ok"}      no answer                connection refused
llama.cpp /v1/models  200                      no answer                connection refused
llama.cpp chat        200                      no answer                connection refused
```

For llama.cpp the server and the model are one process. During startup `/health` answered 503 `Loading model`. Unknown model name: Ollama 404 `model 'nope:1b' not found`; llama.cpp 200.

`--api-key testkey`: `/health` without a key 200, chat without a key 401 `Invalid API Key`, chat with the key 200. Ollama with `Authorization: Bearer wrong`: 200.

## 7. Commands in the post

`ollama show llama3.2:3b --modelfile | grep '^FROM'` printed `FROM <folder>/blobs/sha256-dde5aa3f...`. That path was the `-m` argument in every llama.cpp run here.

`ollama run llama3.2:3b "Say hi"` loaded the model and `ollama ps` then listed it as in section 1.

The curl request in step 5, sent to a server with default settings (Ollama on test port 11500), ended with:

```
ollama     "message":{"role":"assistant","content":"ok"},"finish_reason":"length"  ... 200
llama.cpp  "finish_reason":"length" ... 200
```

llama.cpp was listening on `127.0.0.1:9931`. Ollama's default port 11434 comes from its FAQ. The script from the TTFT post printed a first answer token at 56 ms for Ollama and 145 ms for llama.cpp, one run each right after loading.

Idle unload: with default settings, Ollama no longer listed the model 300 s after its last request. The next one-token request took 0.60 s, including the load.

## 8. Not run

- NVIDIA or AMD GPUs, CPU only, Linux, Windows, and models that do not fit in memory.
- Models that Ollama runs on MLX. Ollama's 0.40.0 release notes are the source for that.
- Ollama's larger default contexts on 24 GB and up. They come from its documentation.
- An idle `llama-server`. `--help` for 1.2.0 lists `--sleep-idle-seconds` as disabled by default.
- Setting the variables for the Ollama app or a system service.
- `llama-server` router mode, which serves several models.
- A public deployment of either server, a proxy with a key in front of Ollama, systemd and Docker restart policies.
