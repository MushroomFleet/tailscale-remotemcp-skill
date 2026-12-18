---
name: "tailscale-remotemcp"
description: "Register and use MCP servers running on the remote 4090 desktop from the laptop over Tailscale (first: Narwhallice music). Use for remote MCP setup, registry, health check, registration or calls."
---

# tailscale-remotemcp

Makes MCP servers that live on the 4090 desktop usable from the laptop, over the tailnet only. Sibling of `tailscale-comfyui`: same two machines, same rule that both must be online in Tailscale, but instead of driving one app's HTTP API this skill exposes whole MCP servers so their tools appear natively in the laptop's agent.

```
LAPTOP (agent / MCP client)                 DESKTOP (MCP host, Windows)
  claude mcp ... --transport http  ──HTTPS over tailnet──►  tailscale serve :443 (tailnet only)
                                                              ├─ /             ─► 127.0.0.1:8096 mcp-proxy (scheduled task, headless)
                                                              │                     ├─ /servers/narwhallice/mcp ─► stdio: narwhallice.exe --mcp-bridge
                                                              │                     └─ /servers/<next>/mcp      ─► stdio: ...
                                                              └─ /<name>-out/  ─► the server's output folder (read-only file share)
```

Two host modes per server:
- **stdio-proxy** (most app-bundled MCPs, including Narwhallice): `mcp-proxy` spawns the stdio server and re-exposes it as Streamable HTTP.
- **native-http**: the app already listens on `127.0.0.1:PORT`; `tailscale serve` fronts it directly.

**Always label every command with the machine it runs on** (💻 LAPTOP or 🖥️ DESKTOP) and give one complete, ordered sequence with every command written out in full. Never refer to "the earlier block"; repeat it. When the agent is on the laptop with no shell on the desktop, it prints desktop commands for the user and never claims to have run them.

## The registry (source of truth)

One file on the laptop: `$HOME/.tailscale-remotemcp/registry.json`. Read it at the start of every run; update it whenever something is added, changed or verified. Never put secret values in it, only the names of environment variables.

```json
{
  "desktop": { "hostname": "<tailscale HostName>", "dnsName": "<filled by preflight>" },
  "proxy": {
    "port": 8096,
    "serversFile": "%USERPROFILE%\\.tailscale-remotemcp\\mcp-proxy-servers.json",
    "launcher": "%USERPROFILE%\\.tailscale-remotemcp\\start-remotemcp.ps1",
    "log": "%USERPROFILE%\\.tailscale-remotemcp\\mcp-proxy.log",
    "taskName": "tailscale-remotemcp proxy"
  },
  "servers": {
    "narwhallice": {
      "hostMode": "stdio-proxy",
      "command": "C:\\Program Files\\narwhallice\\narwhallice.exe",
      "args": ["--mcp-bridge"],
      "secretEnv": ["NARWHALLICE_MCP_TOKEN"],
      "secretSource": "desktop ~/.claude.json, mcpServers.narwhallice.env",
      "path": "/servers/narwhallice/mcp",
      "clientName": "narwhallice-remote",
      "readOnlyCheckTool": "get_seat_status",
      "outputs": {
        "method": "serve-dir",
        "desktopDir": "<folder the tools write into>",
        "fetchBase": "https://<dnsName>/narwhallice-out",
        "itemLayout": "<songId>/audio.wav",
        "laptopDir": "~/Downloads/narwhallice-remote"
      },
      "lastVerified": "",
      "tools": []
    }
  }
}
```

The `proxy` paths are on the desktop. Any field still holding `<...>` is unknown: ask the user, or discover it with a read-only tool call. Never guess a port, path, command or folder.

## Step 0: Preflight (💻 LAPTOP, every session)

```powershell
$reg  = Get-Content "$HOME/.tailscale-remotemcp/registry.json" -Raw | ConvertFrom-Json
$ts   = tailscale status --json | ConvertFrom-Json
$peer = $ts.Peer.PSObject.Properties.Value | Where-Object { $_.HostName -eq $reg.desktop.hostname }
if (-not $ts.Self.Online) { throw 'Laptop is not connected to Tailscale.' }
if (-not $peer)           { throw "No tailnet peer named $($reg.desktop.hostname)." }
if (-not $peer.Online)    { throw 'Desktop is offline in Tailscale: wake it / start Tailscale, then retry.' }
$dns = $peer.DNSName.TrimEnd('.')   # e.g. mydesktop.tail1234.ts.net
tailscale ping --c 1 $reg.desktop.hostname   # 'via DERP' = relayed (slow); 'via <ip>:<port>' = direct
```

