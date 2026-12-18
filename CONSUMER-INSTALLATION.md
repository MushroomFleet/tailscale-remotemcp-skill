# Consumer Installation: tailscale-remotemcp

*For skill version 2.0.0. A consumer is a **non-GPU machine** that uses the provider's MCP tools over Tailscale.*

This guide sets up a consumer on its own. The provider (the GPU workstation) has its own guide, [PROVIDER-INSTALLATION.md](PROVIDER-INSTALLATION.md). **The two can be done at the same time, by two different people or agents.** Steps C1–C3 need nothing from the provider. At C4 this side waits by itself until the provider is ready, so nobody has to relay a message.

Every step has two routes:

- **Route A: PowerShell.** Run the commands yourself.
- **Route B: Agent.** Paste the prompt into Claude Code running **on this consumer**.

There is also a single [all-in-one agent prompt](#all-in-one-agent-prompt) that does the whole guide.

> 🎵 **Real-world example: Narwhallice.** This guide uses Narwhallice (a local music-generation app with a built-in MCP server) as its worked example. Anything in a 🎵 box, and any value that mentions `narwhallice`, is specific to that app. **If the provider shares a different MCP server, replace those values with its contract values.**

**On macOS, Linux or ChromeOS?** Only a Windows consumer is tested. Give this guide to your agent and ask for the equivalent steps. Most of it is plain `tailscale`, `pwsh` and `claude` commands, which exist on those platforms too.

---

## The shared contract

Both guides must use the same values. **If you change one here, change it in [PROVIDER-INSTALLATION.md](PROVIDER-INSTALLATION.md) too.**

| Value | 🎵 Narwhallice | Used here in |
|---|---|---|
| Server name | `narwhallice` | C3 (registry key) |
| MCP path | `/servers/narwhallice/mcp` | C5 |
| Consumer registration name | `narwhallice-remote` | C5, C6 |
| Output share path | `/narwhallice-out` | C6 |
| Output layout | `<songId>/audio.wav` | C6 |
| Read-only status tool | `get_seat_status` | C3, C6 |
| Proxy port | `8096` | not used here (provider only) |
| Provider DNS name | each side finds it itself | C2 |

---

## What you will end up with

```
CONSUMER (Claude Code)                              PROVIDER
  mcp__narwhallice-remote__* tools ──HTTPS over tailnet──► https://<provider-dns>/servers/narwhallice/mcp
  downloads into ~/Downloads/narwhallice-remote/ ◄──────── https://<provider-dns>/narwhallice-out/
```

- The **`tailscale-remotemcp` skill** checks the connection, tests the server, registers it in Claude Code, and brings output files back.
- A **registry file** (`~/.tailscale-remotemcp/registry.json`) records everything about each remote server.
- The provider's tools appear in Claude Code as `mcp__narwhallice-remote__<tool>`.

Everything in this guide runs on 💻 **CONSUMER**, in a **PowerShell 7** (`pwsh`) window or Claude Code.

---

## C0. Before you start

- [ ] Tailscale is installed, signed in to **the same tailnet as the provider**, and connected.
- [ ] PowerShell 7.3 or later: `pwsh -v`. If it's missing: `winget install Microsoft.PowerShell`.
- [ ] [Claude Code](https://docs.claude.com/en/docs/claude-code) is installed.

---

## C1. Install the skill

**Route A: PowerShell**, from a clone of the repository:
```powershell
git clone https://github.com/MushroomFleet/tailscale-remotemcp-skill
Copy-Item -Recurse ./tailscale-remotemcp-skill/tailscale-remotemcp "$HOME/.claude/skills/"
```

**Route B: Agent prompt**
```
Clone https://github.com/MushroomFleet/tailscale-remotemcp-skill and copy its tailscale-remotemcp folder into ~/.claude/skills/. Tell me when it's installed.
```

Start a **new** Claude Code session afterwards, so the skill is picked up.

---

## C2. Find the provider

**Route A: PowerShell**
```powershell
tailscale status
```
Find the provider in the list; the second column is `<provider-hostname>`. Then get its full DNS name, and test the link:
```powershell
(tailscale status --json | ConvertFrom-Json).Peer.PSObject.Properties.Value |
  Where-Object HostName -eq '<provider-hostname>' | ForEach-Object { $_.DNSName.TrimEnd('.') }
tailscale ping --c 3 <provider-hostname>
```
The first result is `<provider-dns>`. For the ping, `via <ip>:<port>` is a direct connection; `via DERP` is relayed (it works, but downloads are slower).

**Route B: Agent prompt**
```
Run `tailscale status` and show me the machines on my tailnet. I'll tell you which one is the GPU provider. Then give me its hostname and full MagicDNS name (the peer's DNSName from `tailscale status --json`, without the trailing dot), and run `tailscale ping --c 3` to it and tell me whether the connection is direct or via DERP.
```

---

## C3. Create the registry and run preflight

**Route B: Agent prompt** (recommended; the skill builds the registry):
```
Use the tailscale-remotemcp skill. Create the registry at ~/.tailscale-remotemcp/registry.json if it doesn't exist. Set desktop.hostname to <provider-hostname>, then run Step 0 preflight with pwsh and fill in desktop.dnsName. Add a narwhallice server entry with hostMode stdio-proxy, path /servers/narwhallice/mcp, clientName narwhallice-remote, readOnlyCheckTool get_seat_status, and outputs: method serve-dir, fetchBase https://<dnsName>/narwhallice-out, itemLayout <songId>/audio.wav, laptopDir ~/Downloads/narwhallice-remote. Leave desktopDir, tools and lastVerified empty for now.
```

**Route A: PowerShell.** Write it yourself, replacing both `<...>` values:
```powershell
New-Item -ItemType Directory -Force "$HOME/.tailscale-remotemcp" | Out-Null
@'
{
  "desktop": { "hostname": "<provider-hostname>", "dnsName": "<provider-dns>" },
  "proxy": { "port": 8096, "taskName": "tailscale-remotemcp proxy" },
  "servers": {
    "narwhallice": {
      "hostMode": "stdio-proxy",
      "path": "/servers/narwhallice/mcp",
      "clientName": "narwhallice-remote",
      "readOnlyCheckTool": "get_seat_status",
      "outputs": {
        "method": "serve-dir",
        "desktopDir": "",
        "fetchBase": "https://<provider-dns>/narwhallice-out",
        "itemLayout": "<songId>/audio.wav",
        "laptopDir": "~/Downloads/narwhallice-remote"
      },
      "lastVerified": "",
      "tools": []
    }
  }
}
'@ | Set-Content "$HOME/.tailscale-remotemcp/registry.json" -Encoding utf8
```
> 🎵 For another server, replace the key, path, client name, status tool and output values with the contract values.

---

## C4. Wait for the provider

The provider may still be being set up. This waits until it answers, checking every 30 seconds for up to 30 minutes. It doesn't need anyone to say "it's ready".

**Route A: PowerShell.** Replace `<provider-dns>`:
```powershell
$url = "https://<provider-dns>/status"
$deadline = (Get-Date).AddMinutes(30)
do {
  try { $code = (Invoke-WebRequest $url -TimeoutSec 15 -SkipHttpErrorCheck).StatusCode } catch { $code = 0 }
  if ($code -eq 200) { 'Provider ready.'; break }
  if ($code -eq 421) { throw "421 from provider: its launcher's --allowed-host doesn't match <provider-dns>. Fix on the provider: PROVIDER-INSTALLATION.md P4." }
  "$(Get-Date -Format t) not ready yet ($code), checking again in 30s..."
  Start-Sleep 30
} while ((Get-Date) -lt $deadline)
if ($code -ne 200) { "Gave up after 30 minutes. Check the provider is set up to PROVIDER-INSTALLATION.md P9." }
```
- **`0`** (no answer) is normal while the provider isn't set up yet, or isn't running `tailscale serve` (P7).
- **`421`** stops the wait straight away, because the provider must fix it.
- The very first HTTPS request can be slow while the provider's certificate is issued.

**Route B: Agent prompt**
```
Wait for the provider to be ready: request https://<provider-dns>/status every 30 seconds for up to 30 minutes. Stop and tell me as soon as it returns 200. If it returns 421, stop immediately and tell me the provider's launcher needs --allowed-host <provider-dns> (PROVIDER-INSTALLATION.md P4). No answer means the provider isn't ready yet; keep waiting. Report progress every 5 minutes.
```

---

## C5. Test the server and register it

**Route A: PowerShell**
```powershell
claude mcp add --transport http --scope user narwhallice-remote "https://<provider-dns>/servers/narwhallice/mcp"
claude mcp list
```
**Expected:** `narwhallice-remote: https://<provider-dns>/servers/narwhallice/mcp (HTTP) - ✔ Connected`
> 🎵 Replace both `narwhallice`s with the contract's server and registration names. The `-remote` suffix keeps it separate from any local copy of the same server.

**Route B: Agent prompt**
```
Use the tailscale-remotemcp skill. Run the Step 2 probe against narwhallice, including the read-only call to its readOnlyCheckTool, and show me the tool list and the status result. If it works, record the tools and today's date in the registry, register it in Claude Code as narwhallice-remote at user scope, and show me `claude mcp list`. If the probe fails, use the troubleshooting table in CONSUMER-INSTALLATION.md before changing anything.
```

**Then exit Claude Code and start a new session.** Remote tools only load in sessions started after registration.

---

## C6. First real call

The output folder may not be shared yet, if the provider hasn't finished P8. Downloads return 404 until it has. This step waits for that too.

**Route A: in Claude Code.** In the new session, type `/mcp` and check that `narwhallice-remote` is connected and its tools are listed. Then ask: *"Use narwhallice-remote to check the seat status."* To download a result yourself, once you know a song ID:
```powershell
New-Item -ItemType Directory -Force "$HOME\Downloads\narwhallice-remote\<songId>" | Out-Null
Invoke-WebRequest "https://<provider-dns>/narwhallice-out/<songId>/audio.wav" -OutFile "$HOME\Downloads\narwhallice-remote\<songId>\audio.wav"
```

**Route B: Agent prompt** (in the new session)
```
Use the tailscale-remotemcp skill. Run preflight, then:
1. Call narwhallice-remote get_seat_status (read-only) to confirm the server's token is working.
2. Generate one short test track with generate_song, then wait_for_song.
3. Call get_song and show me the audioPath. Set outputs.desktopDir in the registry to that path with the trailing \<songId>\audio.wav removed.
4. Download <fetchBase>/<songId>/audio.wav into ~/Downloads/narwhallice-remote/<songId>/. If it returns 404, the provider hasn't shared its output folder yet (PROVIDER-INSTALLATION.md P8): retry every 30 seconds for up to 15 minutes, then tell me.
5. Check it's a valid audio file and give me the local path.
```
> 🎵 For another server, use its status tool, a small "create something" tool, and the tool that reports where the result was saved.

✅ **The consumer is done** once the downloaded file opens here. For day-to-day use by agents, see [AGENTS-GUIDE.md](AGENTS-GUIDE.md).

---

## Adding another server

Once the provider has added it and updated the shared contract:
1. Add its entry to the registry (C3).
2. Register it (C5), then start a new session.
3. Make a first call (C6).

---

## Troubleshooting

Many problems seen here are fixed on the provider. The **Fix on** column says where.

| Symptom | Cause | Fix on | Fix |
|---|---|---|---|
| Provider shows offline | Asleep, signed out, or Tailscale stopped | 🖥️ provider | Wake it and sign in; see PROVIDER-INSTALLATION.md P10 |
| `tailscale ping` says `via DERP` | No direct path (common on mobile networks) | none | Works, just slower for downloads |
| C4 never gets an answer | Provider not set up yet, or P7 not run | 🖥️ provider | PROVIDER-INSTALLATION.md P6, P7, P9 |
| **421 "Invalid Host header"** | Provider's `--allowed-host` missing or wrong | 🖥️ provider | PROVIDER-INSTALLATION.md P4, then restart its proxy |
| Connection refused / 502 | Provider's proxy not running | 🖥️ provider | PROVIDER-INSTALLATION.md P6 |
| 404 on the MCP URL | Server name differs between the guides | both | Make the registry, C5 and the provider's servers file match the contract |
| Tools listed, but calls fail with auth errors | Provider's launcher isn't loading the secret | 🖥️ provider | PROVIDER-INSTALLATION.md P4 |
| Remote tools missing in Claude Code | Session started before registering | 💻 consumer | Start a new session |
| Calls time out during long jobs | Client timeout shorter than the job | 💻 consumer | Use submit-then-wait tools, or raise `MCP_TOOL_TIMEOUT` |
| Download returns 404 | Output folder not shared yet, or wrong path | 🖥️ provider or 💻 consumer | PROVIDER-INSTALLATION.md P8; check the URL follows the output layout |

When you need the provider side to fix something, pass on the **exact error**, the **URL** you called, and the **step number** from this table. Never pass on anything that looks like a token.

---

## Uninstalling

```powershell
claude mcp remove narwhallice-remote --scope user
Remove-Item -Recurse "$HOME/.tailscale-remotemcp"
Remove-Item -Recurse "$HOME/.claude/skills/tailscale-remotemcp"
```
Downloaded files in `~/Downloads/narwhallice-remote` are left alone; delete them yourself if you want.

---

## All-in-one agent prompt

Paste this into Claude Code **on the consumer** once the skill is installed (C1) and you've started a new session. It does C2–C5, waiting for the provider where needed, and stops whenever it needs you.

```
Set up this machine as a tailscale-remotemcp consumer, following CONSUMER-INSTALLATION.md (skill version 2.0.0). Use pwsh 7.3+ and the tailscale-remotemcp skill.

C2. Show me `tailscale status` and wait for me to say which machine is the GPU provider. Get its MagicDNS name and tell me if the link is direct or via DERP.
C3. Create ~/.tailscale-remotemcp/registry.json with that provider, run Step 0 preflight, and add the narwhallice entry: hostMode stdio-proxy, path /servers/narwhallice/mcp, clientName narwhallice-remote, readOnlyCheckTool get_seat_status, outputs method serve-dir, fetchBase https://<dns>/narwhallice-out, itemLayout <songId>/audio.wav, laptopDir ~/Downloads/narwhallice-remote.
C4. Request https://<dns>/status every 30 seconds for up to 30 minutes until it returns 200, reporting every 5 minutes. On 421, stop and tell me the provider needs --allowed-host <dns> (PROVIDER-INSTALLATION.md P4).
C5. Run the Step 2 probe, including the read-only status call. If it works, record the tools and date in the registry, register narwhallice-remote at user scope, and show `claude mcp list`.

Then tell me to start a new session and paste the C6 prompt from CONSUMER-INSTALLATION.md.

Rules: never ask for or print tokens or secrets; never change anything on the provider (give me the provider-side step instead); never use tailscale funnel; if something fails, use the troubleshooting table in CONSUMER-INSTALLATION.md before changing anything.
```
> 🎵 Replace `narwhallice`, `narwhallice-remote`, `/servers/narwhallice/mcp`, `/narwhallice-out`, `get_seat_status` and the output layout with your contract values.

---

## What has and hasn't been tested

**Tested:** a Windows consumer running Claude Code with Route B prompts (preflight, probe, registration, a tool call, generation, and a verified file download) against a Windows provider running Narwhallice 0.1.6.

**Not yet tested:** Route A on the consumer, the C4 wait loop, the all-in-one prompt, macOS, Linux or ChromeOS consumers, and the uninstall steps.
