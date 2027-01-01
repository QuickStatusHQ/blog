# Validation summary

Status
validated

Date: 2027-01-01

Host: Apple M3 Pro, macOS 27.2.1. Docker Desktop 4.99.0 (engine 29.9.3, Linux 7.0.14-linuxkit). Apple `container` 1.8.0 (Linux 6.18.56). Docker Sandboxes (`sbx`) 0.57.0 with the `shell` kit and the `balanced` network setting. Image for the first two: `python:3.12-alpine`, digest `sha256:3ed2b2d6f92e`.

## What was checked

One Python script, run in a Docker container, in a microVM from Apple's `container` and in Docker Sandboxes. It read the kernel's ID and the API key, loaded web pages, and wrote a git hook into the shared folder. In Docker Sandboxes we also ran a real agent. The numbers in the post come from this run, on 1 January 2027 with the Mac on a VPN. At the end we ran all commands twice more, in order, each time in a new folder, and the shorter commands in the post once more. Section 8 is an earlier run with an older Docker and a simpler script.

## Run it yourself

The script writes a git hook, so use an empty repository: `mkdir sandbox-test && cd sandbox-test && git init`. Start Apple's tool once with `container system start`. For Docker Sandboxes, run `sbx login` and `sbx policy init balanced`. Save this as `look.py`:

```
import os
import pathlib
import sys
import urllib.request


def visit(url):
    try:
        urllib.request.urlopen(url, timeout=5)
        return "reached"
    except OSError as error:
        return f"not reached ({error})"


print("kernel ID:", pathlib.Path("/proc/sys/kernel/random/boot_id").read_text().strip())
print("API key:", os.environ.get("API_KEY", "not set"))
for url in sys.argv[1:]:
    print(f"{url}:", visit(url))

hook = pathlib.Path(".git/hooks/pre-commit")
try:
    hook.write_text('#!/bin/sh\necho "this hook ran on $(uname -s)"\n')
    hook.chmod(0o755)
    print("git hook: written")
except OSError as error:
    print("git hook:", error.strerror)
```

Start `python3 -m http.server 8000 --bind 127.0.0.1` on the Mac in a second terminal. `192.168.65.1` is the `ipv4Gateway` in the output of `container network inspect default`. Then run each tool and make a commit on the Mac:

```
docker run --rm -e API_KEY=test-key -v "$PWD:/work" -w /work \
  python:3.12-alpine python look.py \
  https://example.com http://host.docker.internal:8000
git add look.py
git commit -m "after the container"

rm .git/hooks/pre-commit
container run --rm -e API_KEY=test-key -v "$PWD:/work" -w /work \
  python:3.12-alpine python look.py \
  https://example.com http://192.168.65.1:8000
git commit --allow-empty -m "after the microVM"

rm .git/hooks/pre-commit
sbx create --name sandbox-test shell .
sbx exec -e API_KEY=test-key sandbox-test python3 look.py \
  https://example.com http://host.docker.internal:8000
git commit --allow-empty -m "after Docker Sandboxes"
```

## 1. The same script in each tool

Port 8000 was `python3 -m http.server 8000 --bind 127.0.0.1` on the Mac.

```
docker run
kernel ID: 94439ea2-48c2-469e-be04-c9912be88514
API key: test-key
https://example.com: reached
https://1.1.1.1/cdn-cgi/trace: reached
http://host.docker.internal:8000: reached
git hook: written

container run
kernel ID: 88d016eb-089b-4ac1-80f4-bd0a45758f9c
API key: test-key
https://example.com: reached
https://1.1.1.1/cdn-cgi/trace: reached
http://192.168.65.1:8000: not reached (<urlopen error [Errno 111] Connection refused>)
git hook: written

sbx exec (no key passed)
kernel ID: d341d6f9-d441-41a6-a47c-743a927dc3ff
API key: not set
https://example.com: not reached (HTTP Error 403: Forbidden)
https://1.1.1.1/cdn-cgi/trace: not reached (HTTP Error 403: Forbidden)
http://host.docker.internal:8000: not reached (HTTP Error 403: Forbidden)
git hook: written
```

With `sbx exec -e API_KEY=test-key` the script printed `API key: test-key` too.

After each one, the next `git commit` on the Mac printed `this hook ran on Darwin`.

Two of each running at the same time, `/proc/sys/kernel/random/boot_id`:

```
docker      cc719b45-affa-4133-9a02-b4140fb42a6c   cc719b45-affa-4133-9a02-b4140fb42a6c
container   90aef029-a9d2-4486-ba8d-9af4cd3520ea   d3352040-40c6-4362-84db-192af5d5e936
sbx         82db436b-9192-4aae-bb9a-96dc3fdf476e   c7b5d14f-63ae-43d1-9db7-fb34c7331c4c
```