If the desktop is offline, stop and say so. Don't try to wake it. If the ping reports DERP, warn that downloads will be slower but carry on. An idle link can show no current address in `tailscale status`; that's normal, and the ping opens the path. Write `$dns` back into the registry if it changed.

Run PowerShell with `pwsh` (7.3+), never Windows PowerShell 5.1.

## Step 1: Host setup (🖥️ DESKTOP, once)

Print this as one numbered sequence, every value filled in from the registry. All in a `pwsh` window unless marked Administrator.

**1a. Install the proxy.** If `uv --version` fails: `winget install astral-sh.uv`, then open a new window.
```powershell
uv tool install mcp-proxy
uv tool update-shell
```
Open a new `pwsh` window afterwards. Confirm the version supports the host allow list (it must print a line):
```powershell
& "$HOME\.local\bin\mcp-proxy.exe" --help | Select-String 'allowed-host'
```
If nothing prints: `uv tool upgrade mcp-proxy`.

**1b. Write the servers file.** Use a JSON config file, never `--named-server '<command string>'`: the command string breaks on Windows paths with spaces and backslashes. The file holds command and args only, never secrets.
```powershell
New-Item -ItemType Directory -Force "$HOME\.tailscale-remotemcp" | Out-Null
@{ mcpServers = @{
     narwhallice = @{ command = 'C:\Program Files\narwhallice\narwhallice.exe'; args = @('--mcp-bridge'); enabled = $true }
} } | ConvertTo-Json -Depth 5 | Set-Content "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json" -Encoding utf8
```

**1c. Write the launcher.** It loads each server's secret from where the desktop already keeps it (here, the desktop's own Claude Code config), starts the proxy, logs, and restarts it if it exits. Replace `<dnsName>` before running. `--allowed-host` is required: without it, `mcp-proxy` rejects every request arriving through `tailscale serve` with **421 Invalid Host header**.
```powershell
@'
$dir   = "$HOME\.tailscale-remotemcp"
$log   = "$dir\mcp-proxy.log"
$proxy = "$HOME\.local\bin\mcp-proxy.exe"
$dns   = "<dnsName>"
Start-Sleep 30   # let apps that start at sign-in open first
while ($true) {
  $cfg = Get-Content "$HOME\.claude.json" -Raw | ConvertFrom-Json
  $env:NARWHALLICE_MCP_TOKEN = $cfg.mcpServers.narwhallice.env.NARWHALLICE_MCP_TOKEN
  Remove-Variable cfg
  "$(Get-Date -Format s) starting mcp-proxy" | Add-Content $log
  & $proxy --host 127.0.0.1 --port 8096 --pass-environment --allowed-host $dns --allowed-host "${dns}:443" --named-server-config "$dir\mcp-proxy-servers.json" *>> $log
  "$(Get-Date -Format s) mcp-proxy exited ($LASTEXITCODE), restarting in 10s" | Add-Content $log
  Start-Sleep 10
}
'@ | Set-Content "$HOME\.tailscale-remotemcp\start-remotemcp.ps1" -Encoding utf8
```
If a server's config stores `${VAR}` instead of a value, the secret is already a desktop environment variable; drop the load line for it.

**1d. Run it at every sign-in, with no window.** Launch through `conhost.exe --headless`: `-WindowStyle Hidden` alone still leaves an empty window when Windows Terminal is the default console, and closing that window kills the proxy.
```powershell
$pwsh     = (Get-Command pwsh).Source
$script   = "$HOME\.tailscale-remotemcp\start-remotemcp.ps1"
$action   = New-ScheduledTaskAction -Execute 'conhost.exe' -Argument "--headless `"$pwsh`" -NoProfile -ExecutionPolicy Bypass -File `"$script`""
$trigger  = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"
$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable
Register-ScheduledTask -TaskName 'tailscale-remotemcp proxy' -Action $action -Trigger $trigger -Settings $settings -Description 'mcp-proxy for remote MCP over Tailscale'
Start-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
Start-Sleep 45
Get-NetTCPConnection -LocalPort 8096 -State Listen
Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy.log" -Tail 12
```
Good: a `127.0.0.1 8096 Listen` line, and a log listing `/servers/<name>/mcp` and ending `Uvicorn running on http://127.0.0.1:8096`. If registering says access denied, use an Administrator window.

