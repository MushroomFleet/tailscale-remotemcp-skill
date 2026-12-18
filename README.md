# tailscale-remotemcp

**Use the MCP servers on your GPU desktop from any laptop, over your private Tailscale network.**

`tailscale-remotemcp` is an agent skill for Claude Code. It registers and calls MCP servers running on a remote desktop, here a machine with an RTX 4090 and 24 GB of VRAM, from a lightweight client machine. Tool calls travel across your Tailscale tailnet. The heavy generative work stays on the desktop, and the laptop only needs an MCP client and a Tailscale connection.

The first server it has been tested with is **Narwhallice**, a local music-generation app with its own built-in MCP server.

---

## Why

Many creative AI tools now ship with an MCP server so agents can drive them directly and quickly. Those servers usually only run on the machine where the app is installed, which is normally the machine with the GPU.

This skill keeps the model weights, VRAM and generation where they are, and makes the tools available everywhere else:

- A Windows laptop, a Mac or even a cheap Chromebook can drive a 24 GB GPU workstation.
- It works from home, from the office, or over a mobile 5G connection, as long as both machines are online in Tailscale.
- Nothing is exposed to the public internet.

It is a sibling of `tailscale-comfyui`, which drives ComfyUI on the same desktop for image and video generation. That skill drives one app's HTTP API. This one makes whole MCP servers appear as native tools in the laptop's agent.

---

## How it works

```
LAPTOP (agent / MCP client)                      4090 DESKTOP (MCP host, Windows)
  Claude Code  ──── HTTPS over tailnet ────►  tailscale serve :443  (tailnet only)
                                                ├─ /                 ─► 127.0.0.1:8096  mcp-proxy  (scheduled task, headless)
                                                │                         ├─ /servers/narwhallice/mcp ─► Narwhallice MCP
                                                │                         └─ /servers/<next>/mcp      ─► ...
                                                └─ /narwhallice-out/ ─► the app's output folder (read-only)
```