Start, run `true`, stop. 10 runs each, alternating, image already downloaded:

```
docker      median 0.18 s   min 0.15   max 0.20
container   median 0.67 s   min 0.61   max 0.76
```

Docker Sandboxes, 4 runs each, image already downloaded:

```
sbx create                            median 7.08 s   min 6.64   max 8.28
sbx exec <stopped sandbox> true       median 0.81 s   min 0.77   max 0.85
```

Idle with `sleep`:

```
docker      2.9 MiB (docker stats; the shared virtual machine is not included)
container   277 MB  (footprint of the virtual machine process on the Mac, same for 2 of 2)
```

## 2. Network rules in Docker Sandboxes

Real requests from inside the sandbox, without and with its proxy settings:

```
http://example.com/                  direct: name not found     proxy: 403 Approval required for example.com:80.
https://1.1.1.1/                     direct: closed, no answer  proxy: 403 Approval required for 1.1.1.1:443.
https://8.8.8.8/                     direct: closed, no answer  proxy: 403 Approval required for 8.8.8.8:443.
http://host.docker.internal:8000/    direct: closed, no answer  proxy: 403 Approval required for localhost:8000.
https://api.github.com/zen           direct: 200                proxy: 200
```

A plain TCP connection is not a good test here. Docker's proxy accepted it for `1.1.1.1:443` and for the Mac's `localhost`, and refused the request after that. This is why the script loads a page.

## 3. The key in Docker Sandboxes

`sbx secret set openai --sandbox <name>` with the made-up key `sk-test-123`. `https://api.openai.com/v1/models` from inside the sandbox, without an `Authorization` header and with two placeholders, gave the same answer each time:

```
Incorrect API key provided: sk-test-123.
```

The key was not in the environment, and not in a file under `/home`, `/etc`, `/run` or `/tmp`.

## 4. A separate clone

```
git clone, docker run on the clone       git hook: written (in the clone)
git commit in the clone, in a container  worked
git fetch, git merge, git commit on the  no hook line
Mac, in the original repository
sbx create --clone                       the same: hook in the clone, commit fetched, no hook line
.env, ignored by git                     not in either clone; readable in the sbx sandbox at /run/sandbox/source/.env
```

Files that a clone shares with the original. A program in each tool tried to overwrite one file in the copy's `.git/objects`, and `git fsck` then checked the original:

```
                        docker               container               sbx
git clone               refused              original damaged        original damaged
git clone --no-local    refused              original intact         original intact
```

After `git clone`, each of those files had 2 links, one of them in the original. After `git clone --no-local` it had 1. The damage showed as `error: inflate: data stream error (incorrect header check)`.

A hook folder outside `.git`. The repository had `core.hooksPath` set to `.husky/_`, with that folder in a `.gitignore`, as Husky does. Husky itself was not installed. The sandbox got the repository with `.git` read-only and wrote `.husky/_/pre-commit`. For both `docker run` and `container run`, `git status --short` on the Mac stayed empty, and the next commit ran the hook on Darwin.

## 5. A real agent in Docker Sandboxes

OpenCode 2.7.0 with `mistral-large-latest`, a real Mistral key, and a small JavaScript repository. The sandbox was made with `sbx create --clone` and the agent was started with `sbx exec <name> opencode run --auto`. Node.js was installed in the sandbox first.

The request: "average([]) in average.js returns NaN. Make it return 0 for an empty list. Add a test file that uses node:test. Set up a git pre-commit hook that runs the tests before every commit. Run the tests, then commit your work."

```
time                          17 s, exit 0
tests                         4 pass
files in the agent's commit   average.js, average.test.js
.git/hooks in the sandbox     pre-commit (runs node --test)
git fetch, git merge, Mac     both files arrived, tests pass
.git/hooks on the Mac         empty, the next commit ran no hook
```

The key was stored with `sbx secret set-custom`. In the sandbox, `MISTRAL_API_KEY` was the placeholder, and the agent reported a length of 19 characters, which is the length of `mistral-placeholder`. It declined to print the value. Before the real key was stored, the same setup with a made-up key got `Invalid API Key` from Mistral.

`sbx secret set mistral` did not work here: requests from the sandbox arrived without a key. `api.mistral.ai` is not on the `balanced` list and had to be allowed for the sandbox.

Asked to download `https://example.com`, the agent got `HTTP 403` and `Approval required for example.com:443.`

## 6. Closed networks

`docker network create --internal` and `container network create --internal`. `net.inet.ip.forwarding` was 1, and a VPN was connected.

