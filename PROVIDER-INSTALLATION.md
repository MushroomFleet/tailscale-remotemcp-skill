# Provider Installation: tailscale-remotemcp

*For skill version 2.0.0. The provider is the **GPU workstation** that runs the MCP servers.*

This guide sets up the provider on its own. The consumer (the non-GPU machine) has its own guide, [CONSUMER-INSTALLATION.md](CONSUMER-INSTALLATION.md). **The two can be done at the same time, by two different people or agents.** Nothing here needs anything from the consumer, and the consumer waits by itself until this side is ready.

Every step has two routes:

- **Route A: PowerShell.** Run the commands yourself.
- **Route B: Agent.** Paste the prompt into Claude Code (or another capable coding agent) running **on the provider**.

There is also a single [all-in-one agent prompt](#all-in-one-agent-prompt) that does the whole guide.

> 🎵 **Real-world example: Narwhallice.** This guide uses Narwhallice (a local music-generation app with a built-in MCP server) as its worked example, because that is the setup it was tested on. Anything in a 🎵 box, and any value that mentions `narwhallice`, is specific to that app. **If you are sharing a different MCP server, replace those values with your own.**

**On macOS or Linux?** Only a Windows provider is documented and tested. Give this guide to your agent and ask for the equivalent steps (for example `launchd` or `systemd` in place of the scheduled task). The guide explains why each step exists, so it translates easily.

---

## The shared contract

Both guides must use the same values. **If you change one here, change it in [CONSUMER-INSTALLATION.md](CONSUMER-INSTALLATION.md) too.**

| Value | 🎵 Narwhallice | Used here in |
|---|---|---|
| Server name | `narwhallice` | P3 (servers file key, which becomes the URL path) |
| MCP path | `/servers/narwhallice/mcp` | P6 (log check) |
| Consumer registration name | `narwhallice-remote` | not used here |
| Output share path | `/narwhallice-out` | P8 |
| Output layout | `<songId>/audio.wav` | P8 |
| Read-only status tool | `get_seat_status` | not used here |
| Proxy port | `8096` | P4, P6, P7 (local only) |
| Provider DNS name | each side finds it itself | P1 |

---

## What you will end up with

```
                        PROVIDER (GPU workstation, Windows)
tailnet ──HTTPS──►  tailscale serve :443  (tailnet only)
                      ├─ /                  ─► 127.0.0.1:8096  mcp-proxy  (scheduled task, no window)
                      │                          └─ /servers/narwhallice/mcp ─► narwhallice.exe --mcp-bridge
                      └─ /narwhallice-out/  ─► the app's output folder (read-only)
```

- **`mcp-proxy`** starts each stdio-only MCP server and re-exposes it over HTTP. It listens on `127.0.0.1` only.
- **A launcher script**, started by a **scheduled task** at sign-in, keeps `mcp-proxy` running with no window, loads the server's secret, and restarts the proxy if it exits.
- **`tailscale serve`** publishes the proxy, and optionally the output folder, as HTTPS on this machine's Tailscale name. It is visible **only inside your tailnet**.

Everything in this guide runs on 🖥️ **PROVIDER**, in a **PowerShell 7** (`pwsh`) window, unless a step says **Administrator**.

---

## P0. Before you start

- [ ] Tailscale is installed, signed in, and connected.
- [ ] PowerShell 7.3 or later: `pwsh -v`. If it's missing: `winget install Microsoft.PowerShell`. Never use the older "Windows PowerShell" (5.1) for this guide.
- [ ] The MCP server already works locally.
  > 🎵 Narwhallice is installed and open, and `claude mcp list` on this machine shows it as connected.
- [ ] **Route B only:** Claude Code is installed on this machine.

---

## P1. Collect your details

### P1.1 This machine's Tailscale name

**Route A: PowerShell**
```powershell
(tailscale status --json | ConvertFrom-Json).Self.DNSName.TrimEnd('.')
```
Note the result, for example `mydesktop.tail1234.ts.net`. It's `<provider-dns>` from here on.

**Route B: Agent prompt**
```
Run `tailscale status --json` and give me this machine's own MagicDNS name (Self.DNSName, without the trailing dot). I'll call it <provider-dns>.
```

### P1.2 The MCP server's launch details

**Route A: PowerShell**
```powershell
claude mcp get narwhallice
```
> 🎵 Replace `narwhallice` with your server's name from `claude mcp list`.

Note the **Type** (should be `stdio`), **Command**, **Args**, and the **names** of any environment variables. Values show as `[REDACTED]`. You don't need them, and should never paste them anywhere.

> 🎵 Narwhallice: Type `stdio`, Command `C:\Program Files\narwhallice\narwhallice.exe`, Args `--mcp-bridge`, Environment `NARWHALLICE_MCP_TOKEN`.

If the Type is `http`, see [Servers that already speak HTTP](#servers-that-already-speak-http).

**Route B: Agent prompt**
```
Run `claude mcp get narwhallice` and tell me its type, command, args, scope, and the NAMES of any environment variables it needs. Never print environment variable values, tokens or secrets.
```

---

## P2. Install mcp-proxy

**Route A: PowerShell**
```powershell
winget install astral-sh.uv
```
Close the window, open a new `pwsh` window, then:
```powershell
uv tool install mcp-proxy
uv tool update-shell
```
Close the window, open a new `pwsh` window again, then check your version supports the host allow list:
```powershell
& "$HOME\.local\bin\mcp-proxy.exe" --help | Select-String 'allowed-host'
```
**Expected:** a line mentioning `--allowed-host`. If nothing prints: `uv tool upgrade mcp-proxy`, then check again.

**Route B: Agent prompt**
```
Install uv (winget install astral-sh.uv) if `uv --version` fails, then run `uv tool install mcp-proxy` and `uv tool update-shell`. Confirm "$HOME\.local\bin\mcp-proxy.exe" exists and its --help output includes --allowed-host; if not, run `uv tool upgrade mcp-proxy`. Tell me if I need to open a new terminal for PATH changes.
```

---

## P3. Write the servers file

`mcp-proxy` reads its servers from a JSON file. This avoids quoting problems with Windows paths that contain spaces. **It holds the command and arguments only, never secrets.**

**Route A: PowerShell**
```powershell
New-Item -ItemType Directory -Force "$HOME\.tailscale-remotemcp" | Out-Null
@{ mcpServers = @{
     narwhallice = @{ command = 'C:\Program Files\narwhallice\narwhallice.exe'; args = @('--mcp-bridge'); enabled = $true }
} } | ConvertTo-Json -Depth 5 | Set-Content "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json" -Encoding utf8
Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json"
```
> 🎵 Replace the key `narwhallice` (the server name from the contract), the `command` path and the `args` with your server's values from P1.2.

**Route B: Agent prompt**
```
Create the folder $HOME\.tailscale-remotemcp and write $HOME\.tailscale-remotemcp\mcp-proxy-servers.json for mcp-proxy's --named-server-config option, in this shape:
{ "mcpServers": { "narwhallice": { "command": "C:\\Program Files\\narwhallice\\narwhallice.exe", "args": ["--mcp-bridge"], "enabled": true } } }
Use the command and args from `claude mcp get narwhallice`. Do not put environment variables or secrets in this file. Show me the file afterwards.
```

---

## P4. Write the launcher script

The launcher loads the server's secret, starts the proxy, logs, and restarts the proxy if it exits.

- **`--allowed-host` must name `<provider-dns>`** from P1.1. Without it, `mcp-proxy` rejects every request that arrives through Tailscale with **421 Invalid Host header**. The name is written into the script, not looked up at start, because Tailscale may not be connected yet when you sign in.
- **The secret is read from where this machine already keeps it**, so it is never copied anywhere new. Here that's Claude Code's config (`~/.claude.json`).

**Route A: PowerShell.** Replace `<provider-dns>` on the fifth line first:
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
> - **Secret in Claude Code's config:** replace `NARWHALLICE_MCP_TOKEN` (twice) and `narwhallice` with your names. If P1.2 showed **local** scope, the entry is under `projects.<path>.mcpServers` in `~/.claude.json`, not the top-level `mcpServers`.
> - **Secret already a Windows environment variable** (the config shows `${VAR}`): delete those two lines.
> - **No secret:** delete the `$cfg`, `$env:` and `Remove-Variable` lines.
> - **Several servers with secrets:** one `$env:...` line per secret.

**Route B: Agent prompt**
```
Write a PowerShell launcher script at $HOME\.tailscale-remotemcp\start-remotemcp.ps1. It must:
1. Wait 30 seconds at start.
2. Loop forever: read NARWHALLICE_MCP_TOKEN for the narwhallice server from $HOME\.claude.json (wherever `claude mcp get narwhallice` says it is scoped) into $env:NARWHALLICE_MCP_TOKEN, then run "$HOME\.local\bin\mcp-proxy.exe" --host 127.0.0.1 --port 8096 --pass-environment --allowed-host <provider-dns> --allowed-host <provider-dns>:443 --named-server-config "$HOME\.tailscale-remotemcp\mcp-proxy-servers.json", appending all output to $HOME\.tailscale-remotemcp\mcp-proxy.log, logging a timestamped line before each start and after each exit, and sleeping 10 seconds before restarting.
Write <provider-dns> into the script as a fixed value (this machine's Self.DNSName from `tailscale status --json`); don't look it up at runtime. Never print, log or copy the token value. Show me the script.
```

---

## P5. Run it at sign-in, with no window

A scheduled task starts the launcher at sign-in. It runs through `conhost.exe --headless`. Without that, Windows Terminal (the default console on recent Windows) shows an empty window, and **closing that window stops the proxy**.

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

---

## P6. Check the proxy is running

Wait about 45 seconds (the launcher pauses 30 seconds first).

**Route A: PowerShell**
```powershell
Get-NetTCPConnection -LocalPort 8096 -State Listen
Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy.log" -Tail 12
```
**Expected:**
- a line showing `127.0.0.1  8096 ... Listen`
- a log listing `http://127.0.0.1:8096/servers/narwhallice/mcp` and ending `Uvicorn running on http://127.0.0.1:8096`
- **no window open** for the proxy

**Route B: Agent prompt**
```
Check that something is listening on 127.0.0.1:8096 and show me the last 12 lines of $HOME\.tailscale-remotemcp\mcp-proxy.log. Confirm the log lists /servers/narwhallice/mcp and ends with "Uvicorn running". Don't show anything that looks like a token.
```

---

## P7. Publish on your tailnet

Once only; the setting survives restarts.

**Route A: PowerShell**
```powershell
tailscale serve --bg --https=443 http://127.0.0.1:8096
tailscale serve status
```
- **The first time**, Tailscale may print a link to enable HTTPS certificates. Open it, approve, and run the first command again.
- **If access is denied**, use an Administrator window.

**Expected:**
```
https://<provider-dns> (tailnet only)
|-- / proxy http://127.0.0.1:8096
```

**Route B: Agent prompt**
```
Run `tailscale serve --bg --https=443 http://127.0.0.1:8096` and then `tailscale serve status`. If it prints a link to enable HTTPS certificates, show me the link and wait for me to approve it, then run it again. Never use `tailscale funnel`. Confirm the status says "tailnet only".
```

---

## P8. Share the output folder

Only if the server writes files. Tools return paths on this machine, which consumers can't open, so the output folder is shared **read-only** over the tailnet for them to download from.

**Route A: PowerShell.** Run in an **Administrator** PowerShell window (Windows needs elevation to serve a folder):
```powershell
tailscale serve --bg --https=443 --set-path=/narwhallice-out "$env:APPDATA\dev.narwhallice.studio\songs"
tailscale serve status
```
> 🎵 Narwhallice keeps each song at `songs\<songId>\audio.wav` in that folder. For your server, find the output folder (its settings, its docs, or a path a tool returned after creating something), and use the output share path from the contract.

**Expected:** two entries, both "tailnet only": `/` pointing to the proxy, and `/narwhallice-out/` pointing to the folder. Every device on your tailnet can read these files; nothing outside it can.

**Route B: Agent prompt**
```
Find the folder where narwhallice saves songs on this machine (check that it exists and contains per-song folders). Then give me the exact command `tailscale serve --bg --https=443 --set-path=/narwhallice-out "<folder>"` to run in an Administrator PowerShell window. Don't try to elevate yourself, and never use funnel. After I've run it, check `tailscale serve status` shows both entries.
```

---

## P9. Readiness check

This confirms the provider is ready for consumers. The consumer guide waits for exactly this URL.

**Route A: PowerShell**
```powershell
$dns = (tailscale status --json | ConvertFrom-Json).Self.DNSName.TrimEnd('.')
(Invoke-WebRequest "https://$dns/status" -SkipHttpErrorCheck).StatusCode
```
- **`200`:** ready. Consumers can now connect.
- **`421`:** the launcher's `--allowed-host` doesn't match `$dns`. Fix P4 and restart (see [Restarting the proxy](#restarting-the-proxy)).
- **An error or timeout:** check P6 and P7. The first HTTPS request can take a few seconds while the certificate is issued, so try once more. If this check fails only here on the provider but P6 and P7 look right, the consumer's own check is what counts.

**Route B: Agent prompt**
```
Get this machine's MagicDNS name from `tailscale status --json` (Self.DNSName) and request https://<that name>/status. Report the HTTP status code: 200 means ready; 421 means the launcher's --allowed-host doesn't match the name; anything else, check the proxy log and `tailscale serve status`.
```

✅ **The provider is ready** once this returns `200`. Consumers that are already waiting will continue by themselves.

---

## P10. Keep it running

- **Start the app at sign-in:** turn on its own *start with Windows* setting, or press **Win+R**, type `shell:startup`, and put a shortcut to the app there.
- **Restarts with nobody at the keyboard:** nothing runs until someone signs in. You have two options:
  - **Tailscale "Run unattended"** (tray icon → Preferences) keeps this machine on the tailnet before sign-in. You can then sign in remotely with Remote Desktop over Tailscale (needs Windows Pro).
  - **Automatic sign-in** (for example Sysinternals Autologon) is hands-off, but anyone with physical access gets your desktop. That's your security decision.
- Set Windows Update **Active Hours** and a **power plan that never sleeps**.

---

## Servers that already speak HTTP

If P1.2 shows Type `http` on a local port, it can be served directly; skip P3–P6 for it:
```powershell
tailscale serve --bg --https=443 --set-path=/<server-name> http://127.0.0.1:<PORT>
```
Its consumer URL is `https://<provider-dns>/<server-name>/mcp`; tell whoever sets up the consumer. If that returns 404, the server doesn't accept the path prefix. Add it to the servers file instead, with command `mcp-proxy` and args `["--transport","streamablehttp","http://127.0.0.1:<PORT>/mcp"]`. That route has not been tested.

---

## Restarting the proxy

After changing the servers file or the launcher:
```powershell
Stop-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
Get-NetTCPConnection -LocalPort 8096 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
Start-ScheduledTask -TaskName 'tailscale-remotemcp proxy'
```
Then repeat P6 and P9.

---

## Adding another MCP server

1. Add an entry to the servers file (P3).
2. If it needs a secret, add a load line to the launcher (P4).
3. Restart the proxy, then check the log lists `/servers/<new-name>/mcp` (P6).
4. If it writes files, share its output folder (P8).
5. Add the new server's row to the shared contract in **both** guides.

`--allowed-host` and the main `tailscale serve` mapping don't change.

---

## Troubleshooting

Problems are often first seen on the consumer. The consumer guide points here for fixes that belong on this machine.

| Symptom | Cause | Fix |
|---|---|---|
| **421 "Invalid Host header"** (seen here at P9, or by a consumer) | `--allowed-host` missing or wrong | Fix P4 with this machine's exact DNS name, then restart |
| Consumer gets connection refused / 502 | Proxy not running | P6; check the task and the log |
| `tailscale serve status` says "No serve config" | P7 not run | Run P7 |
| Consumer gets 404 on the MCP URL | Server name in the servers file differs from the contract | Make P3 match the contract, then restart |
| Consumer's tools list, but calls fail with auth errors | The secret isn't loaded | Check the launcher's load lines (P4) against P1.2's scope |
| Consumer gets 404 downloading files | P8 not done, or wrong folder | Run P8; check the folder holds the expected layout |
| `mcp-proxy` not found after installing | PATH not refreshed | `uv tool update-shell`, new window |
| A long `--named-server '...'` command fails | Windows path quoting | Use the servers file (P3) |
| An empty PowerShell window stays open | Task not using `conhost --headless` | Redo P5. Closing that window stops the proxy |
| Nothing works after a restart | Nobody has signed in | P10 |

Most useful to check: `Get-Content "$HOME\.tailscale-remotemcp\mcp-proxy.log" -Tail 20` and `tailscale serve status`. Never share anything that looks like a token.

---

## Uninstalling

```powershell
Unregister-ScheduledTask -TaskName 'tailscale-remotemcp proxy' -Confirm:$false
Get-NetTCPConnection -LocalPort 8096 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
tailscale serve --https=443 --set-path=/narwhallice-out off   # Administrator window; only if you did P8
tailscale serve --https=443 off
Remove-Item -Recurse "$HOME\.tailscale-remotemcp"
uv tool uninstall mcp-proxy
```
`tailscale serve reset` also works, but removes **every** serve mapping on the machine, including any made for other things.

---

## All-in-one agent prompt

Paste this into an agent running **on the provider**. It does P1–P9 in order and stops whenever it needs you.

```
Set up this Windows machine as a tailscale-remotemcp provider, following PROVIDER-INSTALLATION.md (skill version 2.0.0). Use pwsh 7.3+ for everything. The MCP server to share is "narwhallice" (read its command, args, scope and secret variable names from `claude mcp get narwhallice`).

Do in order, showing me the result of each:
P1. Get this machine's MagicDNS name (tailscale status --json, Self.DNSName).
P2. Install uv and mcp-proxy if missing; confirm mcp-proxy --help lists --allowed-host.
P3. Write $HOME\.tailscale-remotemcp\mcp-proxy-servers.json (mcpServers.narwhallice: command, args, enabled) with no secrets.
P4. Write $HOME\.tailscale-remotemcp\start-remotemcp.ps1: wait 30s, then loop: load the server's secret from $HOME\.claude.json into its environment variable, run mcp-proxy --host 127.0.0.1 --port 8096 --pass-environment --allowed-host <dns> --allowed-host <dns>:443 --named-server-config <servers file>, append output to mcp-proxy.log, restart after 10s if it exits. Write the DNS name in as a fixed value.
P5. Register scheduled task "tailscale-remotemcp proxy" at my sign-in, action conhost.exe --headless "<pwsh path>" -NoProfile -ExecutionPolicy Bypass -File "<launcher>", no time limit; start it.
P6. After 45s, confirm 127.0.0.1:8096 is listening and the log lists /servers/narwhallice/mcp.
P7. Run tailscale serve --bg --https=443 http://127.0.0.1:8096 (show me any HTTPS-enable link and wait for me).
P8. Find narwhallice's songs folder and give me the Administrator command to share it at /narwhallice-out; wait for me to run it.
P9. Request https://<dns>/status and report the status code (200 = ready).

Rules: never print, log or copy secret values; never use tailscale funnel; never try to elevate yourself, give me Administrator commands instead; if a step fails, use the troubleshooting table in PROVIDER-INSTALLATION.md before changing anything.
```
> 🎵 Replace `narwhallice`, `/servers/narwhallice/mcp` and `/narwhallice-out` with your contract values.

---

## What has and hasn't been tested

**Tested:** a Windows provider with an RTX 4090 running Narwhallice 0.1.6, set up by hand, serving a Windows consumer end to end (tool calls, generation, file download).

**Not yet tested:** Route B on the provider, the all-in-one prompt, the P9 check run on the provider itself, macOS or Linux providers, HTTP servers, several servers behind one proxy, unattended restarts, and the uninstall steps.

---

## Security summary

- **Tailnet only** through `tailscale serve`, never `tailscale funnel`.
- `mcp-proxy` listens on `127.0.0.1` only; Tailscale is the only way in.
- Secrets stay where this machine already keeps them. They never go in the servers file, logs or command lines.
- Anyone on your tailnet can reach these tools and read the shared folder. Use [Tailscale access controls](https://tailscale.com/kb/1018/acls) if that's too broad.
