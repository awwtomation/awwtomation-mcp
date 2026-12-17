# Awwtomation MCP

One hosted MCP server URL for 400+ business tools: Shopify, HubSpot, Stripe, Google Analytics, Notion, Slack and more. Sign in with OAuth. Every connection starts read-only.

```
https://app.awwtomation.com/mcp
```

[Website](https://awwtomation.com/) · [All MCP servers](https://awwtomation.com/mcp-servers/) · [Docs](https://docs.awwtomation.com/docs/) · [Official MCP Registry: io.github.prakh-yat/awwtomation](https://registry.modelcontextprotocol.io/v0/servers?search=awwtomation)

This repository holds setup instructions. The server is hosted, so there is nothing to install or run.

## How it works

1. Sign up at [app.awwtomation.com](https://app.awwtomation.com/signup) and connect the tools you use.
2. Add the URL above to your AI client.
3. Sign in with OAuth and tick which connections that client may reach.

Write tools stay off until an owner turns them on. Credentials stay on Awwtomation's servers and are never sent to the AI client.

## Add it to your AI client

### Claude Code

```bash
claude mcp add --transport http awwtomation https://app.awwtomation.com/mcp
```

Start Claude Code and run `/mcp` to sign in. Add `--scope user` to use it in every project. [Full guide](https://awwtomation.com/ai-clients/claude-code/)

### Claude (web and desktop)

Customize, then Connectors, then Add custom connector, and paste the URL. [Full guide](https://awwtomation.com/ai-clients/claude-connectors/)

### ChatGPT

Go to Plugins on chatgpt.com, select the plus button, then Add custom MCP server. Enter the URL and choose OAuth. Full MCP access is available on Business, Enterprise and Edu plans. [Full guide](https://awwtomation.com/ai-clients/chatgpt/)

### Codex

```bash
codex mcp add awwtomation --url https://app.awwtomation.com/mcp
codex mcp login awwtomation
```

[Full guide](https://awwtomation.com/ai-clients/codex/)

### Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` for one project. Then open Customize, click MCPs and follow the sign-in prompts.

```json
{
  "mcpServers": {
    "awwtomation": { "url": "https://app.awwtomation.com/mcp" }
  }
}
```

[Full guide](https://awwtomation.com/ai-clients/cursor/)

## Popular connections

[Shopify](https://awwtomation.com/mcp-servers/shopify/) · [HubSpot](https://awwtomation.com/mcp-servers/hubspot/) · [Stripe](https://awwtomation.com/mcp-servers/stripe/) · [Google Analytics 4](https://awwtomation.com/mcp-servers/google-analytics-4/) · [Slack](https://awwtomation.com/mcp-servers/slack/) · [Notion](https://awwtomation.com/mcp-servers/notion/) · [Supabase](https://awwtomation.com/mcp-servers/supabase/) · [Linear](https://awwtomation.com/mcp-servers/linear/) · [PostHog](https://awwtomation.com/mcp-servers/posthog/) · [MailerLite](https://awwtomation.com/mcp-servers/mailerlite/) · [Meta Ads](https://awwtomation.com/mcp-servers/meta-ads/) · [Google Ads](https://awwtomation.com/mcp-servers/google-ads/)

## Plans

The free Common plan includes two read-only connections. Paid plans start at $39 a month. Tool calls are not metered. See [pricing](https://awwtomation.com/pricing/).

## Support

support@awwtomation.com