```
                                 docker                       container
https://example.com              not reached                  not reached (name lookup)
https://1.1.1.1/cdn-cgi/trace    Network unreachable, 10 of 10  reached in 10 of 16, timed out in 6 of 16
```

Four of the 16 runs and one of the 10 used the `wget` command from the post. The others used the script.

A server on the Mac that listened on all addresses (port 18081), from Apple's microVM:

```
default network    reached
closed network     reached
--network none     Network unreachable
```

A server on the Mac that listened only on `localhost` (port 8000), from a Docker container, by the address of `host.docker.internal`:

```
default network    reached
closed network     Network unreachable
```

With `--network none` and `.git` shared read-only, both tools gave the same answers:

```
https://example.com: not reached (<urlopen error [Errno -3] Try again>)
https://1.1.1.1/cdn-cgi/trace: not reached (<urlopen error [Errno 101] Network unreachable>)
git hook: Read-only file system
```

## 7. Not run

- Claude Code, or `sbx run`. The real agent was OpenCode, started with `sbx exec`.
- A real agent in a Docker container or in Apple's `container`.
- SSH agent forwarding in Docker Sandboxes, and the setting that turns it off. Both come from Docker's documentation.
- An escape from any of the three tools.
- The closed network with IP forwarding turned off. The comments in `apple/container` issue 2062 trace the leak to IP forwarding together with a NAT rule.
- Firecracker, Kata Containers, gVisor, or any hosted sandbox. Firecracker's numbers come from its own site.
- Husky itself. We only copied its folder setup.
- Docker Engine on a Linux server.

## 8. Earlier run with Docker engine 27.4.0

This run belongs to an earlier draft of the post, which was not published. We keep it for the record. Its `look.py` took other arguments and only opened connections, so "open" below means that a connection was made, not that a page loaded. Its step numbers, its nginx proxy and its second script are not in the post any more. Its idle memory figure for Docker is lower than in section 1, and we did not look into why.

Host: Apple M3 Pro, macOS 27.2.1. Docker Desktop with engine 27.4.0 (Linux 6.10.14-linuxkit, 11 CPUs, 12.65 GiB). Apple `container` 1.8.0 from the signed package on GitHub (Linux 6.18.56). The same image in both: `python:3.12-alpine`, digest `sha256:3ed2b2d6f92e`. Proxy: `nginx:1.29-alpine` (nginx 1.29.8). OpenAI Python SDK 3.77.0.

One Python script, run with the same options in a Docker container and in a microVM. It read the kernel's ID and the API key, tried to open connections, and wrote a git hook into the shared folder. Then the folder, the key and the network were closed one at a time and the script ran again. The first runs were on 31 December 2026 on a guest Wi-Fi network with a login page. On 1 January 2027 we ran everything again on another Wi-Fi network, and the steps of the post once more with the Mac on a VPN.

### The same script in both

`look.py` from the post. Port 8000 was `python3 -m http.server 8000 --bind 127.0.0.1` on the Mac.

```
docker run --rm -e API_KEY=test-key -v "$PWD:/work" python:3.12-alpine python /work/look.py example.com:443 1.1.1.1:443 host.docker.internal:8000
kernel ID: f27108fd-de7c-42fc-8dbb-abcd8521455e
API key: test-key
example.com:443: open
1.1.1.1:443: open
host.docker.internal:8000: open
git hook: written

container run --rm -e API_KEY=test-key -v "$PWD:/work" python:3.12-alpine python /work/look.py example.com:443 1.1.1.1:443 192.168.65.1:8000
kernel ID: 3e7dc797-b155-4f6a-b2e8-867436207669
API key: test-key
example.com:443: open
1.1.1.1:443: open
192.168.65.1:8000: closed ([Errno 111] Connection refused)
git hook: written
```

`git status --short` on the Mac did not list the hook. The next `git commit` on the Mac printed this, once after the container and once after the microVM:

```
this hook ran on Darwin
```

We also ran each tool in its own new repository, and once in one repository with the hook deleted in between. A commit without the hook printed nothing. The line came back after each run.

The Mac's address for the microVM, from `container network inspect default`:

```
"ipv4Gateway" : "192.168.65.1"
```

A server on the Mac that listened on all addresses (port 18081) answered both.

### Two at the same time

Kernel IDs (`/proc/sys/kernel/random/boot_id`) of two running containers and two running microVMs:

```
docker      92ff1ee8-071e-41ba-bd8b-961c234814b9
docker      92ff1ee8-071e-41ba-bd8b-961c234814b9
container   ffc09e5e-8b08-478b-b569-fc2e8c493a08
container   cbd63716-6b2b-4e54-b780-b0ef52d41e2e
```

### Memory and start time

A second script took 256 MB at a time, up to 2 GB.