**1e. Publish on the tailnet (once; persists across restarts):**
```powershell
tailscale serve --bg --https=443 http://127.0.0.1:8096
tailscale serve status
```
The first run may print a link to enable HTTPS certificates: open it, approve, run the command again. Good: `https://<dnsName> (tailnet only)` with `/ proxy http://127.0.0.1:8096`.

**native-http servers** skip 1b–1d and get their own mapping instead: `tailscale serve --bg --https=443 --set-path=/<name> http://127.0.0.1:<PORT>`, with `path` set to `/<name>/mcp`. If the probe returns 404 the app rejects the prefix; add it to the servers file with command `mcp-proxy` and args `["--transport","streamablehttp","http://127.0.0.1:<PORT>/mcp"]` and treat it as stdio-proxy.

**Never** use `tailscale funnel`; it publishes to the internet. For an extra layer, also set `MCP_PROXY_AUTH_TOKEN` in the launcher and send it as a Bearer header from the laptop, read from an environment variable.

### Restarting the proxy after a change (🖥️ DESKTOP)

```powershell
Stop-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
Get-NetTCPConnection -LocalPort 8096 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
Start-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
```

### Unattended restarts

Desktop apps such as Narwhallice only run after someone signs in, and the task starts at sign-in. Set the app to start with Windows (its own setting, or a shortcut in `shell:startup`). After a reboot with nobody present, the user's options are: Tailscale's *Run unattended* plus Remote Desktop over the tailnet to sign in (Windows Pro), or automatic sign-in (their security call, not the skill's). Also suggest Active Hours for Windows Update and a power plan that never sleeps.

## Step 2: Probe (💻 LAPTOP, after setup and whenever something looks wrong)

Proves the full path and records the tool list before anything is registered. This function is also the way to call tools from a session that started before registration.

```powershell
function Invoke-RemoteMcp($Url, $Body, $Sid) {
  $h = @{ Accept = 'application/json, text/event-stream' }
  if ($Sid) { $h['Mcp-Session-Id'] = $Sid }
  $r = Invoke-WebRequest $Url -Method Post -Headers $h -ContentType 'application/json' -Body ($Body | ConvertTo-Json -Depth 10) -SkipHttpErrorCheck
  if ($r.StatusCode -ge 400) { throw "HTTP $($r.StatusCode) from $Url : $($r.Content)" }
  $json = if ($r.Content -match '(?m)^data:') { (($r.Content -split "`n") | Where-Object { $_ -like 'data:*' } | Select-Object -Last 1).Substring(5) } else { $r.Content }
  [pscustomobject]@{ Sid = ($r.Headers['mcp-session-id'] | Select-Object -First 1); Data = if ($json) { $json | ConvertFrom-Json } }
}
$url  = "https://$dns$($reg.servers.narwhallice.path)"
$init = Invoke-RemoteMcp $url @{ jsonrpc='2.0'; id=1; method='initialize'; params=@{ protocolVersion='2025-06-18'; capabilities=@{}; clientInfo=@{ name='remotemcp-probe'; version='0.2' } } }
$sid  = $init.Sid
Invoke-RemoteMcp $url @{ jsonrpc='2.0'; method='notifications/initialized' } $sid | Out-Null
$list = Invoke-RemoteMcp $url @{ jsonrpc='2.0'; id=2; method='tools/list' } $sid
$list.Data.result.tools | Select-Object name, description
# token check: listing tools doesn't prove the secret reached the server; a read-only call does
Invoke-RemoteMcp $url @{ jsonrpc='2.0'; id=3; method='tools/call'; params=@{ name=$reg.servers.narwhallice.readOnlyCheckTool; arguments=@{} } } $sid
```

The first HTTPS request after `tailscale serve` is set up can be slow while the certificate is issued: retry once before diagnosing. On success write the tool names into `tools` and the date into `lastVerified`.

## Step 3: Register (💻 LAPTOP, once per server)

**Claude Code:**
```powershell
claude mcp add --transport http --scope user narwhallice-remote "https://$dns/servers/narwhallice/mcp"
claude mcp list
```
The `-remote` suffix keeps them distinct from any local install of the same server. Tools appear as `mcp__narwhallice-remote__<tool>`, **but only in sessions started after this command**. Tell the user to exit and start a new session; until then use `Invoke-RemoteMcp` with `tools/call`.

**Claude desktop app** (local config is stdio-only): a stdio bridge entry with command `mcp-proxy`, args `["--transport", "streamablehttp", "https://<dns>/servers/narwhallice/mcp"]`. Use the full path from `where.exe mcp-proxy` on ENOENT.

**claude.ai web or mobile custom connectors: will not work.** Those connections come from Anthropic's cloud, which is not on the tailnet. Don't suggest funnel as a workaround.

## Step 4: Outputs

Tools return **desktop paths** (Narwhallice's `get_song` gives `audioPath`; `export_song` takes a desktop `destPath`). Those files don't exist on the laptop. Find the folder once from a real result, then share it read-only:

🖥️ DESKTOP, **Administrator** PowerShell (serving a folder needs elevation on Windows):
```powershell
tailscale serve --bg --https=443 --set-path=/narwhallice-out "<desktopDir>"
tailscale serve status
```
Good: `/` still → the proxy, plus `/narwhallice-out/` → the folder. Every tailnet device can read these files; nothing outside the tailnet can.

💻 LAPTOP, per file: build the URL as `fetchBase` + the part of the desktop path below `desktopDir`, with `/` separators (Narwhallice: `<songId>/audio.wav`), and save under `laptopDir` mirroring that layout:
```powershell
$rel  = $audioPath.Substring($reg.servers.narwhallice.outputs.desktopDir.Length).TrimStart('\') -replace '\\','/'
$dest = Join-Path ($reg.servers.narwhallice.outputs.laptopDir -replace '^~', $HOME) $rel
New-Item -ItemType Directory -Force (Split-Path $dest) | Out-Null
Invoke-WebRequest "$($reg.servers.narwhallice.outputs.fetchBase)/$rel" -OutFile $dest
```
Check the file (size, and for audio its header) and report the local path. Other methods: `tool-returns` (the tool sends bytes or a URL; save them) and `smb` (copy from a share).

## Step 5: Use

- Run Step 0 at the start of each session; if it fails, report and stop.
- Long renders can outlast default MCP tool timeouts. Prefer the server's submit-then-wait tools (Narwhallice: `generate_song` then `wait_for_song`), or raise Claude Code's `MCP_TOOL_TIMEOUT` (ms).
- Respect the server's own safety gates. Narwhallice's destructive tools (`delete_song`, `delete_model`, `delete_tag`) only work when *Allow Destructive Tools* is on in its MCP Seat and the call passes `confirm=true`. Don't ask the user to turn that on to tidy up after a test; tell them what was created so they can remove it in the app.

## Adding the next server

1. 🖥️ DESKTOP: add an entry to the servers file (1b), add a load line for any secret to the launcher (1c), restart the proxy. `--allowed-host` and `tailscale serve` need no change.
2. 💻 LAPTOP: add it to the registry, then Steps 2–4.

## Failure guide

| Symptom | Likely cause | Action |
|---|---|---|
| Preflight: peer offline | Desktop asleep / Tailscale stopped | Stop; ask user to wake it |
| `tailscale ping` via DERP | No direct path (NAT, mobile network) | Warn about download speed; continue |
| **421 Invalid Host header** (even on `/status`) | Proxy missing `--allowed-host <dnsName>` | Add both forms to the launcher (1c); restart |
| Connection refused / 502 | Proxy not running | Check the task, port 8096 and the log |
| `tailscale serve status`: "No serve config" | 1e never run | Run 1e |
| 404 | Wrong `path`, or native-http prefix rejected | Check the log's endpoint list; see native-http note |
| 406 / 415 | Missing `Accept: application/json, text/event-stream` | Use `Invoke-RemoteMcp` as written |
| Tools list works but calls fail with auth errors | Secret not reaching the server | Check the launcher's load line; read-only check tool |
| Errors after it was working | Session expired (proxy restarted) | Re-run initialize |
| Tool timeout mid-render | Client timeout shorter than job | Submit-then-wait tools, or raise `MCP_TOOL_TIMEOUT` |
| `mcp-proxy` not found after install | PATH not refreshed | `uv tool update-shell`, new window |
| Empty window on the desktop | Task launched without `conhost --headless` | Re-register the action (1d); don't close that window first |
| Remote tools missing in Claude Code | Session started before `claude mcp add` | New session, or `Invoke-RemoteMcp` |
| Download 404 | Output folder not shared, or wrong relative path | Run Step 4's serve command; rebuild URL from `audioPath` |

## Boundaries

- Tailnet only. Never funnel, never bind the proxy to 0.0.0.0.
- No secret values in the registry, the servers file, command arguments or chat.
- Don't stop or restart desktop processes this skill didn't start; the restart block only stops whatever listens on the proxy port.
- If a value is unknown, ask or discover it read-only; never invent it.