# svexl-mcp
Comment on live work. Your AI fixes it.
# Svexl MCP

Comment on live work. Your AI fixes it.

Svexl lets clients and teammates leave comments right on live websites, apps, decks and videos, pinned to the exact spot. The Svexl MCP server lets your AI assistant read those comments with the page, element, styles, screen size and a screenshot attached. The AI fixes the work in the right place, replies in the thread and publishes a new version.

Works with Claude, Claude Code, ChatGPT, Codex, Cursor, Cline, Gemini CLI, VS Code and any MCP client.

## Server URL

```
https://svexl.io/mcp
```

Transport: Streamable HTTP.

## Install

**Claude Code**

```
claude mcp add --transport http svexl https://svexl.io/mcp
```

**Cursor, Cline, VS Code and other MCP clients**

```json
{
  "mcpServers": {
    "svexl": {
      "url": "https://svexl.io/mcp"
    }
  }
}
```

## Example prompts

- Show me all open comments on my homepage and fix them.
- Read the client's comments on the pricing page and reply in each thread when done.
- Publish a new version after applying the comments on the mobile layout.

## Links

- Website: https://svexl.io
- Docs: https://svexl.io/docs

## Pricing

Free plan available. Reviewers always comment for free. See https://svexl.io/pricing