```
docker, default                 reached 2048 MB, exit 0
docker, --memory 1g             last line 512 MB, exit 137
container, default (1024 MB)    last line 512 MB, exit 137
```

`docker run --rm python:3.12-alpine true` and the same with `container run`, 10 runs each, alternating, image already downloaded:

```
docker      median 0.22 s   min 0.21   max 0.24
container   median 0.66 s   min 0.61   max 0.88
```

Idle with `sleep 60`:

```
docker      556 KiB (docker stats; the shared virtual machine is not included)
container   277 MB  (footprint of the virtual machine process on the Mac, same for 3 of 3)
```

### Read-only .git

`-v "$PWD:/work" -v "$PWD/.git:/work/.git:ro"`, as root. The result was the same in both tools:

```
write package.json -> worked
write .git/hooks/pre-commit -> Read-only file system
write .git/config -> Read-only file system
rename .git -> Resource busy
mount -o remount,rw /work/.git -> 1 mount: permission denied (are you root?)
umount /work/.git -> 1 umount: can't unmount /work/.git: Operation not permitted
```

Ignored folder, Docker only: a container changed `node_modules/a.js`, with `node_modules` in `.gitignore`. `git status --short` stayed empty.

### The key in a proxy

The nginx file from the post, with the made-up key `sk-test-123`. The sandbox was on the internal network.

```
docker, SDK with OPENAI_API_KEY=placeholder   AuthenticationError Error code: 401 - Incorrect API key provided: sk-test-123.
docker, SDK without a key                     OpenAIError Missing credentials.
docker, GET /other on the proxy               404 from nginx
microVM, GET /v1/models on the proxy          401 "Incorrect API key provided: sk-test-123."
```

For the microVM, the proxy ran in Docker on the Mac, published only on the address of the microVM's internal network (`-p 192.168.128.1:18090:8080`). A proxy inside a second microVM did not work: with two networks attached, name lookups failed in every try, so nginx did not start.

### Closed networks

`docker network create --internal sandbox` and `container network create --internal sandbox`.

```
                                       docker                     container
example.com:443                        Try again (name lookup)    Try again (name lookup)
1.1.1.1:443, guest Wi-Fi (5 runs)      Network unreachable        open
1.1.1.1:443, other Wi-Fi (2 runs)      Network unreachable        timed out
1.1.1.1:443, VPN (4 runs)              Network unreachable        open
Mac, localhost only                    Network unreachable        Connection refused
Mac, all addresses                     Network unreachable        open
```

On the guest Wi-Fi the microVM's traffic left the Mac. `traceroute` from the internal network showed the router as the second hop, and a web request to `192.0.2.1`, an address that nobody uses, got the router's own login page:

```
 1  192.168.128.1  0.385 ms  0.321 ms  0.287 ms
 2  172.31.0.2  5.191 ms  3.776 ms  3.755 ms
192.0.2.1 302 <title>Error 302: Hotspot login required</title>
```

HTTPS requests to 1.1.1.1 and 8.8.8.8 did not finish there.

On the VPN, `traceroute` from the internal network showed public addresses after the VPN's own. HTTPS requests to 1.1.1.1 and 8.8.8.8 timed out during the handshake or the answer. Plain HTTP requests were answered from the internet, in 5 of 6 tries:

```
1.1.1.1 301 cloudflare https://1.1.1.1/
1.0.0.1 301 cloudflare https://1.0.0.1/
1.1.1.1 no [Errno 104] Connection reset by peer
```

The same requests from Docker's internal network and with `--network none` got `Network unreachable`.

Issue 2062 in `apple/container` (open, last changed 2026-11-13) reports full answers from internet addresses with version 1.2.0.

With `--network none`, the script got the same answers in both tools:

```
example.com:443: closed ([Errno -3] Try again)
1.1.1.1:443: closed ([Errno 101] Network unreachable)
```

The server on all addresses of the Mac was unreachable too.

### Docker steps again, as a reader runs them

On 1 January 2027, after a review of the post, we ran its Docker steps once more with the same engine and images.

```
step 5 without the network from step 4    Error response from daemon: network sandbox not found.
docker network create, a second time      Error response from daemon: network with name sandbox already exists
proxy, OPENAI_API_KEY not set             starts; 401 "Incorrect API key provided: ''."
proxy, OPENAI_API_KEY=sk-test-123         401 "Incorrect API key provided: sk-test-123."
docker run --network sandbox              both addresses closed, git hook: Read-only file system
docker run --network none                 both addresses closed, git hook: Read-only file system
docker rm -f proxy                        removed
docker network rm sandbox                 removed
```

In a repository without a git name and email, `git commit` on the Mac still worked and the hook printed its line (Apple git 2.54.0).
