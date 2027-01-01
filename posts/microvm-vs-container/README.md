---
title: "MicroVM vs container for AI agents: what each one stops"
seo_title: "MicroVM vs container: the same test in three tools"
description: "A microVM has its own Linux kernel, and containers share one. We ran one script in Docker, Apple's container and Docker Sandboxes to see what gets out."
section: Monitoring
cover:
  label: "hook"
  chain:
    steps:
      - { text: "sandbox", state: ok }
      - { text: ".git", state: ok }
      - { text: "Mac", state: fail }
next:
  - slug: mcp-code-mode
    when: "My agent writes its own scripts"
  - slug: mcp-elicitation
    when: "A person must approve the action"
  - slug: ai-agent-uptime-monitoring
    when: "What else does my agent depend on?"
date: "2027-01-01"
validated: "2027-01-01"
# Target keyword: microvm vs container (secondary: microvm vs vm, docker sandbox vs container, sandbox vs vm).
# Page one on 2026-12-29: Fly.io, Vercel, InsForge, a Hugging Face post, a personal blog, Docker, Northflank, a Medium post, Blaxel. Mostly explain the kernel difference; in the nine pages we read on the topic, none runs the same test in both and shows the output.
---
A microVM is a small virtual machine with its own Linux kernel. Containers on the same machine share one kernel. That makes a microVM the better choice for code you do not trust, such as the code an AI agent writes. But neither protects the project folder you share with it, or an API key you pass in. This is what we would use:

| What you run | What we would use |
| --- | --- |
| Your own code and tests | A container |
| An AI agent that [writes its own scripts](/blog/mcp-code-mode/), or a stranger's code, on your Mac | A microVM. Docker Sandboxes runs agents in one, limits the network and can keep the key outside |
| Code you do not trust, on a Linux server | [Firecracker](https://firecracker-microvm.github.io/) or [Kata Containers](https://katacontainers.io/), which use microVMs, or [gVisor](https://gvisor.dev/docs/), which puts its own kernel in front of the real one. We did not test these |

We ran one script in three tools on a Mac. It tries things you would not want an agent to do. These are the results with each tool's normal settings. Every Yes is a risk:

| What we checked | Container | Apple's microVM | Docker Sandboxes |
| --- | --- | --- | --- |
| Share a kernel with others | Yes | No | No |
| Read the API key we passed in | Yes | Yes | Yes |
| Load a page from the internet | Yes | Yes | Allowed sites only |
| Reach a local server on the Mac | Yes | No | No |
| Leave code that runs later on the Mac | Yes | Yes | Yes |

The local server listened only on `localhost`. Apple's microVM could still reach one that listens on all addresses.

The tools were [Docker Desktop](https://docs.docker.com/get-docker/) 4.99.0, Apple's [`container`](https://github.com/apple/container/releases) 1.8.0, which needs macOS 26, and [Docker Sandboxes](https://docs.docker.com/sandboxes-cli/install/) 0.57.0. The script and its full output are in the report linked under the title.

## 1. Know what the separate kernel protects

Code can break out of a container through a bug in the kernel, or in the software that starts containers. [One bug in runc](https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv), fixed in version 1.1.12, gave containers access to the server's files. Code in a microVM also has to break out of a virtual machine.

On a Mac, Docker Desktop runs all containers in one virtual machine. They share a kernel with each other, but not with macOS. Keep it updated, because versions before 4.44.3 have [a bug that lets a container control Docker itself](https://docs.docker.com/desktop/release-notes/).

The separate kernel costs little. Apple's microVM took 0.67 seconds to start and stop, and a container took 0.18. Each idle microVM used 277 MB.

## 2. Give the agent its own clone

A git hook is a script that git runs for you, for example before each commit. In all three tools, our script could leave one in the shared project folder. The next `git commit` on the Mac ran it, and `git status` had shown nothing.

This does not take an attacker. We asked a real agent, OpenCode, to fix a bug and set up a hook that runs the tests. It did both, and its commit did not list the hook.

So let the agent work in a copy:

```
git clone --no-local my-project agent-copy
```

Keep `--no-local`. Without it, the copy shares files with the original, and code in both microVM tools could damage the original repository.

When the agent has made a commit, fetch it and read the diff before you merge:

```
cd my-project
git fetch ../agent-copy
git diff HEAD FETCH_HEAD
git merge FETCH_HEAD
```

The hook stays in the copy. Do not run git inside `agent-copy` on your Mac, because its hooks would run. In the diff, look for files that can run by themselves: build and test scripts, `.husky/`, `.vscode/tasks.json` and the settings of your own coding agent.

Docker Sandboxes can make the copy for you:

```
sbx create --clone --name my-agent opencode .
git fetch sandbox-my-agent
```

The agent can still read your original folder there, including `.env`. Move secrets out first.

## 3. Keep keys out of the sandbox

Code that can read a key can also send it away. Docker Sandboxes can keep the key on the Mac and add it to requests on their way out:

```
sbx secret set openai --sandbox my-agent
```

We ran OpenCode like this with a Mistral key, which needs `sbx secret set-custom` instead. The agent saw only a placeholder, and its requests still worked. With Docker or Apple's `container`, you need your own proxy outside the sandbox that adds the key.

The agent can still use the key, so give it one of its own, with a spending limit.

Docker Sandboxes also lets the agent [sign in with your SSH keys](https://docs.docker.com/sandboxes/security/defaults/) by default. To turn that off, Docker's documentation says to run `sbx settings set ssh.agentForwardingEnabled false`, then `sbx daemon restart`. We did not test this.

## 4. Test a closed network with an IP address

Docker and Apple's tool can both create a network without internet access. Docker's was closed. Apple's was not: a page loaded in 10 of 16 runs. Check yours a few times, because the other six runs timed out and looked safe:

```
container network create --internal closed
container run --rm --network closed alpine \
  wget -T 5 -qO- https://1.1.1.1/cdn-cgi/trace
```

If this prints lines such as `h=1.1.1.1`, the network is open. Use an IP address as shown. A test with a name fails even when the network is open, because only the name lookup is blocked.

This is [an open bug](https://github.com/apple/container/issues/2062), and it depends on the Mac's network settings, which a VPN can change. Until it is fixed, use `--network none` for code that needs no network.

Most agents need some network. Docker Sandboxes blocks every site that is not on its list. GitHub worked in our test, but `example.com` needed our approval. Data can still leave through any site you allow.

Use a microVM when you do not trust the code, and do not trust what it leaves in your project either.

## Get an alert when your sandbox provider is down

If you rent sandboxes instead of running them, your agent stops when the provider does. In QuickStatus.dev, click **Add check**, pick **Vendor**, and search for your provider. E2B, Fly.io, Vercel and Cloudflare are in the list. You get an alert after the provider's status page reports a major or critical incident. To test your own account and key too, see [what to check for an AI agent](/blog/ai-agent-uptime-monitoring/).

If your agent runs in someone else's sandbox, you can watch that provider and your own API on the free plan, which includes 5 vendor checks and 10 other checks. [Compare the plans](/pricing/).