- **On the desktop**, [`mcp-proxy`](https://github.com/sparfenyuk/mcp-proxy) launches each stdio-only MCP server from a JSON servers file and re-exposes it as Streamable HTTP, giving each one its own path. It listens on `127.0.0.1` only and accepts requests addressed to the desktop's Tailscale name (`--allowed-host`).
- **A launcher script and a scheduled task** start the proxy at every sign-in with no visible window, load any token the server needs from where the desktop already keeps it, and restart the proxy if it exits.
- **`tailscale serve`** publishes the proxy as HTTPS on the desktop's MagicDNS name, visible only inside your tailnet. It can also share an app's output folder read-only, so generated files can be downloaded.
- **On the laptop**, the skill checks both machines are online, probes the server and lists its tools before anything is registered, then adds it to Claude Code as an HTTP MCP server.
- **A small registry file** (`~/.tailscale-remotemcp/registry.json`) records every remote server: how it is hosted, its URL, its client name, how its output files come back, and when it was last verified.

Adding another server takes one more entry in the desktop's servers file, then the same probe and register steps.

---

## What the skill does

| Step | Where | What happens |
|---|---|---|
| 0. Preflight | Laptop, every session | Confirms both machines are online in Tailscale, resolves the desktop's MagicDNS name, and reports whether the link is direct or relayed |
| 1. Host setup | Desktop, once | Installs `mcp-proxy`, writes the servers file and launcher, registers the headless scheduled task, and publishes it with `tailscale serve` |
| 2. Probe | Laptop | Runs a raw MCP `initialize`, `tools/list` and one read-only tool call, proving the full path works and that the server's token arrives |
| 3. Register | Laptop, once per server | `claude mcp add --transport http ...`, so tools appear as `mcp__<name>-remote__<tool>` in new sessions |
| 4. Outputs | Desktop once, then laptop | Shares the output folder read-only over the tailnet and downloads results to the laptop |
| 5. Use | Laptop | Calls the tools and handles long-running renders |

The skill labels every command with the machine it runs on, and includes a failure guide covering an offline desktop, relayed connections, `421 Invalid Host header`, missing serve config, wrong paths, missing headers, tokens that don't arrive, hidden-window problems, expired sessions, tool timeouts and failed downloads.

---

## Requirements

**Both machines**
- Tailscale installed, signed in to the same tailnet, and online

**Desktop (MCP host)**
- Windows, with PowerShell 7.3 or later (`pwsh`)
- The MCP servers you want to share, such as Narwhallice, already working locally
- [`uv`](https://github.com/astral-sh/uv) and [`mcp-proxy`](https://github.com/sparfenyuk/mcp-proxy) (`uv tool install mcp-proxy`)

**Laptop (client)**
- [Claude Code](https://docs.claude.com/en/docs/claude-code) with this skill installed
- PowerShell 7.3 or later (`pwsh`); the skill's commands are written for it
- The `tailscale` command available in the terminal

### Platforms

- **Windows → Windows** is the tested setup.
- **macOS clients** should work: use Tailscale's Standalone app, enable *Settings → CLI integration* so `tailscale` is on your PATH, and install PowerShell with `brew install powershell`. Untested.
- **ChromeOS clients** should work from the Linux container with `pwsh` installed. Run Tailscale inside the container as well, because the Android app may not carry the container's traffic. Untested.
- **macOS or Linux desktops:** give [PROVIDER-INSTALLATION.md](PROVIDER-INSTALLATION.md) to your agent and ask for the equivalent steps (for example `launchd` or `systemd` in place of the scheduled task).

### Claude desktop app and claude.ai

- **Claude desktop app:** supported through a stdio bridge (`mcp-proxy --transport streamablehttp <url>`) in its MCP config.
- **claude.ai web and mobile custom connectors:** not supported. Those connections start from Anthropic's cloud, which is not on your tailnet.

---

## Installation

Copy the skill folder (containing `SKILL.md`) into your Claude Code skills directory:

```powershell
# Windows / macOS / Linux, from the repo root
Copy-Item -Recurse ./tailscale-remotemcp "$HOME/.claude/skills/"
```

Then ask Claude Code to set up a remote MCP server, for example *"set up Narwhallice on the desktop with tailscale-remotemcp"*. The skill walks through host setup, probing and registration, and fills in the registry as it goes.

**For a full step-by-step walkthrough, use the two installation guides. Each machine has its own, so you can set up both sides in parallel, with one agent per machine:**

- **[PROVIDER-INSTALLATION.md](PROVIDER-INSTALLATION.md):** the GPU workstation that runs the MCP servers.
- **[CONSUMER-INSTALLATION.md](CONSUMER-INSTALLATION.md):** the non-GPU machine that uses them. It waits by itself until the provider is ready, so the two sides don't need to pass messages.

Each step has two routes: PowerShell commands to run yourself, or paste-ready prompts for an agent. Each guide also has an all-in-one agent prompt. Both use Narwhallice as a worked example, with notes on what to replace for other servers, and a shared table of values the two sides must agree on. Both include troubleshooting and uninstall steps.

Once setup is done, **[AGENTS-GUIDE.md](AGENTS-GUIDE.md)** explains how agents should use the remote tools day to day.

---

## Things to know

- **Output files live on the desktop.** A file path returned by a remote tool is a desktop path. The tested approach shares the app's output folder read-only over the tailnet, and the laptop downloads each result from it. A server that returns files directly, or an SMB share, also works.
- **Long renders can outlast default timeouts.** Music and video jobs can take minutes; prefer a server's submit-then-wait tools, or raise `MCP_TOOL_TIMEOUT` in Claude Code.
- **Relayed connections are slower.** On mobile networks Tailscale often relays traffic through its DERP servers. Tool calls are tiny so this barely matters, but downloading finished audio will take longer. The preflight check tells you which you have.
- **The desktop has to be awake and signed in.** Desktop apps such as Narwhallice only run after someone signs in, and the proxy starts at sign-in. If the desktop is offline, the skill reports it and stops. The provider guide covers options for restarts with nobody at the keyboard.
- **New tools need a new session.** After registering a server, start a new Claude Code session for its tools to appear.

---

## Security

- **Tailnet only.** The skill uses `tailscale serve`, never `tailscale funnel`, so nothing is published to the internet.
- The proxy binds to `127.0.0.1`; `tailscale serve` is the only way in.
- Use Tailscale ACLs to control which of your devices can reach the desktop.
- Tokens a server needs are loaded on the desktop from where it already keeps them. They never go in the servers file, the registry, logs or command lines.
- Any shared output folder is read-only and tailnet-only.
- For an extra layer, set `MCP_PROXY_AUTH_TOKEN` on the desktop and send it as a Bearer token from the client, read from an environment variable.

---

## Status

**Version 2.0.0: tested end to end.** Tested with a Windows desktop (RTX 4090, Narwhallice 0.1.6) and a Windows laptop running Claude Code. The laptop connected over Tailscale, listed and registered the server's tools, made a tool call that proved the server's token arrived, generated a track on the desktop, and downloaded and verified the audio file. The proxy runs headless and starts automatically at sign-in.

Not yet tested: macOS, Linux or ChromeOS clients, non-Windows desktops, servers that already speak HTTP, several servers behind one proxy, and unattended restarts.

### Changelog

**2.0.0**
- Desktop setup uses a JSON servers file in place of a single `--named-server` command line, which broke on Windows paths with spaces.
- Adds `--allowed-host` for the desktop's Tailscale name. Without it, every request fails with `421 Invalid Host header`.
- Runs the proxy from a launcher script and a scheduled task: headless through `conhost`, started at sign-in, restarted automatically, and loading the server's token where the desktop already keeps it.
- Adds sharing the output folder and downloading results to the laptop.
- The probe makes a read-only tool call to confirm the server's token arrives.
- Every command is labelled with the machine it runs on.
- A larger failure guide, plus separate [provider](PROVIDER-INSTALLATION.md) and [consumer](CONSUMER-INSTALLATION.md) installation guides and an [agents guide](AGENTS-GUIDE.md).

**1.0.0**
- First release: architecture, registry, preflight, probe and registration.

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{tailscale_remotemcp_skill,
  title = {tailscale-remotemcp: an agent skill for using remote GPU-hosted MCP servers over Tailscale},
  author = {[Drift Johnson]},
  year = {2026},
  url = {https://github.com/MushroomFleet/tailscale-remotemcp-skill},
  version = {2.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
