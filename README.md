<p align="center">
  <img src="https://raw.githubusercontent.com/kaiketsu-labs/agent-cockpit/main/assets/banner.png" alt="Agent Cockpit: All your coding agent sessions, one cockpit." width="100%">
</p>

<p align="center">
  <a href="https://github.com/kaiketsu-labs/agent-cockpit/blob/main/LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-e8825a?style=flat-square"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=kaiketsu-labs.agent-cockpit"><img alt="VS Code Marketplace" src="https://img.shields.io/badge/VS%20Code-Marketplace-3794ff?style=flat-square"></a>
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-cc785c?style=flat-square">
  <img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-zero-89d185?style=flat-square">
</p>

<h3 align="center">
  Run multiple agent sessions in parallel without losing track of a single one.
</h3>

<p align="center">
  <b>Agent Cockpit</b> brings every background and interactive Claude Code session into one live VS Code sidebar —<br>
  organized by project folders and smart tickets, with silent auto-naming, terminal tab sync, live status, prompt-cache countdowns, executive briefings, and instant alerts when a session needs you.
</p>

<p align="center">
  <a href="#why-agent-cockpit">Why</a> ·
  <a href="#how-a-session-flows">Zero-Friction Flow</a> ·
  <a href="#features">Features</a> ·
  <a href="#install">Quick Start</a> ·
  <a href="#commands--shortcuts">Commands</a> ·
  <a href="#optional-ticket-workflow-skills">Skills</a> ·
  <a href="#configuration">Configuration</a>
</p>

---

## Why Agent Cockpit

Claude Code makes parallel agent workflows effortless to start — and chaotic to track. Spin up a few `claude --bg` jobs, open a couple of interactive terminals across worktrees, and twenty minutes later you have no idea which session is blocked waiting for approval, which prompt cache is about to expire, and which terminal tab belongs to which topic or ticket.

**Agent Cockpit is your mission control:** one sidebar that automatically names your sessions and terminal tabs, organizes them into topic or ticket folders, shows live status and open PRs, launches on-demand executive briefings, and takes you to the right terminal in a single click.

<p align="center">
  <img src="https://raw.githubusercontent.com/kaiketsu-labs/agent-cockpit/main/assets/sidebar.png" alt="The Agent Cockpit sidebar: sessions grouped by ticket (PROJ-142) and project folder (Auth Refactor), standalone Ungrouped sessions, live status orbs, prompt cache countdowns and keepalive, and History" width="480">
  <br><sub>Live sidebar overview — ticket folders with issue summaries, clean topic folders, ungrouped sessions, live status orbs, prompt cache TTL / keepalive, and executive briefing</sub>
</p>

## How a session flows

You don't need to change how you use Claude Code or memorize slash commands:

1. **Start working anywhere** — launch `claude` in a terminal, `claude --bg` in the background, or click **`+ Session`** inside any folder in the sidebar (pre-filling your prompt with folder topic and ticket context).
2. **Silent background classification** — ~10 seconds after your first prompt, Agent Cockpit's hook silently asks Haiku (`$.model.complete`) for a concise 3–6 word title and topic folder, writes it to `~/.claude/cockpit/sessions/`, and syncs your active VS Code terminal tab title directly to `<Session Name>` without touching your conversation context.
3. **Automatic ticket upgrades** — mention `PROJ-123` or `#42` in a prompt, or run `acli`, `jira`, `gh issue`, or `git checkout -b feat/PROJ-123`, and the session automatically binds to a smart ticket folder with live Jira/GitHub status and open PRs.
4. **Stay in flow** — see at a glance which sessions are working or idle, monitor warm prompt-cache TTL (`⚡ 4:12`), keep caches alive on demand, and click the header **`● 1 waiting`** pill or the VS Code status bar pill (`Claude (1 waiting)`) to jump straight to the session waiting on you.
5. **Catch up in 10 seconds** — click the **`🧭 Briefing`** icon in the title bar (or run `Agent Cockpit: Briefing`) anytime to launch an executive Sonnet briefing session that synthesizes progress across all active folders and tickets into an ultra-compact traffic-light dashboard with exactly one recommended next action.

## Features

