---
title: AI agent integration
description: AI Agent IPC and LSP Proxy MCP via the built-in MCP server.
sidebar:
  order: 7
---

Calyx ships with an MCP server that integrates with CLI AI agents (Claude Code, Codex CLI, OpenCode, Hermes, Grok, pi, MomongaCode).
It exposes peer-to-peer messaging between agents across tabs/panes, LSP-backed symbol lookup tools, cockpit tools for driving Calyx itself, a terminal command log, and a report of Claude Code's token usage.
Which of these tools an agent sees is set by [MCP tool groups](#mcp-tool-groups).
The same server also republishes the MCP servers you add in Settings and hosts their views; that part is described on [MCP Apps](/usage/mcp-apps/).

## AI Agent IPC

Agents running in different tabs or panes can exchange messages with each other.

### Enable

1. Open Settings (`Cmd+,`), select the **Agents** pane, and turn on **Enable AI Agent IPC** in the **AI Agent IPC** section at the top.
2. Start agents (Claude Code / Codex / OpenCode / Hermes / Grok / pi / MomongaCode) in two or more terminal panes.
3. Each instance registers itself as a peer and can send/receive messages.

Turning the switch on starts the MCP server and writes config files based on which agents are installed.

| Agent | Config file |
|---|---|
| Claude Code | `~/.claude.json` |
| Codex CLI | `~/.codex/config.toml` |
| OpenCode | `~/.config/opencode/opencode.json`, `AGENTS.md` |
| Hermes | `~/.hermes/config.yaml` |
| Grok | `~/.grok/config.toml`, `~/.grok/hooks/calyx.json` |
| pi | `~/.pi/agent/extensions/calyx.ts` |
| MomongaCode | `~/.momonga/mcp/calyx.json`, `~/.momonga/hooks/calyx.json` |
| Google Antigravity | `~/.gemini/config/hooks.json` (hooks only) |

Each agent except Google Antigravity gets two entries: `calyx-ipc` for the tools on this page, and `calyx-mcp` for the servers configured in the **MCP Apps** pane (see [MCP Apps](/usage/mcp-apps/)).
Restart any already-running agent instances so they pick up the new MCP server.

After you flip the switch, a status line under it reports the result: `Running on port <port> · all agents configured`, or `Running on port <port> · <n> of <total> configured` (`Running on port <port> · no agents configured` when none succeeded) followed by one line per config or hook that failed (`✗`) or was skipped because its agent is not installed (`–`).
If the server cannot start, the line reads `Could not start:` with the reason, and the Agents sidebar shows the same failure.

If you install another supported agent later, click **Refresh** below the switch.
It writes that agent's config and hooks against the server that is already running, so agents already connected keep working.

pi has no MCP client configuration of its own, so Calyx reaches it through a TypeScript extension that pi loads on startup.
That single file carries the whole integration: the sidebar row, the approval gate, a `calyx` tool that dispatches to the MCP tools below (call it with `{"tool": "list"}` to enumerate them), and a `calyx_mcp` tool that does the same for MCP Apps servers.
A pi started outside Calyx, or inside a herdr pane, registers only `calyx_mcp`.

MomongaCode gets two files of its own, and Calyx owns both entirely.
`~/.momonga/hooks/calyx.json` holds the sidebar row, the approval gate, and the wake hook.
`~/.momonga/mcp/calyx.json` holds the `calyx-ipc` and `calyx-mcp` entries; the token is never written to it, because MomongaCode gets it from the `calyx-mcp-headers` helper described [below](#how-agents-get-the-token).
MomongaCode reads a rewritten MCP file from its next run on.

Google Antigravity (`agy`) has no MCP configuration wired by Calyx either.
When `~/.gemini/antigravity-cli` exists, Calyx adds only a `calyx-agent-monitor` entry to `~/.gemini/config/hooks.json` (creating the file if absent and leaving any other entries untouched).
These synchronous hooks (`SessionStart`, `PreInvocation`, `PostInvocation`, `PostToolUse`, and `Stop`) drive the Agents sidebar row, the Mission Map card, and persistent-session conversation resume (`agy --resume`).
Calyx deliberately skips Antigravity's `PreToolUse` hook because its `decision` field has no neutral passthrough, so Google Antigravity gets no approval routing and no current-tool or file-conflict lines on Mission Map.
Its hooks carry no subagent identity either, so subagent rows are not available.

### At launch and after updating Calyx

Calyx remembers the switch.
While it is on, every launch starts the server and rewrites the config entries and hooks above, so an update that changes what belongs in them needs no step from you.
Calyx reuses the previous run's port and token when it can, so an agent in a persistent session that outlives a Calyx restart keeps connecting.
A new token is issued only when another process holds the previous port at restart.
The **Agents** pane then says that the token was renewed: agent sessions started before that launch keep the old port and must be restarted, while new sessions need no change.

Calyx 0.41.0 and earlier did not remember the setting, so after updating from one of them the switch starts off.
If you used AI Agent IPC before, turn it on once in Settings.

Rewriting at launch leaves config you maintain yourself intact.
Calyx edits only its own entry and keeps the rest of each file byte for byte, including key order, indentation, and line endings.
The Codex hooks block in `~/.codex/config.toml` and the Calyx block in `~/.hermes/config.yaml` are rewritten where they already sit, and anything inside one of them that Calyx does not own is moved out to just above the block instead of being replaced.
A file is not written at all when nothing needs to change.

### How agents get the token

Calyx writes the server's port and bearer token to `~/Library/Application Support/Calyx/agent-endpoint.json`, readable by your user only, together with the process ID and start time of the Calyx that wrote it.
The hook scripts, the shell integration, the OpenCode plugin, and the pi extension read this file each time and send the token only when that Calyx is still running.
A Calyx whose IPC listener has died removes the file.

Claude Code, Codex, and MomongaCode do not keep the token in their config files.
Their entries name a helper script, `calyx-mcp-headers` (the `headersHelper` key in Claude Code's entry, `http_headers_helper` in Codex's), which reads the endpoint file and prints the token only while the Calyx that wrote it is running.
The entry passes the helper the port it was written for, and the helper compares it with the running port, so a session still on an old port never receives a new token.
Grok 1.0.52 or later reads the token on every request from `calyx-bearer-token-<port>` (the `bearer_token_file` key), a file next to the endpoint file that holds only the token.
It is readable by your user only and is removed together with the endpoint file.
The port is part of its name, and Calyx deletes the token files of other ports.
Older Grok, OpenCode, and Hermes still carry the token in their config files.

MomongaCode runs its hooks and its headers helper in a sandbox where the check that the writing Calyx is still alive cannot run.
For MomongaCode they instead ask `GET /liveness` with a fresh nonce and no token, and send the token only when the answer is signed with the per-start key from the endpoint file.
When that check fails, the headers helper exits with code 1, so MomongaCode sends nothing to that port and reports that the headers helper of `calyx-ipc` (or `calyx-mcp`) exited with code 1.
Seeing that message means the check failed, for example because Calyx is not running.

The approval hook (`calyx-approval-hook`) and the wake hook act only on answers that the running Calyx has signed with a key it creates at each start and shares through the endpoint file, so another process listening on the port cannot approve a tool call or wake a pane.
The approval hook sends a fresh nonce with each request and prints only an answer whose signature verifies.
Anything else makes it print nothing, so the agent's own permission prompt takes over.
Requests that carry no nonce, such as pi's, get unsigned answers.

### Available MCP tools

- `register_peer`
- `list_peers`
- `send_message`
- `broadcast`
- `receive_messages` — deletes each returned message from the inbox, so any message is delivered exactly once
- `get_peer_status`

See the [demo video](https://www.youtube.com/watch?v=Xty0ad9gGcM).

### Waking Claude Code and MomongaCode on messages

**Wake Claude Code and MomongaCode on IPC messages**, under **AI Agent IPC** in the **Agents** pane of Settings, is off by default.
With it on, a message that arrives for a Claude Code or MomongaCode pane idle at its prompt wakes that pane, and the agent starts a turn (Claude Code) or a run (MomongaCode) on its own.
It applies to Claude Code and MomongaCode only and needs a version of the agent that supports `asyncRewake` hooks.
No other setup is needed: the wake hook is installed with Calyx's other hooks for that agent while AI Agent IPC is on, and the pane is bound to its peer when the agent connects to `calyx-ipc` from it or calls `register_peer`.
The hook is `calyx-ipc-wake-hook`.
Claude Code runs it on `Stop` and `SessionStart` in `~/.claude/settings.json`, and MomongaCode on `SessionStart`, `Stop`, `StopFailure`, and `StopCancelled` in `~/.momonga/hooks/calyx.json`.

The wake hands the agent a short note saying how many messages are waiting and which peer id to read them with.
The agent reads them itself with `receive_messages`; Calyx never reads a message for it, and the note contains nothing written by another agent.
A message wakes a pane at most once.

A pane can be woken only while its wake hook is waiting, and each wait lasts about 10 minutes.
The two agents start a wait at different moments:

- Claude Code starts a wait when a turn ends or a session starts (including a resumed, cleared, or compacted one).
  A turn interrupted with Esc starts no new wait, though a wait left from the previous turn can still wake the pane.
  A wake that arrives during a turn is absorbed into that turn after the running tool finishes.
- MomongaCode starts a wait whenever a run ends, whether it completed, failed, or was cancelled, and when a session is opened, resumed, or cleared.
  A wake that arrives while a run is working starts one more run after that run ends, so the agent may run once more even if it already read the message during the run.

So a pane is not woken:

- about 10 minutes after its last wait began, that is, after its last completed turn or run, or its last session start
- after Calyx or its IPC server restarted, until the next wait begins
- right after the switch was turned on, until the next wait begins
- after a persistent session was reattached to another pane
- while a second `claude` or `momonga` started inside the same pane has taken the hook over (the wake goes to that one)

Turning the switch off stops waking at once.
As before, `send_message` to an expired peer fails; a peer expires only when 10 minutes have passed since its last IPC call and it is neither the sender nor the recipient of an undelivered message.

### Disable

Turn off **Enable AI Agent IPC** in the **Agents** pane of Settings.
Calyx stops the server and removes its own entries and hooks.
For Google Antigravity, Calyx removes only its `calyx-agent-monitor` entry from `~/.gemini/config/hooks.json` and leaves any other entries intact.
Files that belong to Calyx alone (`~/.grok/hooks/calyx.json`, `~/.pi/agent/extensions/calyx.ts`, and the two MomongaCode files `~/.momonga/hooks/calyx.json` and `~/.momonga/mcp/calyx.json`) are deleted.
A shared file that ends up empty stays on disk as an empty file, and a file that did not exist is never created.
The hook and helper scripts under `~/Library/Application Support/Calyx/bin/` stay in place.

## Agents Sidebar

The sidebar includes an **Agents** tab that shows every connected AI agent in the current window along with its live status.

Each agent row is named after the pane it runs in, on three lines:

1. The pane's title.
2. Its working directory, shown as the last path component.
3. The agent, for example "Claude Code" or "Grok".

Anything Calyx cannot resolve reads `N/A`.
Rows are named after the pane rather than the repository so that several agents working in one checkout stay distinguishable.

Alongside the name, a row shows:

- A state dot: red (waiting on the user), yellow (working), green (idle), blue (done).
- An unread message badge, if the agent has queued output the user has not yet seen.
- A last-seen timestamp.

Click a row to focus the pane running that agent.

The view supports Claude Code, Codex CLI, OpenCode, Hermes, Grok, pi, MomongaCode, and Google Antigravity. Once **Enable AI Agent IPC** is on and you start an agent in a pane, that agent appears in the sidebar automatically.
Google Antigravity rows show working (yellow), idle (green), and done (blue) states, not waiting-on-user (red).
While the switch is off, the sidebar reads **AI Agent IPC is disabled** and points to Settings → Agents.

To see every pane of the window at once, along with the messages agents send each other, open [Mission Map](/usage/mission-map/).

### Subagent rows

An agent that runs subagents shows them as child rows under its own.
A pane row with children gains a count badge at its right edge and a disclosure chevron next to it.
A pane whose agent reports no subagents looks exactly as it did before.

Children start collapsed.
Click the chevron to expand them.
The chevron is a separate target from the row body, so expanding never moves focus to the pane.
The expansion is remembered only while the sidebar stays open, and resets when you hide it or relaunch Calyx.

Each child row is indented under its parent and carries a state dot in the same four colors, the subagent's type, the tool it is currently running, and how long ago it last reported.
A CLI that reports only a subagent's lifecycle leaves the type and tool lines out rather than filling them with placeholders, so those rows are a dot and a timestamp.
Clicking a child focuses the parent's pane, because a subagent has no pane of its own.

The tool line names the tool and what that call is working on, as `Bash: git status --short`.
Calyx reads the arguments the CLI reported: the command for a shell tool, the path for a read or a write, the URL for a fetch, and everything else as `key: value` pairs.
A run of whitespace collapses to a single space, so a heredoc still reads on one line, and a long line is cut at 500 characters.
Narrow the sidebar and the line is trimmed from its end, keeping the tool name and the start of the command in view, while the elapsed time on the right keeps its width.
Hover the row to read the whole line in a tooltip.
A tool with nothing to summarize shows its name alone.

| Agent | Subagent rows | Current tool |
|---|---|---|
| Claude Code | yes | yes |
| Grok | yes | yes |
| Codex | yes | no |
| OpenCode | yes | no |
| MomongaCode | yes | yes |
| Hermes, pi, Google Antigravity, herdr panes | no | no |

A child row exists only while its CLI reports the subagent.
It disappears when that subagent stops, when the parent session ends, and when the pane closes.
Calyx keeps no history of its own, so nothing lingers once the CLI stops reporting it.

An agent CLI reads its hook configuration once, at session start.
Subagent rows therefore appear in sessions you start after Calyx has installed the hooks, not in one that was already running.

### MomongaCode clients

One MomongaCode pane can hold several MomongaCode clients at once: after `/clear` or `/resume`, when a TUI suspended with Ctrl-Z sits beside a new one, or after MomongaCode restarts itself for an update.
Calyx keeps a record for each client and shows the newest client that is still open, so the row turns blue (done) only once every client in the pane has ended.
When every client has ended, the row shows the client whose latest event is the most recent by the `event_id` that MomongaCode attaches to every hook, whatever order Calyx receives the events in.
A client whose process is gone is ended within a minute, even if it never reported its end.
Calyx tells a client from a later process that reuses its pid by comparing the start time MomongaCode reports with the one macOS records.
This needs MomongaCode 0.5.0 or later, which sends `client_id` and `event_id`.

### When a row settles

A row turns blue (done) when the agent's session ends.
Most supported CLIs report their own session end.
For the ones that do not, and for an agent that was killed or crashed, Calyx settles the row when the pane's shell returns to its prompt.

That fallback has two routes.
Ghostty's own end-of-command report covers every shell, including bash, elvish, and nushell, and needs no setup.
Calyx's shell integration covers zsh and fish while **Track shell commands** is on, and additionally expires any approval requests still pending for that pane, so an approval request never outlives the process that raised it.

A command you suspend with Ctrl-Z does not settle the row.

### herdr-hosted agents

Agents running inside herdr's own panes show up here too, labeled "via herdr" in the subtitle.
They need none of the setup native rows do: no **Enable AI Agent IPC** switch, no config file to write. Calyx reads them straight from herdr's own status stream, so they appear automatically whenever herdr is installed and running.

Calyx watches for herdr rather than asking on a timer, so the order you start things in does not matter.
Start herdr while Calyx is already running and the rows fill in on their own, even with Calyx frontmost and the sidebar already open.
Install herdr, or put it on `PATH`, after Calyx launched and it is picked up without a relaunch.
A herdr server that restarts at the same socket path is recognized as a new session and reconnected to.

Calyx retries the connection a few times over the first seconds after herdr's socket appears, because the file existing does not prove the server is listening yet.
A server slower than that to start listening stays unreported until something else changes in its directory.

A herdr row you have already opened as a Calyx tab is clickable like any other: it focuses that pane.
A row for a herdr pane you have not opened in Calyx has nothing to focus, so it is drawn as plain text with no hover highlight. Open that workspace from the [Session Browser](/usage/sessions/#herdr-workspaces) first.

When an agent CLI exits while herdr keeps its shell pane alive, the row turns blue (done) instead of holding whatever state it had last.

If **AI Agent IPC** is off, herdr rows keep showing, with a note underneath that Calyx's own agents aren't being monitored until you turn it on.

## Resuming agents in persistent sessions

With persistent sessions enabled, reattaching a session can offer to resume the agent CLI conversation that was running in it.
See [Persistent sessions](/usage/sessions/) for the toggles.

## Cockpit tools

Agents can drive Calyx itself through the same MCP server.

Four tools run immediately, without confirmation:

- `pane_list` — list the terminal panes in the current window
- `pane_split` — split a pane to the right or down
- `tab_create` — open a new tab, optionally in a given group and working directory
- `agent_status` — report, for every pane or for one `surface_id`, the agent's state and current tool, its subagents, unread IPC messages, pending approvals, and its Git branch, changed-file count, and worktree task (all skipped with `include_git: false`), and, with Usage Tracking on, token usage; it does not change unread counts

Three tools type into your terminal or execute app commands, so each call is gated behind your approval:

- `pane_run` — run a command in a pane
- `pane_send_keys` — send keystrokes to a pane
- `palette_execute` — execute a command palette action

When a gated tool is called, the [approval panel](#using-the-approval-panel) shows the tool name and the tab that owns its target pane (for `palette_execute`, which has no target pane, the current window's active tab).
**Allow** runs that one call; the decision is not remembered.
The **Options** menu holds **Deny** and **Always Allow**.
**Always Allow** turns on auto-approval for future calls and approves every cockpit request already pending; agent tool prompts waiting in the same queue are left for you to decide.
A denied call returns `{"status": "denied"}` to the agent, a dismissed one returns `{"status": "dismissed"}`, and a request left unanswered for 55 seconds returns `{"status": "approval_timeout"}`.
Each is a normal result, not an error, and the tool does not run.

Auto-approval is the same setting as **Auto-approve agent commands** in the **Agents** pane of Settings.
It is off by default, so every gated call asks first.

## Approving agent tool calls

When several agents run in parallel, their permission prompts are scattered across panes.
With approval routing on, a supported agent sends each tool call's permission request to Calyx before running the tool, and Calyx shows it in the same approval panel used by cockpit tools.

Which calls reach the panel depends on the agent:

- **Claude Code, Codex, and MomongaCode**: only the calls the CLI would have prompted you about itself. Anything its own permission system settles, such as a read in Plan mode or a tool you have already allowlisted, runs without reaching the panel.
- **Grok**: only in always-approve mode (`bypassPermissions`). In its other modes Grok keeps prompting in its own pane, so the same question is never asked twice.
- **pi**: every tool call. pi ships no permission prompt of its own, so the panel is the only gate. With approval routing off, pi's tool calls run unreviewed.
- **OpenCode, Hermes, and Google Antigravity**: none. They keep prompting in their own pane.

### Enable

1. Turn on **Enable AI Agent IPC** in the **Agents** pane of Settings (while it is on, Calyx reinstalls the approval hook at every launch, so updates need no extra step).
2. Turn on **Show agent tool prompts in the approval banner** in the **Agents** pane of Settings (off by default).
3. Restart running agent CLI instances.

### Using the approval panel

Requests appear in a floating panel styled like a macOS notification, at the top-right of the screen that holds the Calyx window you are using.
The panel shows on every Space, including full-screen ones, and stays above other apps' windows even while Calyx is in the background.
Clicking its buttons and menus never takes focus, so deciding a request does not pull you out of what you are typing.
Only typing an **Other…** answer or a note into a question takes focus, and focus returns to the pane afterwards.
The panel hides itself once nothing is pending.

The title names the agent and tool (for example "Claude Code · Bash") and the tab that owns the target pane.
Below it, two lines summarize what the tool will do.
Hover the summary to read the full text in a tooltip, or click it to expand the full text inside the panel.

**Yes** approves that single request.
The **Options** menu holds every other choice:

- The CLI's own always-allow suggestions, such as "Yes, and don't ask again for Bash: npm test for this session". Each lasts for the scope the CLI names (session, project, or user).
- **Always Allow \<tool\> in This Pane**, shown only when the CLI offered no suggestions of its own. It auto-approves that tool for that pane until the pane closes or the server stops.
- **No**, which denies the request.

Hover the panel to reveal a dismiss button on its top-left corner.
Dismissing hands the request back to the agent without an answer from Calyx: Claude Code, Codex, and MomongaCode show their own prompt in the pane, and you answer there.
Grok and pi have no prompt to hand back to, so the button is disabled for them and the decision stays in the panel.

A Claude Code question (AskUserQuestion) appears in the same panel.
Pick an answer from **Options**, or from an inline list when the question allows several answers or carries previews.
**Other…** takes a free-text answer, **Add notes** attaches a note, **Back** returns to the previous question when there are several, and **Chat about this** hands the conversation back to the CLI.

When more than one request is pending, previous/next chevrons and an "N / M" position label appear at the right end of the title.
Browse the queue and decide any request in any order; deciding the displayed request advances to the nearest remaining one.
Click the position label to see the whole queue at once: every pending request across all windows, oldest first, each row reading `3. Claude Code · Bash: npm test` with a `▸` marking the one on screen.
Picking a row jumps straight to that request, which saves paging through a backlog to reach the one you care about.
Cockpit tool requests share the same queue, and so do the consent prompts an [MCP App](/usage/mcp-apps/#consent-prompts) raises when it wants to open a link or send a message to the agent.
With a single pending request the navigator disappears.

A macOS notification is posted for each new request.
Secrets in the notification summary are masked, while the panel itself shows the exact text so you can judge what you are approving.

### Fallback behavior

Nothing is ever auto-approved on failure.
If Calyx is unreachable, or you do not respond within about 10 minutes, the request expires, and what happens next depends on the agent.
Claude Code, Codex, and MomongaCode fall back to their own in-pane prompt, so the decision comes back to you there.
Grok in always-approve mode and pi have no prompt of their own to fall back to, so an expired request is denied.
Cancelling the tool call on the agent side removes it from the panel immediately, and so does answering the same prompt in the agent's own pane.
A request still pending when the agent finishes its turn is removed then as well.
MomongaCode is the exception: its request is not withdrawn when a run ends, and goes away when MomongaCode stops its hook or the request expires.

## Terminal command log

Calyx can keep a structured log of the commands run in each terminal — the command line, exit status, and captured output — and expose it to agents.
This lets an agent read a build's output or wait for a long-running command without scraping the screen.

- `terminal_list_commands` — list the recorded commands for a pane, oldest first
- `terminal_read_output` — fetch the captured output of one command
- `terminal_await_command` — wait until a running command finishes (default timeout 30 seconds, maximum 55; on timeout it returns `{"status": "timeout"}` and can simply be called again)

### Requirements

The log is fed by shell integration, currently for **zsh and fish** only.
Calyx installs the integration automatically while **Track shell commands** (Settings, **Agents** pane) is on; the toggle is on by default and applies to newly opened terminals only.

### What is stored

Records are kept in memory only: up to 200 commands per pane, with captured output capped at 256 KB per pane.
Nothing is written to disk, and the log is discarded when Calyx quits.
Commands that run full-screen TUIs (the alternate screen) or whose output cannot be captured are reported with `output_unavailable: true`.

Command lines and captured output are checked for known secret patterns (API tokens, passwords, `Authorization` headers, cloud provider keys, JWTs) before they are stored, and any match is replaced with `[redacted]`.
This runs automatically and cannot be turned off.

Redacting a large capture happens in the background so the terminal is never blocked waiting for it.
While that is in progress, the command still reports as running: `terminal_read_output` returns `{"output_pending": true}` instead of the output (call it again shortly), and `terminal_list_commands` withholds the exit code and duration until redaction finishes.

## Token usage report

With [Usage tracking](/usage/usage-tracking/) on, agents can call `usage_report` to read Claude Code's token usage, grouped by model, effort, thread, agent type, day, project, or session.
The tool is listed while the `usage` [tool group](#mcp-tool-groups) is on, which it is by default, and returns an error that says to turn on Usage Tracking when it is off.
[Asking from an agent](/usage/usage-tracking/#asking-from-an-agent) lists its arguments.

## MCP tool groups

`calyx-ipc` offers many tools, so Calyx sorts them into 13 groups and tells an agent about only the groups that are turned on.
The connection instructions the agent receives describe only those groups as well.

Turn groups on or off with the checkboxes under **MCP Tool Groups** in the **Agents** pane of Settings, below the AI Agent IPC switch.
Each checkbox shows the group's label and its number of tools.
A change applies from an agent's next connection or tool list.

Calling a tool whose group is off returns an error that names the group.
Inside `lsp_batch`, each entry whose tool's group is off is skipped and reports that same error in its own result.

The first six groups are on by default; the other seven are off.

| Group | Settings label | Default | Tools |
|---|---|---|---|
| `ipc` | IPC messaging (6) | On | `register_peer`, `list_peers`, `send_message`, `broadcast`, `receive_messages`, `get_peer_status` |
| `terminal` | Terminal command history (3) | On | `terminal_list_commands`, `terminal_read_output`, `terminal_await_command` |
| `cockpit` | Cockpit panes and commands (7) | On | `pane_list`, `pane_split`, `tab_create`, `agent_status`, `pane_run`, `pane_send_keys`, `palette_execute` |
| `usage` | Usage report (1) | On | `usage_report` |
| `lspBasic` | LSP basics (8) | On | `lsp_hover`, `lsp_definition`, `lsp_references`, `lsp_diagnostics`, `lsp_document_symbol`, `lsp_workspace_symbol`, `lsp_prepare_rename`, `lsp_rename` |
| `lspSetup` | LSP setup and sessions (7) | On | `lsp_check_installation`, `lsp_install`, `lsp_install_status`, `lsp_session_status`, `lsp_session_warmup`, `lsp_session_shutdown`, `lsp_capabilities` |
| `lspNavigation` | LSP navigation and hierarchies (11) | Off | `lsp_declaration`, `lsp_type_definition`, `lsp_implementation`, `lsp_document_highlight`, `lsp_call_hierarchy_prepare`, `lsp_call_hierarchy_incoming`, `lsp_call_hierarchy_outgoing`, `lsp_type_hierarchy_prepare`, `lsp_type_hierarchy_supertypes`, `lsp_type_hierarchy_subtypes`, `lsp_moniker` |
| `lspInfo` | LSP signatures, hints and lenses (6) | Off | `lsp_signature_help`, `lsp_inlay_hint`, `lsp_inlay_hint_resolve`, `lsp_inline_value`, `lsp_code_lens`, `lsp_code_lens_resolve` |
| `lspEditing` | LSP completion, actions and formatting (8) | Off | `lsp_completion`, `lsp_completion_resolve`, `lsp_code_action`, `lsp_code_action_resolve`, `lsp_formatting`, `lsp_range_formatting`, `lsp_on_type_formatting`, `lsp_linked_editing_range` |
| `lspPresentation` | LSP folding, tokens, links and colors (9) | Off | `lsp_folding_range`, `lsp_selection_range`, `lsp_semantic_tokens_full`, `lsp_semantic_tokens_range`, `lsp_semantic_tokens_delta`, `lsp_document_link`, `lsp_document_link_resolve`, `lsp_document_color`, `lsp_color_presentation` |
| `lspWorkspace` | LSP workspace and file operations (12) | Off | `lsp_workspace_symbol_resolve`, `lsp_workspace_diagnostic_pull`, `lsp_workspace_execute_command`, `lsp_workspace_apply_edit`, `lsp_workspace_configuration_get`, `lsp_workspace_configuration_set`, `lsp_will_create_files`, `lsp_did_create_files`, `lsp_will_rename_files`, `lsp_did_rename_files`, `lsp_will_delete_files`, `lsp_did_delete_files` |
| `lspNotebook` | LSP notebooks (3) | Off | `lsp_notebook_did_open`, `lsp_notebook_did_change`, `lsp_notebook_did_close` |
| `lspComposite` | LSP composite tools (6) | Off | `lsp_batch`, `lsp_hover_bundle`, `lsp_symbol_walk`, `lsp_global_workspace_symbol`, `lsp_cross_workspace_definition`, `lsp_diagnostics_diff` |

## LSP Proxy MCP

LSP features are exposed via the same MCP server used by AI Agent IPC.
Agents can get symbol-aware results instead of relying on `grep`.

### Tools

- `lsp_hover` — hover info for a symbol
- `lsp_definition` — jump to definition
- `lsp_references` — list references
- `lsp_rename` — rename a symbol
- `lsp_diagnostics` — fetch diagnostics (errors and warnings)

Further tools, such as call hierarchies, completion, and formatting, belong to LSP groups that are off by default; see [MCP tool groups](#mcp-tool-groups).

### Setup

1. Turn on **Enable AI Agent IPC** in the **Agents** pane of Settings (the LSP proxy shares this server).
2. Restart or reconnect your agent so it picks up the `calyx-ipc` MCP server.
3. (Optional) In Settings, open the **LSP** pane and enable auto-install for missing language servers.

Calyx keeps language servers running in the background, syncs file changes from disk, and starts the right server on the first `lsp_*` call for a workspace.

### Supported languages

TypeScript, Python, Rust, Go, Swift, and others.
Per-language auto-install support is shown in Settings under the **LSP** pane.
