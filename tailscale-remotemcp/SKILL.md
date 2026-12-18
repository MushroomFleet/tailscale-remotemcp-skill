---
name: "tailscale-remotemcp"
description: "Register and use MCP servers running on the remote 4090 desktop from the laptop over Tailscale (first: Narwhallice music). Use for remote MCP setup, registry, health check, registration or calls."
---

# tailscale-remotemcp

Makes MCP servers that live on the 4090 desktop usable from the laptop, over the tailnet only. Sibling of `tailscale-comfyui`: same two machines, same rule that both must be online in Tailscale, but instead of driving one app's HTTP API this skill exposes whole MCP servers so their tools appear natively in the laptop's agent.

```
LAPTOP (agent / MCP client)                 4090 DESKTOP (MCP host)
  claude mcp ... --transport http  ──HTTPS over tailnet──►  tailscale serve :443
                                                              └─► 127.0.0.1:8096 mcp-proxy
                                                                    ├─ /servers/narwhallice/mcp ─► stdio: Narwhallice MCP
                                                                    └─ /servers/<next>/mcp     ─► stdio: ...
```

Two host modes per server:
- **stdio-proxy** (most app-bundled MCPs): the desktop runs `mcp-proxy`, which spawns the stdio server and re-exposes it as Streamable HTTP.
- **native-http**: the app already listens on `127.0.0.1:PORT`; `tailscale serve` fronts it directly.

## The registry (source of truth)

Keep one file on the laptop: `$HOME/.tailscale-remotemcp/registry.json`. Read it at the start of every run; update it whenever a server is added, changed or verified. Never put secrets in it.

```json
{
  "desktop": { "hostname": "<tailscale HostName of the 4090 box>", "dnsName": "<filled by preflight>" },
  "proxyPort": 8096,
  "servers": {
    "narwhallice": {
      "hostMode": "stdio-proxy",
      "launch": "<exact stdio command, or http://127.0.0.1:PORT/mcp for native-http>",
      "path": "/servers/narwhallice/mcp",
      "clientName": "narwhallice-remote",
      "outputs": { "method": "tool-returns | serve-dir | smb", "desktopDir": "", "fetchBase": "" },
      "lastVerified": "",
      "tools": []
    }
  }
}
```

Any field still holding `<...>` is unknown: ask the user for it rather than guessing.

## Step 0: Preflight (laptop, every session)

```powershell
$reg  = Get-Content "$HOME/.tailscale-remotemcp/registry.json" -Raw | ConvertFrom-Json
$ts   = tailscale status --json | ConvertFrom-Json
$peer = $ts.Peer.PSObject.Properties.Value | Where-Object { $_.HostName -eq $reg.desktop.hostname }
if (-not $ts.Self.Online) { throw 'Laptop is not connected to Tailscale.' }
if (-not $peer)           { throw "No tailnet peer named $($reg.desktop.hostname)." }
if (-not $peer.Online)    { throw 'Desktop is offline in Tailscale: wake it / start Tailscale, then retry.' }
$dns = $peer.DNSName.TrimEnd('.')   # e.g. rtx4090.tail1234.ts.net
tailscale ping --c 1 $reg.desktop.hostname   # 'via DERP' = relayed (slow); 'via <ip>:<port>' = direct
```

If the desktop is offline, stop and say so. Do not try to wake it or fall back to anything else. If the ping reports DERP, warn that throughput will be lower (large audio returns will feel it) but carry on.

Write `$dns` back into the registry if it changed.

## Step 1: Host setup (desktop, once per server)

This runs **on the desktop**. If the agent is on the laptop with no shell on the desktop, print these commands for the user to run there, filled in from the registry.

**stdio-proxy mode** (one proxy serves every stdio server):

```powershell
uv tool install mcp-proxy        # once
mcp-proxy --host 127.0.0.1 --port 8096 `
  --named-server narwhallice '<launch command from registry>'
# add more: --named-server <name> '<command>' (or --named-server-config servers.json)
tailscale serve --bg --https=443 http://127.0.0.1:8096
tailscale serve status
```

Bind the proxy to `127.0.0.1` only; `tailscale serve` is the sole way in. To make it survive reboots, register the `mcp-proxy` line as a Task Scheduler task at logon (the `tailscale serve --bg` config already persists).

**native-http mode:**

```powershell
tailscale serve --bg --https=443 --set-path=/narwhallice http://127.0.0.1:<PORT>
```

Then set the registry `path` to `/narwhallice/mcp` (or whatever the app's own path is). If the probe in Step 2 returns 404, the app does not like the path prefix: run it through `mcp-proxy` instead with launch command `mcp-proxy --transport streamablehttp http://127.0.0.1:<PORT>/mcp` and treat it as stdio-proxy.

**Never** use `tailscale funnel` for this. Funnel publishes to the internet; these servers have no auth of their own. If extra protection is wanted, start `mcp-proxy` with `MCP_PROXY_AUTH_TOKEN` set on the desktop and send it as a Bearer header from the laptop, reading it from an environment variable, never from the registry.