| Feature | What it does |
|---|---|
| 🗂️ **Folders & smart tickets** | Group sessions into free-form project/topic folders (`Auth Refactor`, `Release Prep`) or smart ticket folders (`PROJ-123`, `#42`, `owner/repo#42`). Ticket folders show live issue summaries from Jira or GitHub, while project folders stay clean and concise. |
| ✨ **Silent auto-naming & full-history retitle** | Unnamed sessions automatically receive a concise title and folder in the background via Haiku without polluting your prompt or transcript, and sync back to `claude --resume`. Anytime a session evolves, click the **sparkle button** on its card or run `/retitle [hint]` in Claude Code to re-name it across the **entire conversation history**. |
| 🎫 **Automatic ticket detection** | Detects ticket keys in user prompts and CLI commands (`acli`, `jira`, `gh issue`, `git switch/checkout`) and binds the session to that ticket folder automatically. |
| 🖥️ **VS Code terminal tab sync** | Automatically syncs your interactive VS Code terminal tab to your concise `<Session Name>` as soon as a session is classified or renamed. |
| 🚦 **Live session status** | Real-time status orbs (`working`, `needs input`, `idle`, `failed`, `done`) show at a glance which sessions are actively working and what topic they are working on. |
| 🔔 **Needs-input spotlight** | Highlights blocked or failed sessions with in-place accent borders and a pulsing status orb. Clicking the header **`● X waiting`** pill or the VS Code status bar navigates directly to the session with a smooth pulse animation, alongside VS Code toast notifications. |
| 📊 **Status bar telemetry** | Shows `Claude (1 waiting)` or `Claude (2 running)` in the VS Code status bar; clicking it immediately focuses the session needing input or opens the cockpit. |
| 🧭 **Executive Briefing** | Launch an on-demand catch-up session powered by Sonnet with one click on the titlebar compass icon (`$(compass)`). Streams and parses active transcripts (stripping tool spam) and gives a 10-second traffic-light dashboard (🟢 On track, 🟡 Waiting on input, 🔴 Blockers) and exactly one prioritized next action. |
| ⏱️ **Prompt cache countdown** | Tracks each session's 5m / 1h prompt cache TTL with a countdown badge (`⚡ 4:12`) so you can reply before a warm cache goes cold. |
| ⚡ **Prompt cache keepalive** | Click any warm cache badge (`⚡ 4:45`) or use the `keep_warm` MCP tool to automatically keep prompt cache warm. Pings the session prefix before cache expiry with a 30-minute sliding window that persists across turns, so you never lose your warm cache while switching tasks or stepping away. |
| 🔗 **Zero-config Jira & GitHub** | Enriches ticket folders with issue titles, status colors, and collapsible open PR lists via Jira REST API, Atlassian CLI (`acli`), `jira-cli`, or GitHub CLI (`gh`) — or any custom shell script. |
| 🎯 **Scoped PR & issue lookup** | Automatically scopes GitHub searches to your repository or organization (`agentCockpit.githubOrg`) so you never get false matches from unrelated public repositories. Click the `⚙️` gear icon to instantly toggle scope between Organization, specific Repositories, or Disabled. |
| 🧹 **Self-tidying & drag-and-drop** | Drag and drop sessions to reorder them within or across folders (persisting custom order over automatic sorting), or use zero-layout-jump inline action overlays to AI auto-rename, rename, move, or archive. Inactive sessions and closed tickets automatically archive to **History**. |
| ⌨️ **Keyboard navigation** | Navigate the cockpit entirely hands-on-keyboard: press `/` or `Cmd+F` to search, `Esc` to clear, `↓`/`↑` to browse session cards, and `Enter` to jump straight into the active terminal session. |

## Install

> [!TIP]
> **🤖 Ask your AI agent to install it for you**
>
> Paste this prompt into Claude Code, Cursor, Windsurf, or your terminal agent:
>
> ```text
> Install Agent Cockpit for me:
> 1. Run: claude plugin marketplace add kaiketsu-labs/agent-cockpit && claude plugin install cockpit@agent-cockpit
> 2. Install the VS Code extension: `code --install-extension kaiketsu-labs.agent-cockpit` (or download from https://marketplace.visualstudio.com/items?itemName=kaiketsu-labs.agent-cockpit).
> ```

### 1. Install the Claude Code plugin

**In Claude Code (interactive session):**
```text
/plugin marketplace add kaiketsu-labs/agent-cockpit
/plugin install cockpit@agent-cockpit
```

