# AniEvo Brave Bridge

[![CI](https://github.com/AniEvo-ID/anievo-brave-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/AniEvo-ID/anievo-brave-bridge/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/anievo-brave-bridge)](https://www.npmjs.com/package/anievo-brave-bridge)
[![Release](https://img.shields.io/github/v/release/AniEvo-ID/anievo-brave-bridge)](https://github.com/AniEvo-ID/anievo-brave-bridge/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Language:** **English** | [Bahasa Indonesia](README.id.md)

Let an AI agent (or a script) drive the **Brave or Chromium browser you already have open**. No closing, no relaunching, no `--remote-debugging-port`. Your logins, cookies, extensions and tabs stay as they are, and the agent works in its own background tab group while you keep using yours.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Installation](#installation)
- [Connect an AI agent (MCP)](#connect-an-ai-agent-mcp)
- [How an agent session flows](#how-an-agent-session-flows)
- [Tab groups, sessions and the guard](#tab-groups-sessions-and-the-guard)
- [Toolbar popup](#toolbar-popup)
- [CLI reference](#cli-reference)
- [CDP mode](#cdp-mode)
- [Configuration](#configuration)
- [Security model](#security-model)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Development](#development)

## Features

| Area | What you get |
|---|---|
| **No relaunch** | An MV3 extension connects to a local server. Load it once. |
| **Zero dependencies** | Plain Node.js (18 or newer) for the server, CLI and MCP server. |
| **33 MCP tools** | `browser_*` tools over stdio, plus a CLI with the same abilities. |
| **Stays out of your way** | Agent tabs open in the background. If a page in an agent tab opens another tab, your previous tab is brought back. |
| **Tab group isolation** | Agent tabs live in `AniEvo-Bridge`, or `AniEvo-Bridge-<session>` for parallel agents. |
| **Guard** | Commands that change a tab are rejected on your own tabs and on other sessions' tabs. |
| **Popup** | Connection status, agent groups, how long each group and tab has been open, one-click close. |
| **CDP when needed** | Trusted input, console and network capture, uploads, full-page screenshots, PDF, device emulation. |

## How it works

```mermaid
flowchart LR
    A["AI agent<br/>(MCP client)"] -- "stdio JSON-RPC" --> M["mcp.mjs"]
    C["Shell or script"] --> CLI["brave-bridge.mjs<br/>(CLI)"]
    M -- "HTTP + X-Bridge-Token" --> S["brave-bridge.mjs serve<br/>127.0.0.1:8787"]
    CLI -- "HTTP + X-Bridge-Token" --> S
    E["Brave extension<br/>(MV3 service worker)"] -- "opens a WebSocket to /ws" --> S
    S -- "jobs and results" --- E
    E -- "chrome.tabs / scripting / debugger" --> B["Your running browser"]
```

The extension never listens on a port. It connects **out** to the local server and waits for jobs.

One command, end to end:

```mermaid
sequenceDiagram
    participant A as Agent / CLI
    participant S as Local server
    participant E as Extension
    participant T as Tab
    A->>S: POST /cmd (token, command, flags)
    S->>S: check token and Host, pick the tab group
    S->>E: job over WebSocket (random id + expiry)
    E->>E: guard: may this tab be changed?
    E->>T: run it
    T-->>E: result
    E-->>S: result
    S-->>A: JSON response
```

## Installation

Requirements: Node.js 18+, and Brave (or another Chromium browser, version 116+).

| Method | Use it when | Folder to load in the browser |
|---|---|---|
| [Git clone](#option-a-git-clone) | You want the latest code from GitHub | `~/.brave-bridge/brave-extension` |
| [npm / npx](#option-b-npm--npx) | You prefer not to clone (npm can lag behind GitHub releases) | `~/.brave-bridge/brave-extension` |
| [Plugin folder](#option-c-all-in-one-plugin) | Your agent loads plugins (MCP server + skill + rules) | `<plugin folder>/brave-extension` |

### Option A: Git clone

```bash
git clone https://github.com/AniEvo-ID/anievo-brave-bridge.git ~/.brave-bridge
cd ~/.brave-bridge
node brave-bridge.mjs serve        # creates config.json with a random token on first run
```

### Option B: npm / npx

```bash
npx anievo-brave-bridge extension-path   # extracts the extension and prints its folder
npx anievo-brave-bridge serve
```

### Option C: All-in-one plugin

For Google Antigravity, clone into its global plugin folder:

```bash
git clone https://github.com/AniEvo-ID/anievo-brave-bridge.git ~/.gemini/config/plugins/anievo-brave-bridge
```

### Then, for every method

1. Open `brave://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the folder from the table above.
4. The toolbar badge turns green (**ON**).
5. Verify:

   ```bash
   curl -s http://127.0.0.1:8787/health     # expect "ext": true
   node brave-bridge.mjs status
   ```

6. Optional, start the server at login (Windows Startup folder, macOS `launchd`, Linux `systemd --user`):

   ```bash
   node brave-bridge.mjs install-autostart      # undo: uninstall-autostart
   ```

The first extension that connects is **pinned** by its ID in `config.json`. If you later load the extension from a different folder, its ID changes: restart with `serve --reset-ext`.

### Updating

```bash
cd ~/.brave-bridge && git pull
```

Then restart the server and reload the extension (popup > **Reload Ext**, or `node brave-bridge.mjs reload-ext`). The popup shows a mismatch warning when the server and extension versions differ.

## Connect an AI agent (MCP)

The MCP server speaks stdio and starts the local bridge server by itself if it is not running.

Using `npx`:

```json
{
  "mcpServers": {
    "brave-bridge": {
      "command": "npx",
      "args": ["-y", "anievo-brave-bridge", "mcp"]
    }
  }
}
```

Using a local clone:

```json
{
  "mcpServers": {
    "brave-bridge": {
      "command": "node",
      "args": ["/home/you/.brave-bridge/brave-bridge.mjs", "mcp"]
    }
  }
}
```

| Client | Where it goes |
|---|---|
| Claude Code | `claude mcp add brave-bridge -- npx -y anievo-brave-bridge mcp` |
| Cursor, Windsurf, Cline and others | Paste `mcpServers` into the client's MCP settings |
| Gemini CLI | `~/.gemini/settings.json` |
| Google Antigravity | `~/.gemini/config/mcp_config.json`, or the plugin install above |

Quick copy: popup > **Copy MCP Config (JSON)**, or `node brave-bridge.mjs mcp-config`.

Add `"--auto-session"` to `args` when several MCP processes run at once, so each gets its own tab group.

### The 33 tools

| Group | Tools |
|---|---|
| **Tabs and sessions** | `browser_status`, `browser_tabs`, `browser_open`, `browser_navigate`, `browser_close_tab`, `browser_close_group` |
| **Read the page** | `browser_snapshot`, `browser_text`, `browser_html`, `browser_links`, `browser_forms`, `browser_frames` |
| **Interact** | `browser_click`, `browser_drag`, `browser_fill`, `browser_type`, `browser_select`, `browser_check`, `browser_press_key`, `browser_hover`, `browser_scroll`, `browser_upload`, `browser_dialog`, `browser_eval` |
| **State and emulation** | `browser_cookies`, `browser_storage`, `browser_emulate` |
| **Wait and capture** | `browser_wait_for`, `browser_screenshot`, `browser_pdf`, `browser_capture`, `browser_console`, `browser_network` |

MCP tools have no `--force` option, so an MCP agent cannot override the guard.

## How an agent session flows

```mermaid
flowchart TD
    O["browser_open<br/>new background tab in the agent group"] --> N["browser_snapshot<br/>elements get refs: @1, @2, ..."]
    N --> I["browser_fill / browser_click / ...<br/>using the refs"]
    I --> W["browser_wait_for"]
    W --> V{"Done?"}
    V -- "no, page changed" --> N
    V -- "yes" --> S["browser_screenshot<br/>(check the result)"]
    S --> X["browser_close_group"]
```

The same with the CLI:

```bash
node brave-bridge.mjs new https://example.com          # prints the tabId
node brave-bridge.mjs snapshot --tabId 123
node brave-bridge.mjs fill @2 "hello@example.com" --tabId 123
node brave-bridge.mjs click @5 --tabId 123
node brave-bridge.mjs waitFor --text "Success" --tabId 123
node brave-bridge.mjs shot --tabId 123
node brave-bridge.mjs close-group
```

Refs from `snapshot` describe the page at that moment. Take a new snapshot after the page changes.

## Tab groups, sessions and the guard

| You run | Tabs go to |
|---|---|
| `new <url>` | `AniEvo-Bridge` |
| `new <url> --session research` | `AniEvo-Bridge-research` |
| `new <url> --group "Docs"` | `Docs` (not an agent group, so the guard treats it as yours) |
| `new <url> --no-group` | no group (also treated as yours) |

Session IDs can also come from `BRAVE_BRIDGE_SESSION`, or in MCP from the `session` argument. Each session gets a colour picked from its name.

```mermaid
flowchart TD
    C["Command that changes a tab"] --> F{"--force?"}
    F -- yes --> RUN["Run"]
    F -- no --> G{"Tab in an<br/>AniEvo-Bridge* group?"}
    G -- no --> DENY["Rejected: this is the user's tab"]
    G -- yes --> S{"Session set, and the tab<br/>belongs to another one?"}
    S -- yes --> DENY2["Rejected: another session's tab"]
    S -- no --> RUN
```

| Kind of command | On your own tabs |
|---|---|
| Reading: `tabs`, `snapshot`, `text`, `html`, `links`, `forms`, `title`, `url`, `shot` | Allowed |
| Changing: navigate, close, click, drag, fill, type, key, scroll, focus, eval, upload, dialog, emulate, capture | Rejected without `--force` |
| `cookies` and `storage` (including listing) | Rejected without `--force` |
| `close-group` on a non-agent group | Rejected without `--force` |

Cleaning up:

```bash
node brave-bridge.mjs close-group                       # current session's group
node brave-bridge.mjs close-group --session research    # one session
node brave-bridge.mjs close-group --all-sessions        # every agent group
node brave-bridge.mjs close-mine --dry-run              # tabs this server run created
```

`close-mine` skips tabs you have moved out of their original group.

### Staying in the background

Agent tabs never hold a run hostage: `beforeunload` ("Leave site?") prompts are disarmed on tabs in an `AniEvo-Bridge*` group, and agent tabs older than `maxTabAgeMin` (default 120, `0` = off, set in `config.json`) are closed automatically. `/health` reports `lastCmdAgoMs` so schedulers can tell a stuck run from a busy one.

Your screen is locked against agents by default: `--foreground`, `--activate`, `activate --force` and `window --state/--width/...` are ignored or refused. A tab that asked for the foreground is kept "focused" through CDP instead. To allow them, set `"allowFocus": true` in `config.json`.

New tabs open in the background, and commands (including trusted `--cdp` input and screenshots) run without activating them. When a page in an agent tab opens a new tab (`target="_blank"` or `window.open`), the tab you were on is re-activated. You may see a brief flicker. If you are looking at that agent tab yourself, nothing is switched.

| You want | Use |
|---|---|
| The new tab in front | `new <url> --foreground` (needs `allowFocus`) |
| Briefly activate, then return (for sites that need a visible tab) | `--activate` on `shot` or `--cdp` input |
| Switch to a tab for good | `activate <tabId> --force` (without `--force`, an agent's `activate` only keeps the tab "focused" via CDP and never moves your tab) |

## Toolbar popup

Click the extension icon:

```text
AniEvo Brave Bridge                      ● Connected
Server v…   MCP Server   Transport   Open Tabs   CDP Attached

AGENT TAB GROUPS                               4 TAB
▼ ● AniEvo-Bridge-research (3)       2h 14m  [Close]
     Pricing page                    2h 14m
     API reference                      45m
     Search results                      3m
▶ ● AniEvo-Bridge (1)                   12m  [Close]

[ Copy MCP Config (JSON) ]   [ Close All Agent Tabs ]
[ Reconnect ]                [ Reload Ext ]
```

- Click a group name to show or hide its tabs. Only agent groups are listed.
- **Group age** counts from when the browser group was created. **Tab age** counts from when the tab was opened, even if it joined the group later.
- `≥` means the tab or group was already open before the extension could record it, so the real age is longer.
- Ages survive an extension reload and start over after a browser restart.
- Times are stored locally in `chrome.storage.local`. They are not sent to the server.

## CLI reference

```bash
node brave-bridge.mjs <command> [args] [--flags]
```

Run `node brave-bridge.mjs help` for every option (the built-in help is in Indonesian).

| Category | Commands |
|---|---|
| **Server** | `serve [--verbose] [--reset-ext]`, `mcp [--auto-session]`, `mcp-config`, `extension-path`, `reload-ext`, `install-autostart`, `uninstall-autostart` |
| **Info** | `status`, `tabs [--group "Name"] [--all-sessions]`, `active`, `frames`, `url`, `title`, `window [--state …] [--width W] [--height H]` |
| **Tabs** | `new [url]`, `open <url>`, `goto <url> --new`, `goto <url> --tabId N`, `close [tabId]`, `activate <tabId>`, `reload [--hard]`, `back`, `forward`, `close-group ["Name"]`, `mine`, `close-mine` |
| **Read** | `snapshot [--viewport] [--max N]`, `text [sel]`, `html [sel]`, `links`, `forms`, `count <sel>`, `attr <sel> <name>` |
| **Run JavaScript** | `eval "<js>"`, `eval --file x.js`, `eval -` (stdin), `--isolated`, `--cdp`, `--no-cdp` |
| **Interact** | `click [--double] [--button right]`, `dblclick`, `rightclick`, `drag <from> <to>`, `hover`, `focus [--clear]`, `fill`, `type`, `select`, `check`, `uncheck`, `key <Combo> [sel]`, `scroll`, `upload <sel> <file…>`, `dialog accept\|dismiss\|once-accept\|once-dismiss\|auto-accept\|auto-dismiss\|off\|status` |
| **Cookies and storage** | `cookies [list \| set <k> <v> \| delete <k> \| clear]`, `storage [list \| get <k> \| set <k> <v> \| remove <k> \| clear] [--session-storage]` |
| **Wait** | `wait <ms>`, `waitFor <sel> [--gone]`, `waitFor --text "…"`, `waitUrl <substring\|/regex/>` |
| **Capture** | `shot [--selector sel] [--full] [--jpeg] [--out file]`, `pdf [--landscape] [--no-bg] [--out file]`, `emulate iphone\|pixel\|ipad\|desktop\|reset [--color-scheme dark\|light]` |
| **Console and network** | `capture start\|stop\|status`, `console [--level error] [--last N]`, `net [--filter text] [--failed] [--body <id>]` |

Common flags: `--tabId N`, `--session <id>`, `--timeout <ms>`, `--json`, `--frame N|all`, `--force`.

### Selectors

| Form | Example | Notes |
|---|---|---|
| CSS | `button.primary` | Also searches open shadow roots |
| Snapshot ref | `@12` | From `snapshot` |
| Visible text | `text=Save` | Smallest visible match, then its nearest interactive parent |
| Shadow path | `my-card >>> button` | Nested shadow DOM |
| Iframes | `--frame all`, `--frame 3` | List frame IDs with `frames` |

## CDP mode

`--cdp` (and `capture`, `upload`, `pdf`, `emulate`, `shot --full`, and the `eval` fallback on strict-CSP pages) attaches `chrome.debugger` to the tab. Still no relaunch.

| It enables | Command |
|---|---|
| Trusted input (`event.isTrusted === true`) | `click --cdp`, `key --cdp`, `type --cdp` |
| `eval` past a strict CSP | automatic, or `eval --cdp` |
| Console, network and response bodies | `capture start`, then `console`, `net` |
| File uploads | `upload` |
| Full-page screenshot, PDF, device emulation | `shot --full`, `pdf`, `emulate` |

While the debugger is attached, the browser shows a *"started debugging this browser"* bar. It disappears when the command finishes, unless `capture`, `emulate` or a dialog handler is still active.

## Configuration

`config.json` sits next to `brave-bridge.mjs` for a clone, or in `~/.brave-bridge` for an npm install.

```json
{
  "token": "generated automatically",
  "defaultGroup": "AniEvo-Bridge",
  "defaultColor": "purple",
  "guard": true,
  "extId": "pinned automatically"
}
```

Keep `defaultGroup` as `AniEvo-Bridge`: the popup and the focus protection look for that name. Setups still using the old default `Antigravity` are migrated automatically.

| Environment variable | Default | Purpose |
|---|---|---|
| `BRAVE_BRIDGE_PORT` | `8787` | Server port. Also change `WS_URL` in `brave-extension/background.js`. |
| `BRAVE_BRIDGE_TIMEOUT` | `45000` | Command timeout in ms |
| `BRAVE_BRIDGE_SESSION` | none | Session ID for the CLI |
| `BRAVE_BRIDGE_AUTO_SESSION` | off | Same as `mcp --auto-session` |
| `BRAVE_BRIDGE_HOME` | see above | Folder for config, log and extracted extension |
| `BRAVE_BRIDGE_CONFIG` | `<home>/config.json` | Config file path |
| `BRAVE_CDP_ARTIFACTS` | `~/.brave-cdp/artifacts` | Screenshots and PDFs |

## Security model

| Layer | Protection |
|---|---|
| Network | Listens on `127.0.0.1` only and checks the `Host` header (DNS rebinding) |
| API | `/cmd` requires `X-Bridge-Token`, compared in constant time |
| Web pages | No CORS headers; requests with a website `Origin` get `403` |
| Extension | `/ws` accepts only the pinned `chrome-extension://<id>` |
| Jobs | Random ID and expiry, so a timed-out command is not run later |
| Tabs | The guard described above |

**What the guard does not do:** it protects your *tabs*, not your *accounts*. An agent can open its own tab on a site where you are logged in, act as you, and read that site's cookies. Only connect agents you trust, and remember that a web page can try to talk an agent into things (prompt injection).

Never commit or share `config.json`: it holds the token.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Extension belum konek` / popup says offline | Check the browser is running and the extension is enabled, then **Reconnect** |
| Badge never turns ON after moving the folder | `serve --reset-ext` |
| `GUARD: ...` error | The tab is yours or another session's. Open your own with `new`, or use `--force` if you mean it |
| Popup shows a version mismatch | Restart the server and reload the extension |
| Cannot attach the debugger | Close DevTools on that tab |
| Command times out | The page may be showing a native dialog (`dialog accept`), or be very slow (`--timeout`) |
| Port already in use | A server is probably running: `curl -s http://127.0.0.1:8787/health` |

When autostart is installed, the server logs to `server.log`.

## Limitations

- No access to internal pages (`brave://`, `chrome://`, extension pages, the Web Store).
- Native browser shortcuts such as `Ctrl+T` cannot be triggered.
- `click --cdp` does not support elements inside iframes.
- Focus protection covers new tabs in the same window. Separate popup windows are not handled.
- Background tabs can have their timers throttled by the browser.
- CLI messages and the extension UI are partly in Indonesian.

## Development

```bash
npm test
```

The suite uses `node:test` and a temporary browser profile, so it does not touch your own. It covers server security, DOM, shadow DOM and iframe automation, trusted input, dialogs, cookies and storage, emulation, PDF export, the guard, focus protection, the popup, session isolation and the MCP server. CI runs it on Ubuntu (Xvfb) and Windows (headless).

Pushing a `v*` tag builds the release archives and tries to publish to npm.

## License

[MIT](LICENSE) © 2026 AniEvo-ID
