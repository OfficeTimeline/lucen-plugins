# Lucen Track

Track time, manage timers, search projects and todos, and generate reports —
all from Claude — using the Lucen Track MCP server.

## What's inside

| Component | Purpose |
|-----------|---------|
| MCP server (`lucen-track`) | HTTP transport to the Lucen Track API. Exposes `get-projects`, `search-todos`, `search-tags`, `create-time-entry`, `update-time-entry`, `start-timer`, `stop-timer`, `get-active-timer`, `get-time-entries`, `get-time-summary`, `get-project-report`. |
| Skill `/log-time` | Logging time after the fact — "log 2h on PROJ-123 yesterday". |
| Skill `/track-timer` | Start, stop, and check a running timer. |
| Skill `/fix-entry` | Correct an existing entry — change duration, move project, detach a todo, remove tags. |
| Skill `/time-report` | Read-only summaries and reports — "how much time on X this week", project reports, raw entries. |

Each skill is invocable as a slash command for explicit control, or triggers
automatically from natural-language phrasing.

## Setup

The MCP server uses OAuth. On first use, Claude will spawn the `mcp-remote`
proxy via `npx`, which opens a browser tab for you to authorize your Lucen
Track account against `https://track-api.lucensoftware.com/mcp`. After that,
the access token is cached locally under `~/.mcp-auth/` (or
`%USERPROFILE%\.mcp-auth\` on Windows). No API keys to paste.

### Requirements

- **Node.js** must be installed and on `PATH`. The plugin uses `npx` to fetch
  and run [`mcp-remote`](https://www.npmjs.com/package/mcp-remote), an stdio
  shim that proxies to the remote HTTP endpoint. The first launch is slower
  while `npx` downloads `mcp-remote`; subsequent launches are fast.

### Why `mcp-remote` instead of `type: http`?

Claude Desktop's MCP supervisor only spawns stdio servers reliably; remote
HTTP/SSE transports defined directly with `type: http` are silently rejected
in some builds. The `mcp-remote` wrapper makes the remote server look like a
local stdio process, which works everywhere.

### Local development override

To point the plugin at a local Lucen Track server, edit `.mcp.json` and
replace the URL in the `args` array (e.g. `http://localhost:10001/mcp`).

### Forcing re-authentication

To sign out and re-auth (for example to switch accounts), delete the
`mcp-remote-auth` subfolder for this server under `~/.mcp-auth/` and restart
Claude Desktop.

## Usage

Either invoke a skill explicitly with its slash command, or just describe
what you want and Claude will pick the right one.

| Slash command | Natural-language examples |
|---|---|
| `/log-time` | "Log two hours on the billing-refactor branch yesterday" |
| `/track-timer` | "Start a timer on the Acme website redesign, tag it #billable" • "Stop my timer" • "Is my timer still running?" |
| `/fix-entry` | "Change yesterday's 2h entry to 90 minutes" • "Move my Monday entry to the other project" • "Remove the #billable tag from that entry" |
| `/time-report` | "How much time did I spend on Project X this week?" • "Give me a project report for last sprint" • "Show me my entries from Tuesday" |

Each skill resolves the right project, phase, and tags before writing, and
routes between tools correctly (e.g. `/fix-entry` uses `update-time-entry`
rather than creating duplicates, and `/track-timer` never double-saves after
`stop-timer`).

## Part of the Lucen marketplace

This plugin is published as part of the [Lucen marketplace](../../README.md).
