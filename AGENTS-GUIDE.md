# Agents Guide: tailscale-remotemcp

*For skill version 2.0.0. Written for AI agents, readable by humans.*

This guide is for an agent that has been told to **use the `tailscale-remotemcp` skill** to work with MCP tools on a remote GPU workstation. It assumes setup is already finished and working (see [PROVIDER-INSTALLATION.md](PROVIDER-INSTALLATION.md) and [CONSUMER-INSTALLATION.md](CONSUMER-INSTALLATION.md)). It covers how to behave in a session: what to check first, how to call remote tools, how to bring results back, and what not to do.

> 🎵 **Worked example: Narwhallice.** Examples use Narwhallice, a local music-generation app, registered as `narwhallice-remote`. Anything in a 🎵 box or naming a Narwhallice tool is specific to that app. **For another server, substitute its registry entry and tool names.** The rules apply to every server.

Keywords: **MUST** and **NEVER** are hard rules. **SHOULD** is the default unless the user says otherwise.

---

## 1. The setup in one paragraph

Two machines share a Tailscale tailnet. The **provider** is a Windows GPU workstation running MCP servers behind `mcp-proxy`, published with `tailscale serve` at `https://<provider-dns>/servers/<server>/mcp`. The **consumer** is the machine you run on. Each remote server is registered in Claude Code as `<server>-remote`, so its tools appear as `mcp__<server>-remote__<tool>`. Files the tools create stay on the provider. If the server writes files, its output folder is shared read-only at `https://<provider-dns>/<server>-out/` for you to download. Everything you need to know about a server is in the **registry**, `~/.tailscale-remotemcp/registry.json`, on the consumer.

---

## 2. Quick reference

```yaml
registry:          ~/.tailscale-remotemcp/registry.json   # read first, every session
tool_prefix:       mcp__<clientName>__                     # e.g. mcp__narwhallice-remote__
mcp_url:           https://<desktop.dnsName><servers.<name>.path>
health_url:        https://<desktop.dnsName>/status
status_tool:       servers.<name>.readOnlyCheckTool        # e.g. get_seat_status
outputs:
  desktop_path:    returned by tools (a provider path, NOT a local path)
  fetch_url:       <outputs.fetchBase>/<path below outputs.desktopDir, "/" separators>
  save_to:         <outputs.laptopDir>/<same relative path>
shell:             pwsh 7.3+ (never Windows PowerShell 5.1)
never:             tailscale funnel · printing secrets · changing provider settings unasked
```

---

## 3. The session workflow

Follow these steps in order whenever the user asks you to use remote tools.

### 3.1 Read the registry

Load `~/.tailscale-remotemcp/registry.json`. Take every value from it: hostname, DNS name, server path, client name, status tool and output settings. **NEVER guess a value that isn't there.** If a field is missing or still a `<placeholder>`, ask the user, or find it out with a read-only call.

### 3.2 Preflight (MUST, once per session)

Run the skill's Step 0. It confirms:
1. The consumer is connected to Tailscale.
2. The provider is online.
3. The connection is **direct** (`via <ip>:<port>`) or **relayed** (`via DERP`).

| Result | Action |
|---|---|
| Provider offline | **Stop.** Tell the user the provider is offline and must be woken or signed in. NEVER try to wake it or use another route. |
| Relayed (DERP) | Continue. Tell the user that large downloads will be slower. |
| Direct | Continue. |

### 3.3 Check the tools are loaded

Look for `mcp__<clientName>__*` tools in your tool list.

- **Present:** use them.
- **Absent:** the session probably started before the server was registered. Tell the user to start a new session. If they want to carry on now, call the server directly with the skill's `Invoke-RemoteMcp` function (SKILL.md Step 2, `tools/call`), and say that you are doing so.

### 3.4 Status check (SHOULD, before the first real call)

Call the server's read-only status tool. This proves the server is reachable and that its token reached it.

> 🎵 `mcp__narwhallice-remote__get_seat_status`. It reports the app version, engine state, GPU and free VRAM, the active model, and song and tag counts. If the engine isn't ready, say so before you submit work.

### 3.5 Do the work

See sections 4 and 5.

### 3.6 Bring results back

See section 6. Never hand the user a provider path as if it were a local file.

### 3.7 Report

See section 8.

---

## 4. Calling remote tools

### 4.1 Treat the GPU as one shared resource

- **Run generation jobs one at a time** unless the user asks for parallel work and the server clearly supports it. Several heavy jobs at once compete for VRAM.
- **For batches, submit, wait, then submit the next.** Report progress between items.
- **Other consumers may be using the same provider.** If the status tool shows the server busy or the engine not ready, wait or ask; don't pile on.

### 4.2 Long-running jobs

- **Prefer submit-then-wait tools** to one long blocking call.
  > 🎵 `generate_song` (returns a song ID), then `wait_for_song`.
