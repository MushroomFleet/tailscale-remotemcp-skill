# Installation Guide: tailscale-remotemcp

This guide walks through a complete **Windows → Windows** setup: one GPU workstation that runs MCP servers (the **provider**), and one or more ordinary machines that use them over Tailscale (the **consumers**).

Every step has two routes, side by side:

- **Route A: PowerShell.** Run the commands yourself.
- **Route B: Agent.** Paste a prompt into Claude Code (or another capable coding agent) running on that machine, and let it do the step.

You can mix routes freely, for example running the provider by hand and letting an agent handle the consumer.

> 🎵 **Real-world example: Narwhallice.** This guide uses Narwhallice (a local music-generation app with a built-in MCP server) as its worked example, because that is the setup it was tested on. Anything inside a 🎵 box, and any value that mentions `narwhallice`, is specific to that app. **If you are sharing a different MCP server, replace those values with your own.** Each step lists exactly what to change.

**On macOS or Linux?** Only Windows → Windows is documented and tested here. Give this guide to your agent and ask it for the equivalent steps on your platform (for example `launchd` or `systemd` in place of the Windows scheduled task). The guide explains *why* each step exists so that translation is straightforward.

---

## Contents

1. [What you will end up with](#1-what-you-will-end-up-with)
2. [Before you start](#2-before-you-start)
3. [Collect your details](#3-collect-your-details)
4. [Provider setup (GPU workstation, once)](#4-provider-setup-gpu-workstation-once)
5. [Consumer setup (each client machine)](#5-consumer-setup-each-client-machine)
6. [Everyday use](#6-everyday-use)
7. [Adding another MCP server](#7-adding-another-mcp-server)
8. [Troubleshooting](#8-troubleshooting)
9. [Uninstalling](#9-uninstalling)
10. [What has and hasn't been tested](#10-what-has-and-hasnt-been-tested)

Throughout, commands are labelled with where they run:

- 🖥️ **PROVIDER**: the GPU workstation that runs the MCP server
- 💻 **CONSUMER**: the client machine where you use the tools

---

## 1. What you will end up with

```
CONSUMER (Claude Code)                      PROVIDER (GPU workstation, Windows)
  narwhallice-remote tools  ──HTTPS over tailnet──►  tailscale serve :443  (tailnet only)
                                                       ├─ /                ─► 127.0.0.1:8096  mcp-proxy
                                                       │                        └─ /servers/narwhallice/mcp ─► narwhallice.exe --mcp-bridge
                                                       └─ /narwhallice-out/ ─► the app's output folder (read-only)
```

- **`mcp-proxy`** runs on the provider. It starts each stdio-only MCP server and re-exposes it over HTTP, listening on `127.0.0.1` only.
- **A small launcher script**, started by a **scheduled task** at sign-in, keeps `mcp-proxy` running with no visible window, loads any secret the server needs, and restarts the proxy if it exits.
- **`tailscale serve`** publishes the proxy (and, optionally, the app's output folder) as HTTPS on the provider's Tailscale name. It is visible **only inside your tailnet**, never on the public internet.
- **On the consumer**, the skill checks the connection, tests the server and registers it in Claude Code, so its tools appear as native tools.

---

## 2. Before you start

**Both machines**

- [ ] [Tailscale](https://tailscale.com/download) installed, signed in to **the same tailnet**, and showing as connected.
- [ ] **PowerShell 7.3 or later**. Check with `pwsh -v`. If it's missing: `winget install Microsoft.PowerShell`. Use `pwsh`, never the older "Windows PowerShell" (5.1), for everything in this guide.

**Provider (GPU workstation)**

- [ ] The MCP server you want to share is installed and **already works locally** (for example, it's connected in Claude Code on the provider).
  > 🎵 Narwhallice installed, open, and connected in Claude Code on the provider (`claude mcp list` shows it as connected).
- [ ] **For Route B only:** Claude Code installed on the provider.

**Consumer (client machine)**

- [ ] [Claude Code](https://docs.claude.com/en/docs/claude-code) installed.
- [ ] The `tailscale-remotemcp` skill installed (step 5.1).

---

## 3. Collect your details

You need four pieces of information. Note them down; later steps refer to them by these names.

| Name used in this guide | What it is | 🎵 Narwhallice value |
|---|---|---|
| `<provider-hostname>` | The provider's name in Tailscale | your own |
| `<provider-dns>` | The provider's full Tailscale DNS name, like `mydesktop.tail1234.ts.net` | your own |
| Server command and args | How the MCP server is launched | `C:\Program Files\narwhallice\narwhallice.exe` with `--mcp-bridge` |
| Secret variable (if any) | An environment variable the server needs, such as a token | `NARWHALLICE_MCP_TOKEN` |

### 3.1 Find the provider's Tailscale names (💻 CONSUMER)

**Route A: PowerShell**
```powershell
tailscale status
```
Find the provider in the list; the second column is `<provider-hostname>`. Then get its full DNS name:
```powershell
(tailscale status --json | ConvertFrom-Json).Peer.PSObject.Properties.Value |
  Where-Object HostName -eq '<provider-hostname>' | ForEach-Object { $_.DNSName.TrimEnd('.') }
```
The result is `<provider-dns>`.

**Route B: Agent prompt**
```
Run `tailscale status` and show me the machines on my tailnet. I'll tell you which one is my GPU workstation (the provider). Then give me its Tailscale hostname and its full MagicDNS name (from `tailscale status --json`, the peer's DNSName without the trailing dot), and run `tailscale ping --c 1` to it and tell me whether the connection is direct or via DERP.
```

### 3.2 Find the MCP server's launch details (🖥️ PROVIDER)

If the server is set up in Claude Code on the provider, Claude Code already knows exactly how it is launched.

**Route A: PowerShell**
```powershell
claude mcp list
claude mcp get narwhallice
```
> 🎵 Replace `narwhallice` with your server's name as shown by `claude mcp list`.

Note the **Type** (should be `stdio`), **Command**, **Args**, and the **names** of any environment variables. The values are shown as `[REDACTED]`; you don't need them here, and you should never paste them anywhere.

> 🎵 Narwhallice shows: Type `stdio`, Command `C:\Program Files\narwhallice\narwhallice.exe`, Args `--mcp-bridge`, Environment `NARWHALLICE_MCP_TOKEN`.

If the Type is `http` (the server already listens on a local port), see [the note in 4.7](#47-servers-that-already-speak-http).

**Route B: Agent prompt**
```
Run `claude mcp get narwhallice` and tell me its type, command, args, and the NAMES of any environment variables it needs. Never print any environment variable values, tokens or secrets.
```
> 🎵 Replace `narwhallice` with your server's name.

---

## 4. Provider setup (GPU workstation, once)

Everything in this section happens on 🖥️ **PROVIDER**, in a `pwsh` window, unless a step says **Administrator**.

### 4.1 Install mcp-proxy

**Route A: PowerShell**
```powershell
winget install astral-sh.uv
```
Close the window and open a new `pwsh` window, then:
```powershell
uv tool install mcp-proxy
uv tool update-shell
```
Close the window and open a new `pwsh` window again (so `mcp-proxy` is on the PATH), then check that your version supports the host allow list:
```powershell
& "$HOME\.local\bin\mcp-proxy.exe" --help | Select-String 'allowed-host'
```
**Expected:** a line mentioning `--allowed-host`. If nothing prints, run `uv tool upgrade mcp-proxy` and check again.

**Route B: Agent prompt**
```
Install uv (winget install astral-sh.uv) if `uv --version` fails, then run `uv tool install mcp-proxy` and `uv tool update-shell`. Confirm that "$HOME\.local\bin\mcp-proxy.exe" exists and that its --help output includes --allowed-host; if it doesn't, run `uv tool upgrade mcp-proxy`. Tell me if I need to open a new terminal for PATH changes.
```

### 4.2 Write the servers file

`mcp-proxy` reads its servers from a JSON file. This avoids quoting problems with Windows paths that contain spaces. **The file holds the command and arguments only, never secrets.**

**Route A: PowerShell**
```powershell
New-Item -ItemType Directory -Force "$HOME\.tailscale-remotemcp" | Out-Null
@{ mcpServers = @{
     narwhallice = @{ command = 'C:\Program Files\narwhallice\narwhallice.exe'; args = @('--mcp-bridge'); enabled = $true }
} } | ConvertTo-Json -Depth 5 | Set-Content "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json" -Encoding utf8
Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json"
```
> 🎵 Replace `narwhallice` (the server name, which becomes its URL path), the `command` path and the `args` with your server's values from step 3.2.

**Route B: Agent prompt**
```
Create the folder $HOME\.tailscale-remotemcp and write $HOME\.tailscale-remotemcp\mcp-proxy-servers.json for mcp-proxy's --named-server-config option, in this shape:
{ "mcpServers": { "narwhallice": { "command": "C:\\Program Files\\narwhallice\\narwhallice.exe", "args": ["--mcp-bridge"], "enabled": true } } }
Use the command and args from `claude mcp get narwhallice`. Do not put any environment variables or secrets in this file. Show me the file afterwards.
```

### 4.3 Write the launcher script

The launcher loads the server's secret, starts the proxy, writes a log, and restarts the proxy if it ever exits.

Two settings matter:

- **`--allowed-host`** must name `<provider-dns>`. Without it, `mcp-proxy` rejects every request that arrives through Tailscale with **421 Invalid Host header**.
- **The secret is read from where the provider already keeps it**, so it is never copied anywhere new. In this example that's the provider's Claude Code config (`~/.claude.json`).

**Route A: PowerShell.** Replace `<provider-dns>` on the fifth line before running:
```powershell
@'
$dir   = "$HOME\.tailscale-remotemcp"
$log   = "$dir\mcp-proxy.log"
$proxy = "$HOME\.local\bin\mcp-proxy.exe"
$dns   = "<provider-dns>"
Start-Sleep 30   # give apps that start at sign-in time to open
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
> 🎵 The two `$cfg` lines load Narwhallice's token. For your server:
> - **Secret in Claude Code's config:** replace `NARWHALLICE_MCP_TOKEN` (both places) and `narwhallice` with your variable and server names. If `claude mcp get` showed the server with **local** scope rather than user scope, its entry is under `projects.<path>.mcpServers` in `~/.claude.json`, not the top-level `mcpServers`.
> - **Secret already set as a Windows environment variable** (the config shows `${VAR}`): delete those two lines.
> - **No secret:** delete the `$cfg`, `$env:` and `Remove-Variable` lines.
> - **Several servers with secrets:** add one `$env:...` line per secret.

**Route B: Agent prompt**
```
Write a PowerShell launcher script at $HOME\.tailscale-remotemcp\start-remotemcp.ps1. It must:
1. Wait 30 seconds at start.
2. Loop forever: read NARWHALLICE_MCP_TOKEN for the narwhallice server from $HOME\.claude.json (wherever `claude mcp get narwhallice` says it is scoped) into $env:NARWHALLICE_MCP_TOKEN, then run "$HOME\.local\bin\mcp-proxy.exe" --host 127.0.0.1 --port 8096 --pass-environment --allowed-host <provider-dns> --allowed-host <provider-dns>:443 --named-server-config "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json", appending all output to $HOME\.tailscale-remotemcp\mcp-proxy.log, and log a timestamped line before each start and after each exit, sleeping 10 seconds before restarting.
Never print, log or copy the token value anywhere else. Show me the script with no secret values in it.
```
> 🎵 Replace the server name and variable name, and `<provider-dns>`.

### 4.4 Run it automatically at sign-in, with no window

A scheduled task starts the launcher whenever you sign in. It runs through `conhost.exe --headless`. Without that, Windows Terminal (the default console on recent Windows) shows an empty window, and **closing that window stops the proxy**.

**Route A: PowerShell**
```powershell
$pwsh     = (Get-Command pwsh).Source
$script   = "$HOME\.tailscale-remotemcp\start-remotemcp.ps1"
$action   = New-ScheduledTaskAction -Execute 'conhost.exe' -Argument "--headless `"$pwsh`" -NoProfile -ExecutionPolicy Bypass -File `"$script`""
$trigger  = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"
$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable
Register-ScheduledTask -TaskName 'tailscale-remotemcp proxy' -Action $action -Trigger $trigger -Settings $settings -Description 'mcp-proxy for remote MCP over Tailscale'
Start-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
```
If registering says access is denied, run this block in an **Administrator** `pwsh` window.

**Route B: Agent prompt**
```
Register a Windows scheduled task named "tailscale-remotemcp proxy" that runs at my sign-in, with no time limit and allowed on battery. Its action must be conhost.exe with arguments: --headless "<full path to pwsh.exe>" -NoProfile -ExecutionPolicy Bypass -File "$HOME\.tailscale-remotemcp\start-remotemcp.ps1". Then start it. If registering needs Administrator rights, give me the exact commands to run in an Administrator pwsh window instead of trying to elevate.
```

### 4.5 Check the proxy is running

Wait about 45 seconds (the launcher pauses 30 seconds first), then:

**Route A: PowerShell**
```powershell
Get-NetTCPConnection -LocalPort 8096 -State Listen
Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy.log" -Tail 12
```
**Expected:**
- a line showing `127.0.0.1  8096 ... Listen`
- a log that lists `http://127.0.0.1:8096/servers/narwhallice/mcp` and ends with `Uvicorn running on http://127.0.0.1:8096`
- **no window open** for the proxy

**Route B: Agent prompt**
```
Check that something is listening on 127.0.0.1:8096 and show me the last 12 lines of $HOME\.tailscale-remotemcp\mcp-proxy.log. Confirm the log lists the /servers/narwhallice/mcp endpoint and ends with "Uvicorn running". Don't show anything that looks like a token.
```

### 4.6 Publish it on your tailnet

This only needs doing once; the setting survives restarts.

**Route A: PowerShell**
```powershell
tailscale serve --bg --https=443 http://127.0.0.1:8096
tailscale serve status
```
- **The first time**, Tailscale may print a link to enable HTTPS certificates for your tailnet. Open it, approve, and run the first command again.
- **If it says access is denied**, use an Administrator window.

**Expected:**
```
https://<provider-dns> (tailnet only)
|-- / proxy http://127.0.0.1:8096
```

**Route B: Agent prompt**
```
Run `tailscale serve --bg --https=443 http://127.0.0.1:8096` and then `tailscale serve status`. If it prints a link to enable HTTPS certificates, show me the link and wait for me to approve it, then run it again. Never use `tailscale funnel`. Confirm the status says "tailnet only".
```

### 4.7 Servers that already speak HTTP

If step 3.2 showed your server as Type `http` on a local port, it can be served directly instead of through `mcp-proxy` (skip 4.2–4.5 for it):
```powershell
tailscale serve --bg --https=443 --set-path=/<server-name> http://127.0.0.1:<PORT>
```
Its consumer URL is then `https://<provider-dns>/<server-name>/mcp`. If that returns 404, the server doesn't accept the path prefix. Add it to the servers file instead, with command `mcp-proxy` and args `["--transport","streamablehttp","http://127.0.0.1:<PORT>/mcp"]`. That route has not been tested.

### 4.8 Share the output folder (only if the server writes files)

MCP tools that create files usually return a **path on the provider**, which doesn't exist on the consumer. Sharing the output folder read-only over the tailnet lets consumers download results.

**Route A: PowerShell.** Run in an **Administrator** PowerShell window (Windows requires elevation to serve a folder):
```powershell
tailscale serve --bg --https=443 --set-path=/narwhallice-out "$env:APPDATA\dev.narwhallice.studio\songs"
tailscale serve status
```
> 🎵 Narwhallice stores each song as `songs\<songId>\audio.wav` under that folder. For your server, find the folder from a real result (for example the path a tool returns after creating something), and pick a path name like `/<server-name>-out`.

**Expected:** two entries, `/` pointing to the proxy and `/narwhallice-out/` pointing to the folder, both "tailnet only". Every device on your tailnet can read these files; nothing outside it can.

**Route B: Agent prompt**
```
I want to share my MCP server's output folder read-only over my tailnet with tailscale serve. Find the folder where narwhallice saves songs (from its documentation, its settings, or a path one of its tools has returned), then give me the exact `tailscale serve --bg --https=443 --set-path=/narwhallice-out "<folder>"` command to run in an Administrator PowerShell window. Don't try to elevate yourself, and never use funnel.
```

### 4.9 Start the app at sign-in

Apps like Narwhallice only run after someone signs in, and the scheduled task also starts at sign-in.

- Turn on the app's own **start with Windows** setting, if it has one. If not, press **Win+R**, type `shell:startup`, and put a shortcut to the app in that folder.
- **After a restart with nobody at the keyboard**, nothing runs until someone signs in. You have two options:
  - **Tailscale "Run unattended"** (tray icon → Preferences) keeps the provider on your tailnet before sign-in. You can then sign in remotely over Remote Desktop through Tailscale (needs Windows Pro), and everything starts.
  - **Automatic sign-in** (for example Microsoft's Sysinternals Autologon) is fully hands-off, but anyone with physical access gets your desktop. That's a security decision only you can make.
- Set Windows Update **Active Hours** and a **power plan that never sleeps**, so the provider stays reachable.

✅ **The provider is done.**

---

## 5. Consumer setup (each client machine)

Everything in this section happens on 💻 **CONSUMER**.

### 5.1 Install the skill

**Route A: PowerShell**, from a clone of this repository:
```powershell
Copy-Item -Recurse ./tailscale-remotemcp "$HOME/.claude/skills/"
```

**Route B: Agent prompt**
```
Clone https://github.com/MushroomFleet/tailscale-remotemcp-skill and copy its tailscale-remotemcp folder into ~/.claude/skills/. Tell me when it's installed.
```

Start a **new** Claude Code session afterwards, so the skill is picked up.

> **Note:** the skill's own provider instructions are shorter than section 4 of this guide. Where they differ, follow this guide: the provider uses a servers file, `--allowed-host` and a scheduled task. Mention that to your agent, as the prompts below do.

### 5.2 Check the connection

**Route A: PowerShell**
```powershell
tailscale ping --c 3 <provider-hostname>
Invoke-RestMethod "https://<provider-dns>/status"
```
**Expected:** `pong` replies (`via <ip>:<port>` is a direct connection; `via DERP` is relayed and slower), then a status reply from `mcp-proxy`. The very first HTTPS request can take a few seconds while the certificate is issued; if it times out, run it again.

**Route B: Agent prompt**
```
Use the tailscale-remotemcp skill. Create the registry at ~/.tailscale-remotemcp/registry.json if it doesn't exist, set the provider hostname to <provider-hostname>, then run Step 0 preflight with pwsh and tell me whether the connection is direct or via DERP. Fill in only the desktop fields for now.
```

### 5.3 Test the server and register it

**Route A: PowerShell**
```powershell
claude mcp add --transport http --scope user narwhallice-remote "https://<provider-dns>/servers/narwhallice/mcp"
claude mcp list
```
**Expected:** `narwhallice-remote: https://<provider-dns>/servers/narwhallice/mcp (HTTP) - ✔ Connected`
> 🎵 Replace both `narwhallice`s with your server name. The `-remote` suffix keeps it separate from any local copy of the same server.

**Route B: Agent prompt**
```
Use the tailscale-remotemcp skill. The provider was set up following INSTALLATION-GUIDE.md: mcp-proxy runs from a scheduled task using a --named-server-config file, with --allowed-host for the provider's DNS name, published with tailscale serve. Fill in the narwhallice entry in the registry (hostMode stdio-proxy, path /servers/narwhallice/mcp), then run the Step 2 probe and show me the tool list. If it works, record the tools and today's date, register it in Claude Code as narwhallice-remote at user scope, and show me `claude mcp list`. If the probe fails, use the troubleshooting table in INSTALLATION-GUIDE.md before changing anything.
```

**Then exit Claude Code and start a new session.** Remote tools only load in sessions started after registration.

### 5.4 First real call

**Route A: in Claude Code.** In the new session, type `/mcp` to confirm `narwhallice-remote` is connected and its tools are listed. Then ask for something small, for example *"Use narwhallice-remote to check the seat status."*

To download a result yourself:
```powershell
Invoke-WebRequest "https://<provider-dns>/narwhallice-out/<songId>/audio.wav" -OutFile "$HOME\Downloads\audio.wav"
```

**Route B: Agent prompt**
```
Use the tailscale-remotemcp skill. Run preflight, then:
1. Call narwhallice-remote get_seat_status to confirm the server's token is working (read-only).
2. Generate one short test track with generate_song, then wait_for_song.
3. Call get_song and show me the audioPath.
4. Download the file from https://<provider-dns>/narwhallice-out/ (the part of audioPath below the songs folder, with / separators) into ~/Downloads/narwhallice-remote/, check it's a valid audio file, and give me the local path.
Record the output folder, fetch URL and download folder in the registry.
```
> 🎵 For your server, replace the tool names with a read-only status tool, a small "create something" tool, and the tool that reports where the result was saved.

✅ **Setup is complete** once the downloaded file opens on the consumer.

---

## 6. Everyday use

- Start Claude Code on the consumer and use the `narwhallice-remote` tools as normal. Asking the agent to *"use the tailscale-remotemcp skill"* first makes it check the provider is online before calling anything.
- Long jobs (music, video) can outlast default tool timeouts. Prefer submit-then-wait tools where the server has them (Narwhallice: `generate_song` then `wait_for_song`), or raise Claude Code's `MCP_TOOL_TIMEOUT`.
- Destructive tools stay under the server's own control. Narwhallice's delete tools only work if *Allow Destructive Tools* is turned on in its MCP settings.

**Restarting the proxy after changing the servers file or launcher (🖥️ PROVIDER):**
```powershell
Stop-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
Get-NetTCPConnection -LocalPort 8096 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
Start-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
```

---

## 7. Adding another MCP server

🖥️ **PROVIDER**
1. Add an entry to `mcp-proxy-servers.json` (step 4.2).
2. If it needs a secret, add a load line to the launcher (step 4.3).
3. Restart the proxy (section 6), then check the log lists `/servers/<new-name>/mcp`.
4. If it writes files, share its output folder (step 4.8).

`--allowed-host` and the main `tailscale serve` mapping don't change.

💻 **CONSUMER**
Repeat steps 5.3 and 5.4 with the new name.

---

## 8. Troubleshooting

| Symptom | Where | Cause | Fix |
|---|---|---|---|
| Provider shows offline | 💻 | Provider asleep, or Tailscale not running | Wake it; check Tailscale is connected |
| `tailscale ping` says `via DERP` | 💻 | No direct path (common on mobile networks) | Works, just slower for downloads |
| **HTTP 421 "Invalid Host header"**, even on `/status` | 💻 | Proxy started without `--allowed-host <provider-dns>` | Fix the launcher (4.3), restart the proxy |
| Connection refused / 502 | 💻 | Proxy not running | Check 4.5 on the provider |
| `tailscale serve status` says "No serve config" | 🖥️ | Step 4.6 not run | Run 4.6 |
| 404 on the MCP URL | 💻 | Wrong server name in the URL | Use the path the proxy log lists |
| Tools listed, but calls fail with auth errors | 💻 | The secret isn't reaching the server | Check the launcher's load lines (4.3) |
| `mcp-proxy` not found after installing | 🖥️ | PATH not refreshed | `uv tool update-shell`, then a new window |
| Long `--named-server '...'` command fails | 🖥️ | Windows path quoting | Use the servers file (4.2) instead |
| An empty PowerShell window stays open | 🖥️ | Task not using `conhost --headless` | Redo 4.4. Closing that window stops the proxy |
| Remote tools missing in Claude Code | 💻 | Session started before registering | Start a new session |
| Calls time out during long jobs | 💻 | Client timeout shorter than the job | Use submit-then-wait tools, or raise `MCP_TOOL_TIMEOUT` |
| Download returns 404 | 💻 | Output folder not shared, or wrong path | Check 4.8 and rebuild the URL from the tool's returned path |
| Nothing works after a restart | 🖥️ | Nobody has signed in yet | See 4.9 |

When something fails, the two most useful things to check are the proxy log on the provider (`Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy.log" -Tail 20`) and `tailscale serve status`. Never paste anything that looks like a token when asking for help.

---

## 9. Uninstalling

🖥️ **PROVIDER**
```powershell
Unregister-ScheduledTask -TaskName 'tailscale-remotemcp proxy' -Confirm:$false
Get-NetTCPConnection -LocalPort 8096 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
tailscale serve --https=443 --set-path=/narwhallice-out off   # Administrator window; only if you shared a folder
tailscale serve --https=443 off
Remove-Item -Recurse "$HOME\.tailscale-remotemcp"
uv tool uninstall mcp-proxy
```
`tailscale serve reset` also works, but it removes **every** serve mapping on the machine, including any you made for other things.

💻 **CONSUMER**
```powershell
claude mcp remove narwhallice-remote --scope user
Remove-Item -Recurse "$HOME/.tailscale-remotemcp"
Remove-Item -Recurse "$HOME/.claude/skills/tailscale-remotemcp"
```

---

## 10. What has and hasn't been tested

**Tested end to end:** a Windows provider with an RTX 4090 running Narwhallice 0.1.6, and a Windows consumer running Claude Code. Covered: discovery, probing, registering, a tool call, a generated track, and the file downloaded and verified on the consumer.

**Not yet tested:**
- macOS, Linux or ChromeOS consumers
- macOS or Linux providers
- servers that already speak HTTP (4.7)
- several servers behind one proxy
- unattended restarts with Autologon or Remote Desktop sign-in

If you get one of these working, an issue or pull request with your steps is very welcome.

---

## Security summary

- Everything is **tailnet only** through `tailscale serve`. This setup never uses `tailscale funnel`, which would publish to the internet.
- `mcp-proxy` listens on `127.0.0.1` only; Tailscale is the only way in.
- Secrets stay where the provider already keeps them. They are never written to the servers file, the registry, the logs or command lines, and never pasted into chat.
- Anyone on your tailnet can reach these tools and read the shared output folder. Use [Tailscale access controls](https://tailscale.com/kb/1018/acls) if your tailnet includes devices or people that shouldn't have that access.
