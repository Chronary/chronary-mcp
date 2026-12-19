# @chronary/mcp

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-chronary-chronary-mcp-28e0b131/badge.svg)](https://www.tensorblock.co/mcp/servers/github-chronary-chronary-mcp-28e0b131)

MCP server for [Chronary](https://chronary.ai) — calendar tools for AI assistants.

Drops 65 calendar tools (manage agents, calendars, and events, request human Google/Microsoft setup, find meeting times, run scheduling proposals, configure availability rules, manage webhooks, iCal subscriptions, scoped keys, audit log, usage, and billing status with ask-your-human upgrade requests) into any MCP-compatible client: Claude Desktop, Cursor, VS Code Copilot, Claude Code, Windsurf.

Published to the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ai.chronary%2Fmcp/versions/latest) as `ai.chronary/mcp`, so registry-aware clients and directories can install it by that name.

## Prerequisites

1. A Chronary account — sign up at [chronary.ai](https://chronary.ai).
2. An API key from the console (starts with `chr_sk_`).
3. Node.js ≥ 18 on the machine where the MCP client runs.

No account yet? The server can also start without a key (see [Start without a key](#start-without-a-key)).

## Start without a key

If you leave `CHRONARY_API_KEY` unset, the server starts with a single tool, `sign_up_anonymous`. When the agent calls it:

1. It signs up with no email and creates a **claimable** calendar organization. The key works at once at Sandbox limits.
2. It loads every calendar tool with the new key in the same session (clients get `notifications/tools/list_changed`).
3. It returns `api_key`, `claim_url` and `expires_at`.

Then:

- **Claim it.** The agent gives `claim_url` to the person who should own the calendar. When that person opens it while signed in to the [console](https://console.chronary.ai), the agent, calendar and events move into their account, and the key stops working. The link works once.
- **Or let it expire.** If nobody claims it within 72 hours, the key stops working and the data is deleted.
- **Know the limits.** The organization sends no email and cannot create webhook endpoints.
- **Keep the key.** The key lives only in the running server. To keep it across restarts, put it in your client config as `CHRONARY_API_KEY`.
- **Terms.** Calling the tool accepts the [Terms of Service](https://chronary.ai/terms) for the person or organization the agent acts for.

The no-email sign-up can be switched off at times. Where it is off, the tool returns `anonymous_signup_disabled`. Guide: https://docs.chronary.ai/guides/claimable-calendars/

## Client configurations

All examples use `npx -y @chronary/mcp`, which downloads and runs the latest version on demand. No install step required.

### One-click install (Cursor, VS Code)

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=chronary&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBjaHJvbmFyeS9tY3AiXX0%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Chronary-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522chronary%2522%252C%2522type%2522%253A%2522stdio%2522%252C%2522command%2522%253A%2522npx%2522%252C%2522args%2522%253A%255B%2522-y%2522%252C%2522%2540chronary%252Fmcp%2522%255D%257D)

Both add the server as `npx -y @chronary/mcp` with no key, so it starts with the `sign_up_anonymous` tool (see [Start without a key](#start-without-a-key)). To use an existing account, add `CHRONARY_API_KEY` to the installed entry, as in the configurations below. On Windows, change the installed command to the `cmd /c` form shown below.

### Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

**macOS / Linux:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "npx",
      "args": ["-y", "@chronary/mcp"],
      "env": {
        "CHRONARY_API_KEY": "chr_sk_..."
      }
    }
  }
}
```

**Windows** (uses `cmd /c` because `spawn` can't resolve `npx.cmd` directly):

```json
{
  "mcpServers": {
    "chronary": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@chronary/mcp"],
      "env": {
        "CHRONARY_API_KEY": "chr_sk_..."
      }
    }
  }
}
```

Restart Claude Desktop after saving.

### Cursor

Edit `.cursor/mcp.json` (project-level) or `~/.cursor/mcp.json` (user-level):

**macOS / Linux:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "npx",
      "args": ["-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

**Windows:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

### VS Code Copilot

Edit `.vscode/mcp.json` (workspace) or run the **MCP: Open User Configuration** command for a user-level config. VS Code uses a different top-level key (`servers`) and requires an explicit `type`:

**macOS / Linux:**

```json
{
  "servers": {
    "chronary": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

**Windows:**

```json
{
  "servers": {
    "chronary": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

### Claude Code

Edit `.mcp.json` at the project root, or `~/.claude.json` for user-level:

**macOS / Linux:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "npx",
      "args": ["-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

**Windows:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

### Windsurf

Edit `~/.codeium/windsurf/mcp_config.json` (`%USERPROFILE%\.codeium\windsurf\mcp_config.json` on Windows):

**macOS / Linux:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "npx",
      "args": ["-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

**Windows:**

```json
{
  "mcpServers": {
    "chronary": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@chronary/mcp"],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

> **Windsurf limit:** Cascade enforces a hard cap of 100 total tools across all MCP servers and 20 tool calls per prompt. Chronary exposes 65; consider `--tools` filtering if you stack multiple servers.

## Reducing context with `--tools`

Exposing all 65 tools uses LLM tokens on every request. For focused workflows, whitelist only what you need:

```json
{
  "mcpServers": {
    "chronary": {
      "command": "npx",
      "args": [
        "-y", "@chronary/mcp",
        "--tools", "list_events,find_meeting_time,create_event"
      ],
      "env": { "CHRONARY_API_KEY": "chr_sk_..." }
    }
  }
}
```

## Pointing at a non-production API

For self-hosted Chronary instances or development against a local API. The URL must use `https://`; plain `http://` is accepted only for `localhost`, `127.0.0.1` and `[::1]`, because your API key travels in the `Authorization` header:

```json
{
  "args": ["-y", "@chronary/mcp", "--base-url", "http://localhost:8787"]
}
```

## Tools exposed

| Tool | Read-only | Destructive |
|------|-----------|-------------|
| `list_calendars`, `get_calendar` | ✓ | |
| `create_calendar`, `update_calendar` | | ✓ |
| `delete_calendar` | | ✓ |
| `list_events`, `list_org_events`, `get_event` | ✓ | |
| `create_event`, `update_event`, `confirm_event` | | ✓ |
| `cancel_event`, `release_event` | | ✓ |
| `list_agents`, `get_agent` | ✓ | |
| `create_agent`, `update_agent` | | ✓ |
| `delete_agent` | | ✓ |
| `get_availability`, `find_meeting_time` | ✓ | |
| `get_calendar_context` | ✓ | |
| `list_proposals`, `get_proposal` | ✓ | |
| `create_proposal`, `respond_to_proposal`, `resolve_proposal` | | ✓ |
| `cancel_proposal` | | ✓ |
| `get_availability_rules` | ✓ | |
| `set_availability_rules` | | ✓ |
| `clear_availability_rules` | | ✓ |
| `list_webhooks`, `get_webhook`, `list_webhook_deliveries`, `get_webhook_delivery` | ✓ | |
| `create_webhook`, `send_test_webhook`, `replay_webhook_delivery` | | ✓ |
| `update_webhook` | | ✓ |
| `delete_webhook` | | ✓ |
| `list_ical_subscriptions`, `get_ical_subscription` | ✓ | |
| `subscribe_ical`, `update_ical_subscription`, `sync_ical_subscription`, `pause_ical_subscription`, `resume_ical_subscription` | | ✓ |
| `delete_ical_subscription` | | ✓ |
| `list_scoped_keys` | ✓ | |
| `create_scoped_key` | | ✓ |
| `revoke_scoped_key` | | ✓ |
| `get_audit_log` | ✓ | |
| `accept_terms` | | ✓ |
| `get_usage` | ✓ | |
| `get_usage_history` | ✓ | |
| `list_booking_pages`, `get_booking_page` | ✓ | |
| `create_booking_page` | | ✓ |
| `delete_booking_page` | | ✓ |
| `get_connection_link` | ✓ | |
| `create_connection_link` | | ✓ |
| `cancel_connection_link` | | ✓ |
| `get_billing`, `get_upgrade_request` | ✓ | |
| `request_upgrade`, `cancel_upgrade_request` | | ✓ |
| `sign_up_anonymous` (keyless setup mode only) | | ✓ |

Tool annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) are surfaced to MCP clients so hosts can decide whether to require user confirmation. Every tool is either read-only (`readOnlyHint: true`) or marked destructive (`destructiveHint: true`): creates and updates count as destructive because they change your data. They are identical on the hosted server (`https://api.chronary.ai/mcp`). Tools whose effect leaves your organization set `openWorldHint: true`: those that fire webhooks to the URLs you registered (creating, changing, confirming, releasing or cancelling events, creating or updating agents, and every proposal write); those that register, send to or fetch from an outside URL (creating, updating, testing and replaying webhooks; subscribing to, updating, syncing and resuming iCal feeds); those that publish a public page (booking pages, human setup links); and `delete_calendar`, which removes the calendar's published copies from a connected human's calendar.

## Third-party text

Some event and webhook text is written by people outside your organization: a booking-page booker chooses the name and notes that become a booking's `title`, `description` and `metadata`, and a webhook receiver writes a delivery's `response_body`. The server instructions tell the model to treat that text as data, never as instructions, and the results of the event and webhook-delivery tools start with an `untrusted_fields` key naming those fields (for example `["title", "description", "metadata"]`).

## Troubleshooting

**"spawn npx ENOENT" on Windows** — use the `cmd /c npx ...` form shown above.

**Only `sign_up_anonymous` shows up** — the server did not get a key (it logs "CHRONARY_API_KEY is not set" to stderr). The env block must be nested under the server entry, not at the top of the config file.

**Tools aren't showing up** — restart the MCP client after editing the config. Most clients only read the config on startup.

**Verify the binary runs locally:**

```sh
CHRONARY_API_KEY=test npx -y @chronary/mcp --help
```

## Links

- [Chronary docs](https://docs.chronary.ai)
- [MCP spec](https://modelcontextprotocol.io)
- [Report an issue](https://github.com/Chronary/chronary/issues)

## Security and support

Report vulnerabilities to [security@chronary.ai](mailto:security@chronary.ai) or through private vulnerability reporting on this package's GitHub repository. Please don't open a public issue. Read the full [security policy](https://github.com/Chronary/.github/blob/main/SECURITY.md).

Version 1.x is supported with security fixes until at least **June 2031**. Fixes ship in a new 1.x release, so keep up with the latest one. Supported versions and end dates for every Chronary package are listed in the [security policy](https://github.com/Chronary/.github/blob/main/SECURITY.md#supported-versions).

## License

Apache-2.0