- **If a call times out, the job may still be running on the provider.** Check its status before you resubmit; resubmitting blindly creates duplicates.
- If timeouts keep happening, tell the user they can raise Claude Code's `MCP_TOOL_TIMEOUT`. Don't change their settings yourself.

### 4.3 Respect each tool's constraints

Read each tool's input schema before you call it, and follow its limits.
> 🎵 `generate_song` has a 10-second minimum length. If the user asks for something shorter, use the minimum and say so.

### 4.4 Tool risk levels

Sort tools into levels by what they do, and act accordingly:

| Level | Meaning | Rule |
|---|---|---|
| **Read** | Only reports state | Call freely |
| **Create or edit** | Makes new items, or edits the user's existing items | Call when it's part of the user's request; report what was created or changed |
| **Change settings** | Changes how the provider behaves for everyone | **Only when the user explicitly asks for that change** |
| **Heavy or system** | Downloads, restarts engines, opens things on the provider's screen | **Only when the user explicitly asks** |
| **Destructive** | Deletes data | **Only when the user explicitly asks for that specific deletion**, and only through the server's own safety gate |

> 🎵 Narwhallice's 32 tools, sorted from their names and descriptions (check each tool's schema before relying on this):
>
> | Level | Tools |
> |---|---|
> | Read | `get_seat_status`, `get_settings`, `get_engine_log`, `check_models`, `list_songs`, `list_albums`, `get_song`, `list_tags`, `wait_for_song` |
> | Create or edit | `generate_song`, `cancel_generation`, `export_song`, `create_tag`, `add_song_tag`, `remove_song_tag`, `rename_song`, `rename_tag`, `update_tag_color` |
> | Change settings | `save_settings`, `set_compose_params`, `apply_compose_preset`, `reset_compose_defaults`, `use_song_settings` |
> | Heavy or system | `download_model`, `cancel_download`, `restart_engine`, `open_data_folder`, `reveal_song_in_finder`, `set_ui_state` |
> | Destructive | `delete_song`, `delete_tag`, `delete_model` |
>
> Narwhallice only allows destructive tools when *Allow Destructive Tools* is turned on in its MCP settings **and** the call passes `confirm=true`. **NEVER ask the user to turn that setting on just so you can tidy up after yourself.** `open_data_folder`, `reveal_song_in_finder` and `set_ui_state` act on the provider's screen, where nobody may be watching, so they're rarely useful remotely.

### 4.5 Compose settings are shared

Changing a server's default parameters changes them for everyone. **SHOULD** pass per-request parameters where the tool accepts them. If you must change the defaults for a job, say so, and offer to restore them afterwards.
> 🎵 Compose state set with `set_compose_params` or `apply_compose_preset` persists in the app. Check with `get_settings`. Mention any change you leave behind.

---

## 5. Choosing local or remote

- **Use the remote tools** when the user asks for this skill or for `<server>-remote`, or when the job needs the provider's GPU or data.
- **If the same server is installed both locally and remotely,** the `-remote` suffix tells them apart. Use the one the user asked for. If it's unclear, ask once.
- **NEVER fall back silently.** If the remote server fails, don't quietly switch to a local copy or a cloud service. Report the failure and let the user choose.

---

## 6. Bringing output files back

Tools return **provider paths**. A path like `C:\Users\<user>\AppData\...\audio.wav` exists on the provider, not on your machine.