## Step 2: Probe (laptop, after setup and whenever something looks wrong)

Proves the full path works and records the tool list, before anything is registered.

```powershell
function Invoke-RemoteMcp($Url, $Body, $Sid) {
  $h = @{ Accept = 'application/json, text/event-stream' }
  if ($Sid) { $h['Mcp-Session-Id'] = $Sid }
  $r = Invoke-WebRequest $Url -Method Post -Headers $h -ContentType 'application/json' -Body ($Body | ConvertTo-Json -Depth 10) -SkipHttpErrorCheck
  if ($r.StatusCode -ge 400) { throw "HTTP $($r.StatusCode) from $Url" }
  $json = if ($r.Content -match '(?m)^data:') { (($r.Content -split "`n") | Where-Object { $_ -like 'data:*' } | Select-Object -Last 1).Substring(5) } else { $r.Content }
  [pscustomobject]@{ Sid = ($r.Headers['mcp-session-id'] | Select-Object -First 1); Data = if ($json) { $json | ConvertFrom-Json } }
}
$url  = "https://$dns$($reg.servers.narwhallice.path)"
$init = Invoke-RemoteMcp $url @{ jsonrpc='2.0'; id=1; method='initialize'; params=@{ protocolVersion='2025-06-18'; capabilities=@{}; clientInfo=@{ name='remotemcp-probe'; version='0.1' } } }
$sid  = $init.Sid
Invoke-RemoteMcp $url @{ jsonrpc='2.0'; method='notifications/initialized' } $sid | Out-Null
$list = Invoke-RemoteMcp $url @{ jsonrpc='2.0'; id=2; method='tools/list' } $sid
$list.Data.result.tools | Select-Object name, description
```

On success write the tool names into `tools` and the date into `lastVerified`.

## Step 3: Register (laptop, once per server)

**Claude Code** (native Streamable HTTP):

```powershell
claude mcp add --transport http --scope user narwhallice-remote "https://$dns/servers/narwhallice/mcp"
claude mcp list
```

Tools then appear as `mcp__narwhallice-remote__<tool>`. The `-remote` suffix keeps them distinct from any local install of the same server.

**Claude desktop app** (local config is stdio-only): add a stdio bridge entry whose command is `mcp-proxy` with args `["--transport", "streamablehttp", "https://<dns>/servers/narwhallice/mcp"]`. Use the full path from `where.exe mcp-proxy` if it fails with ENOENT.

**claude.ai web or mobile custom connectors: will not work.** Those connections are made from Anthropic's cloud, which is not on the tailnet. Say so if asked; do not suggest funnel as a workaround.

## Step 4: Use

- Run Step 0 at the start of each session; if it fails, report and stop.
- Long renders: music generation can outlast default MCP tool timeouts. If calls time out while the desktop is still working, raise Claude Code's `MCP_TOOL_TIMEOUT` (ms) or prefer the server's async submit/poll tools if it has them.
- **Outputs live on the desktop.** A path returned by a tool is a desktop path and does not exist on the laptop. Fetch results per the registry's `outputs.method`:
  - `tool-returns`: the tool already returns bytes or a URL; save them locally.
  - `serve-dir`: on the desktop, once, from an Administrator console: `tailscale serve --bg --https=443 --set-path=/narwhallice-out "<desktopDir>"`; then `Invoke-WebRequest "https://$dns/narwhallice-out/<file>" -OutFile <local>`.
  - `smb`: copy from the share via the desktop's MagicDNS name.
- Report the local path of every file brought back.

## Adding the next server

Add an entry to `servers`, add one `--named-server` to the desktop's `mcp-proxy` line (restart it), then Steps 2 and 3. Nothing else changes: one proxy, one `tailscale serve` mapping, one URL per server.

## Failure guide

| Symptom | Likely cause | Action |
|---|---|---|
| Preflight: peer offline | Desktop asleep / Tailscale stopped | Stop; ask user to wake it |
| `tailscale ping` via DERP | No direct path (NAT/firewall) | Warn about speed; continue |
| Connection refused / 502 | `mcp-proxy` or app not running on desktop | Ask user to start it; re-probe |
| 404 | Wrong `path`, or prefix not accepted (native-http) | Check `tailscale serve status`; switch to stdio-proxy |
| 406 / 415 | Missing `Accept: application/json, text/event-stream` | Use the probe function as written |
| 400/404 after it was working | Session expired (proxy restarted) | Re-run initialize |
| Tool timeout mid-render | Client timeout shorter than job | Raise `MCP_TOOL_TIMEOUT` or use async tools |

## Boundaries

- Tailnet only. Never funnel, never bind the proxy to 0.0.0.0.
- No secrets in the registry or in command arguments that get logged.
- Do not stop or restart processes on the desktop that this skill did not start.
- If a registry field is unknown, ask; never invent a port, path or launch command.