**Or from your terminal / agent CLI:**
```bash
claude plugin marketplace add kaiketsu-labs/agent-cockpit
claude plugin install cockpit@agent-cockpit
```

<details>
<summary><b>Alternative:</b> Load directly from a local checkout</summary>

Add `CLAUDE_CODE_PLUGIN_DIRS` to the `env` block of `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_PLUGIN_DIRS": "/path/to/agent-cockpit/plugin"
  }
}
```
</details>

### 2. Install the VS Code extension

**From the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=kaiketsu-labs.agent-cockpit):**

Search for **`Agent Cockpit`** in the Extensions view (`Cmd+Shift+X` / `Ctrl+Shift+X`), or install via CLI:

```bash
code --install-extension kaiketsu-labs.agent-cockpit
```

*(Replace `code` with `cursor` or `windsurf` if preferred).*

<details>
<summary><b>Alternative: Install directly from GitHub Releases (.vsix)</b></summary>

Install the latest release directly:

```bash
curl -fsSL https://github.com/kaiketsu-labs/agent-cockpit/releases/latest/download/agent-cockpit.vsix -o /tmp/agent-cockpit.vsix && code --install-extension /tmp/agent-cockpit.vsix --force
```

<!-- x-release-please-start-version -->
Download `agent-cockpit-0.10.0.vsix` from the [latest GitHub Release](https://github.com/kaiketsu-labs/agent-cockpit/releases/latest) and install it:

```bash
code --install-extension agent-cockpit-0.10.0.vsix --force
```

Or build and install from source (zero npm dependencies — `package.py` packages the `.vsix` directly):

```bash
git clone https://github.com/kaiketsu-labs/agent-cockpit
cd agent-cockpit/vscode
python3 package.py && code --install-extension agent-cockpit-0.10.0.vsix --force
```
<!-- x-release-please-end -->
</details>

### 3. Open the cockpit

Click the **Agent Cockpit** icon in the VS Code Activity Bar. Sessions appear automatically as soon as you start Claude Code; tracker badges and PR links light up automatically when `gh`, `acli`, `jira`, or `JIRA_URL`/`JIRA_TOKEN` are available.

## Commands & shortcuts

All actions are available directly from the sidebar or via the VS Code Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`):

| Command | Description |
|---|---|
| `Agent Cockpit: Focus / Open Session Needing Input` | Jumps straight to the first session waiting on input, or focuses the Agent Cockpit sidebar. Great for binding to a keyboard shortcut. |
| `Agent Cockpit: Briefing` | Spins up an on-demand executive Sonnet briefing in the editor area, synthesizing active session progress, blockers, and next steps into a 10-second traffic-light dashboard. |
| `Agent Cockpit: Search Sessions` | Quick-pick across all active and archived sessions by name, folder, ticket key, or issue summary. |
| `Agent Cockpit: New Session` | Opens a new interactive Claude Code terminal in the editor area (optionally pre-bound to a folder). |
| `Agent Cockpit: New Folder or Ticket` | Creates a custom topic folder (e.g. `Auth Refactor`) or pins a ticket folder (e.g. `PROJ-123`, `#42`). |
| `Agent Cockpit: Rename Folder` | Renames a folder and migrates all assigned sessions to the new folder name. |
| `Agent Cockpit: Configure GitHub PR Search Scope` | Configures GitHub pull request search scope (Organization, specific Repositories, or Disabled) via interactive QuickPick. |
| `Agent Cockpit: Toggle Keep Warm (Prompt Cache Keepalive)` | Toggles automatic prompt cache keepalive for a session so warm cache stays alive while switching tasks. |
| `Agent Cockpit: Refresh` | Forces an immediate refresh of sessions, tracker statuses, and open pull requests. |

### Sidebar keyboard navigation & quick actions

When focused inside the Agent Cockpit sidebar, you can navigate and edit without touching the mouse:

| Key / Action | What it does |
|---|---|
| `/` or `Cmd+F` / `Ctrl+F` | Focus the search input and select all text |
| `Esc` | Clear search query, blur search bar, or cancel inline renaming |
| `↓` / `↑` | Navigate between session cards with accessible focus outline |
| `Enter` | Open / attach to focused session (or commit inline rename) |
| Double-click name or click `edit` | Inline rename session or folder card directly in the sidebar (commits on Enter or blur) |
| Collapse / Expand all | Toggle expanding or collapsing all folders with the header action button |
| Folder Archive | Archive idle and completed sessions in a folder directly to history |

## Optional ticket workflow skills

Sessions are named and organized automatically without any slash commands. When you want structured ticket workflows with on-demand git worktrees and handoff comments, the plugin includes three skills:

| Skill | What it does |
|---|---|
| `/start-task [KEY] <task>` | Fetches the ticket (via MCP, `gh`, `acli`, `jira`, or Jira REST), names the session via `name_session`, aligns on the approach, and creates git worktrees on demand. |
| `/finish-task [KEY]` | Drafts a structured handoff comment (status, acceptance criteria, PRs, test results) and posts it to the ticket once you approve. |
| `/cleanup-worktrees` | Cleans up local git worktrees whose associated pull request has been merged or closed. |
| `/retitle [hint]` | Re-evaluates and updates the session title across the entire conversation history (via `$.model.fork` with transcript fallback). |

## Configuration

Configure Agent Cockpit via **VS Code Settings** (`agentCockpit.*`) or via the `env` block of `~/.claude/settings.json` / `.claude/settings.json`:

| VS Code Setting | Env Fallback | Default | Effect |
|---|---|---|---|
| `agentCockpit.tracker` | — | `"auto"` | `"auto"` (Jira for `PROJ-123` via REST API → `acli` → `jira-cli`, GitHub Issues for `#42` / `owner/repo#42` via `gh`, silent when unconfigured), `"jira"`, `"github"`, `"command"`, or `"none"`. |
| `agentCockpit.trackerCommand` | `COCKPIT_TRACKER_COMMAND` (or `DECK_TRACKER_COMMAND`) | `""` | Shell command for `"command"` mode. Receives a JSON array of keys on `stdin` and outputs `{ "KEY": { "status", "category", "summary", "url" } }`. |
| `agentCockpit.trackerRefreshInterval` | — | `300` | How often (in seconds) to poll the issue tracker (Jira, GitHub Issues, or custom command) in the background. Minimum positive value is `15`; set to `0` for manual refresh only. |
| `agentCockpit.pullRequests` | — | `"auto"` | `"auto"` (queries GitHub via `gh` when available, silent when unconfigured), `"github"`, or `"none"`. |
| `agentCockpit.githubOrg` | — | `""` | GitHub organization (e.g. `"kaiketsu-labs"`) to scope pull request searches to enterprise-wide in a single API call. |
| `agentCockpit.githubRepositories` | — | `[]` | Specific GitHub repositories (array of `"owner/repo"` strings) to search for pull requests when scoping searches without an organization. |
| `agentCockpit.ticketProjects` | `TICKET_PROJECTS` | `""` | Comma-separated project keys, e.g. `PROJ,OPS`. Narrows Jira-style keys (case-insensitive). Default: any `ABC-123` or `#42` / `owner/repo#42` key. |
| `agentCockpit.ticketPattern` | — | `""` | Custom regular expression override for matching ticket keys. |
| `agentCockpit.closeTerminalOnArchive` | — | `true` | Automatically close the associated VS Code terminal tab when archiving a session (moving to history). |
| `agentCockpit.notifyOnWaiting` | — | `"smart"` | Notification behavior when a session needs input or fails: `"smart"` (only notifies when its terminal is not currently focused), `"always"`, or `"off"`. Includes a 1-click **Jump to Terminal** action. |
| `agentCockpit.cacheCountdown` | — | `"auto"` | Controls when the prompt cache countdown pill is shown: `"auto"` (only shown for 5-minute TTL; automatically hidden when 1-hour caching is configured), `"always"`, or `"off"`. |
| — | `JIRA_URL`, `JIRA_TOKEN`, `JIRA_EMAIL` | — | Base URL and PAT/API token for Jira REST lookups (with `JIRA_EMAIL` uses Basic Auth for Jira Cloud; otherwise Bearer PAT). Automatically falls back to `acli` or `jira-cli` when unset. |
| — | `CLAUDE_CODE_PROMPT_CACHE_TTL=1h` | `5m` | Sets the prompt cache countdown to 1 hour instead of 5 minutes (also honours `ENABLE_PROMPT_CACHING_1H`). |

## Development

The VS Code extension is written in dependency-free Node.js and uses Node's built-in test runner:

```bash
cd vscode && node --test
python3 package.py
```

Issues and pull requests are welcome.

## License

[MIT](LICENSE). Not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.