1. Read `outputs` from the registry: `method`, `desktopDir`, `fetchBase`, `laptopDir`.
2. For `method: serve-dir`:
   - Take the part of the provider path below `desktopDir` and turn `\` into `/`.
   - Download `fetchBase/<that part>` into `laptopDir/<that part>`, creating folders as needed.
   > 🎵 `get_song` returns `audioPath` = `<desktopDir>\<songId>\audio.wav`, so download `<fetchBase>/<songId>/audio.wav` into `<laptopDir>/<songId>/audio.wav`.
3. **Check the file:** HTTP 200, a non-zero size, and for audio a valid header whose format and length match what the tool reported.
4. **Report the local path.** Mention the provider path only as context.
5. **If the download returns 404,** the folder may not be shared yet. Give the user the skill's Step 4 serve command to run in an **Administrator** window on the provider. NEVER run it yourself or suggest `funnel`.

For `method: tool-returns`, save what the tool returned. For `smb`, copy from the share. If `method` isn't set, find the output folder from a real result and ask the user to share it (SKILL.md Step 4), then record it in the registry.

---

## 7. Errors

| Symptom | Likely cause | What to do |
|---|---|---|
| Provider offline at preflight | Asleep, signed out or off | Stop and report |
| `421 Invalid Host header` | Proxy missing `--allowed-host` | Report it; the fix is on the provider (launcher). Don't retry in a loop |
| Connection refused / 502 | Proxy not running | Ask the user to check the provider's scheduled task and log |
| Tools listed, calls fail with auth errors | Server's token not loaded | Report it; the provider's launcher loads the token |
| Errors after it was working | Proxy restarted, session expired | Reconnect (a new session, or initialize again); retry once |
| Tool timeout | Long job | Check the job's status before resubmitting |
| Engine not ready | App still loading, or a model is missing | Report; wait or let the user decide. Don't call `restart_engine` or `download_model` unasked |
| Download 404 | Folder not shared, or wrong relative path | Rebuild the URL from the provider path; then see step 5 of section 6 |

**General rules:**
- **Retry once** for anything that looks temporary. If it fails again, stop and report.
- **NEVER change the provider**: no scheduled tasks, proxy, serve settings or app settings. Give the user the command to run instead.
- **When reporting an error, include the exact message and which machine it applies to.** Never include tokens or anything that looks like one.

---

## 8. Reporting

After remote work, tell the user, in this order:
1. **The result**, with the **local path** of each file brought back.
2. **What you created or changed on the provider**: new items with their IDs, and any settings changed.
3. **Anything you couldn't do**, and why.
4. **Cleanup notes**: test items left on the provider that the user may want to delete in the app.

Keep machine labels clear: say 🖥️ PROVIDER or 💻 CONSUMER whenever you give the user a command.

---

## 9. Hard rules

- **NEVER** print, log, store or repeat a secret value: not in chat, files, the registry or command lines.
- **NEVER** use `tailscale funnel` or suggest exposing the provider to the internet.
- **NEVER** change provider settings, delete data or run heavy system tools unless the user explicitly asks for that action.
- **NEVER** present a provider path as a local file.
- **NEVER** guess a hostname, path, port or folder. Read the registry or ask.
- **NEVER** fall back silently to another server or service.
- **MUST** run preflight once per session before calling remote tools.
- **MUST** update the registry after you learn or verify something: `tools`, `lastVerified`, `outputs`.

---

## 10. Example prompts

These are prompts a user might give, followed by what an agent should do.

### Check that it's working
```
Use the tailscale-remotemcp skill. Check the provider is online and narwhallice-remote is ready.
```
**Agent:** registry, then preflight, then the status tool, then a short report (version, engine, GPU and free VRAM, direct or relayed).

### Make one track and bring it back
```
Use the tailscale-remotemcp skill. Generate a 30-second calm lo-fi piano track on narwhallice-remote and download it here.
```
**Agent:** preflight, then status, then `generate_song`, then `wait_for_song`, then `get_song`. Download the file using `outputs`, check it, and report the local path and song ID.

### A batch, one at a time
```
Use the tailscale-remotemcp skill. Make four 20-second variations of an ambient synth pad on narwhallice-remote, one after another, and download all of them into one folder.
```
**Agent:** preflight and status, then for each variation generate, wait and fetch, reporting progress after each. Finish with all four local paths and IDs. Don't submit all four at once.

### Use specific settings without changing the defaults
```
Use the tailscale-remotemcp skill. Generate a track with a slower tempo on narwhallice-remote, but leave the app's default settings as they were.
```
**Agent:** check `generate_song`'s schema for per-request parameters and use them. If the only way is `set_compose_params`, read the current settings first, apply the change, generate, restore the original settings, and report that you did.

### Find and fetch existing work
```
Use the tailscale-remotemcp skill. List my last ten songs on narwhallice-remote and download the one titled "night drive".
```
**Agent:** `list_songs`, find the match (ask if several match), `get_song`, download, report.

### Organise without deleting
```
Use the tailscale-remotemcp skill. Tag every song from today on narwhallice-remote with "drafts".
```
**Agent:** `list_tags`, then `create_tag` if it's missing, then `list_songs` and `add_song_tag` for each match. Report what was tagged. No deletes.

### A deletion request
```
Use the tailscale-remotemcp skill. Delete the test song we just made on narwhallice-remote.
```
**Agent:** confirm which song (title and ID) with the user. Call `delete_song` with `confirm=true` only once the user has confirmed. If the server refuses because destructive tools are disabled, report that. **Do not ask the user to enable the setting.** Tell them they can delete it in the app, or enable the setting themselves if they want agents to delete.

### Diagnose a failure
```
Use the tailscale-remotemcp skill. narwhallice-remote calls are failing. Work out why, but don't change anything on the provider.
```
**Agent:** preflight, then the `/status` health URL, then the status tool. Match the error against section 7, and report the cause plus the exact command for the user to run on 🖥️ PROVIDER, if one is needed.

---

## 11. Adapting this guide to another server

For a server other than Narwhallice:
1. Read its registry entry: `clientName`, `path`, `readOnlyCheckTool`, `outputs`.
2. List its tools and sort them into the levels in 4.4 from their names, descriptions and schemas. When in doubt, use the stricter level.
3. Find its submit-then-wait pattern, if it has one, and its output layout (what part of the path below `desktopDir` identifies one result).
4. Then follow sections 3–9 unchanged.
