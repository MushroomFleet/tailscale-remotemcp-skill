# tailscale-remotemcp

**Use the MCP servers on your GPU desktop from any laptop, over your private Tailscale network.**

`tailscale-remotemcp` is an agent skill for Claude Code. It registers and calls MCP servers running on a remote desktop, here a machine with an RTX 4090 and 24 GB of VRAM, from a lightweight client machine. Tool calls travel across your Tailscale tailnet. The heavy generative work stays on the desktop, and the laptop only needs an MCP client and a Tailscale connection.

The first server it is being built for is **Narwhallice**, a local music-generation app with its own built-in MCP server.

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
LAPTOP (agent / MCP client)                      4090 DESKTOP (MCP host)
  Claude Code  ──── HTTPS over tailnet ────►  tailscale serve :443
                                                └─► 127.0.0.1:8096  mcp-proxy
                                                      ├─ /servers/narwhallice/mcp ─► Narwhallice MCP
                                                      └─ /servers/<next>/mcp      ─► ...
```

- **On the desktop**, [`mcp-proxy`](https://github.com/sparfenyuk/mcp-proxy) launches each stdio-only MCP server and re-exposes it as Streamable HTTP, giving each one its own path. It listens on `127.0.0.1` only.
- **`tailscale serve`** publishes that one local port as HTTPS on the desktop's MagicDNS name, visible only inside your tailnet. Servers that already speak HTTP can be served directly without the proxy.
- **On the laptop**, the skill checks both machines are online, probes the server and lists its tools before anything is registered, then adds it to Claude Code as an HTTP MCP server.
- **A small registry file** (`~/.tailscale-remotemcp/registry.json`) records every remote server: how it is hosted, its URL, its client name, how its output files come back, and when it was last verified.

Adding another server takes one more `--named-server` line on the desktop, then the same probe and register steps.

---

## What the skill does

| Step | Where | What happens |
|---|---|---|
| 0. Preflight | Laptop, every session | Confirms both machines are online in Tailscale, resolves the desktop's MagicDNS name, and reports whether the link is direct or relayed |
| 1. Host setup | Desktop, once per server | Starts `mcp-proxy` for stdio servers (or fronts a native HTTP server) and publishes it with `tailscale serve` |
| 2. Probe | Laptop | Runs a raw MCP `initialize` and `tools/list` to prove the full path works, and records the tool list |
| 3. Register | Laptop, once per server | `claude mcp add --transport http ...`, so tools appear as `mcp__<name>-remote__<tool>` |
| 4. Use | Laptop | Calls the tools, handles long-running renders, and brings output files back from the desktop |

The skill includes a failure guide covering an offline desktop, relayed connections, wrong paths, missing headers, expired sessions and tool timeouts.

---

## Requirements

**Both machines**
- Tailscale installed, signed in to the same tailnet, and online

**Desktop (MCP host)**
- The MCP servers you want to share, such as Narwhallice
- [`mcp-proxy`](https://github.com/sparfenyuk/mcp-proxy), for stdio servers (`uv tool install mcp-proxy`)

**Laptop (client)**
- [Claude Code](https://docs.claude.com/en/docs/claude-code) with this skill installed
- PowerShell 7 (`pwsh`); the skill's commands are written for it
- The `tailscale` command available in the terminal

### Client platforms

- **Windows** is the primary target.
- **macOS** works. Use Tailscale's Standalone app and enable *Settings → CLI integration* so `tailscale` is on your PATH, and install PowerShell with `brew install powershell`.
- **ChromeOS** should work from the Linux container with `pwsh` installed. Run Tailscale inside the container as well, because the Android app may not carry the container's traffic. This is untested so far.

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

---

## Things to know

- **Output files live on the desktop.** A file path returned by a remote tool is a desktop path. The registry records how to bring results back: returned directly by the tool, served from a tailnet-only folder, or copied from an SMB share.
- **Long renders can outlast default timeouts.** Music and video jobs can take minutes; raise `MCP_TOOL_TIMEOUT` in Claude Code, or use a server's async submit-and-poll tools if it has them.
- **Relayed connections are slower.** On mobile networks Tailscale often relays traffic through its DERP servers. Tool calls are tiny so this barely matters, but downloading finished audio will take longer. The preflight check tells you which you have.
- **The desktop has to be awake.** If it is offline, the skill reports it and stops.

---

## Security

- **Tailnet only.** The skill uses `tailscale serve`, never `tailscale funnel`, so nothing is published to the internet.
- The proxy binds to `127.0.0.1`; `tailscale serve` is the only way in.
- Use Tailscale ACLs to control which of your devices can reach the desktop.
- For an extra layer, set `MCP_PROXY_AUTH_TOKEN` on the desktop and send it as a Bearer token from the client, read from an environment variable. Secrets never go in the registry or in logged command lines.

---

## Status

Early release. The architecture, setup steps and probe are written. The Narwhallice entry's launch command, output location and desktop hostname are deliberately left blank until they are confirmed on the real machines, and the skill asks for any value it does not know instead of guessing.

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
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
