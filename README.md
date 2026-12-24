# AllStackd agent mail plugin

Email for your AI agents on AWS. Bring any agent (Claude, ChatGPT, Hermes, OpenClaw, Cursor, Codex or your own); each one gets its own inbox inside **your** AWS account: mail arrives through Amazon SES into your S3 bucket, the agent reads it and drafts replies through MCP, and **nothing is sent until a person approves it**. AllStackd stores only the metadata of agent mail; message bodies stay in your AWS account.

This repository is the public **connector pack**: manifests, skills and MCP client configuration that point at the hosted service. It is not the product source.

**Product:** [allstackd.com](https://allstackd.com) · **Guides:** [allstackd.com/guides](https://allstackd.com/guides) · **Docs:** [allstackd.com/docs](https://allstackd.com/docs) · **Security:** [allstackd.com/security](https://allstackd.com/security) · **Support:** support@allstackd.com

## What the agent can do

| Tool | Purpose |
|------|---------|
| `list_inboxes`, `list_threads`, `get_thread` | See inboxes and conversations (metadata only) |
| `read_message`, `read_attachment`, `get_attachment_link` | Read a message body or an attachment, always as untrusted content |
| `draft_reply`, `draft_message`, `forward_message` | Write a reply, a new email or a forward as a draft. Nothing is sent |
| `request_send`, `get_draft_status`, `cancel_draft` | Ask for approval, check the real status, withdraw |
| `update_thread` | Close, reopen or label a thread |
| `create_inbox` | Create an inbox on your agent subdomain |
| `list_audience`, `create_broadcast`, `request_broadcast_approval` | Prepare a newsletter or service notice for people who signed up; one person approves the whole send |
| `get_broadcast`, `list_broadcasts`, `cancel_broadcast` | Results, and withdrawing a broadcast. One that a person approved is only paused |
| `list_projects`, `list_domains`, `get_usage` | Projects, sender domains and daily counts |
| `get_ses_health` | SES sandbox state, findings, whether sending is paused |

Broadcasts need the `broadcast:draft` permission on the key, and Builder or Team.

An agent can never approve its own draft or broadcast, change a policy or switch off the kill switch. A person approves in the dashboard or through a single-use link.

## Install matrix

| Client | Auth | How |
|--------|------|-----|
| **Claude** (claude.ai, Claude Code) | OAuth | Connectors directory listing, or `claude mcp add --transport http allstackd https://allstackd.com/mcp`. See [examples/claude-code.md](./examples/claude-code.md) |
| **ChatGPT / Codex** | OAuth | Custom connector in Developer Mode, `https://allstackd.com/mcp`. See [examples/chatgpt-dots.md](./examples/chatgpt-dots.md) |
| **Cursor** | API key | [examples/cursor-mcp.json](./examples/cursor-mcp.json) with `ALLSTACKD_API_KEY` |
| **Grok Build / Grok Bot** | API key | `grok mcp add --transport http allstackd https://allstackd.com/api/mcp`. See [examples/grok-bot.md](./examples/grok-bot.md) |
| **Muse Code** | API key | [examples/muse-code-settings.json](./examples/muse-code-settings.json) |
| **Antigravity CLI** | API key | `agy plugin install "$(pwd)/allstackd-plugin/antigravity"` after cloning. See [antigravity/README.md](./antigravity/README.md) |
| **Amazon Bedrock AgentCore** | API key | Runtime MCP client or Gateway OpenAPI target: [examples/agentcore-gateway.md](./examples/agentcore-gateway.md) |
| **Strands Agents** | API key | [examples/strands_agent.py](./examples/strands_agent.py) |
| **Your own server** | Webhook + API | [examples/webhook-to-agent.ts](./examples/webhook-to-agent.ts) |

Create keys under Dashboard → API keys. Prefer an **agent key** limited to one inbox. Never commit keys.

## Requirements

An AllStackd account, an AWS account, an active AWS connection, agent mail enabled on a subdomain and at least one inbox. The Free plan needs no card and has no end date: one inbox and 200 messages a month, received and sent together, with a person approving every email. Builder (€19 a month) and Team (€49 a month) add more inboxes and volume, automatic sending to people you allow, the Email API and broadcasts. Paid plans are charged from the day you upgrade. AWS bills receiving, storage and sending to your own account.

AllStackd is not for cold email or purchased lists. Newsletters go only to people who signed up, and only after a person approves.

## Marketplace status

| Surface | Status |
|---------|--------|
| Cursor | Listed for the earlier SES version; update to 0.2.0 pending |
| Claude Connectors | Listed for the earlier SES version; update to 0.2.0 pending |
| Grok Build | [xai-org/plugin-marketplace#1069](https://github.com/xai-org/plugin-marketplace/pull/1069) open, update to 0.2.0 pending |
| ChatGPT / Codex | Directory submission parked; works as a custom connector |
| Antigravity CLI | Path install |

## What is inside

| Path | Purpose |
|------|---------|
| `plugin.json`, `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/` | Manifests, all at version 0.2.0 |
| `.mcp.json`, `mcp.json` | Remote MCP client config (OAuth URL `https://allstackd.com/mcp`) |
| `skills/allstackd-agent-mail/` | Skill: receive, read, draft, request approval, with the hard rules |
| `skills/allstackd-inbox-triage/` | Skill: scheduled morning triage |
| `antigravity/` | Installable Antigravity plugin folder |
| `examples/` | Client configuration and sample code |
| `listing.md`, `submissions/` | Listing copy, test prompts and per-vendor checklists |

## License

This connector pack: MIT, see [LICENSE](./LICENSE). The MIT license does not cover the AllStackd service, API or MCP server, which are proprietary and governed by [allstackd.com/terms](https://allstackd.com/terms).
