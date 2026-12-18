# Cuelore MCP server

[Cuelore](https://cuelore.com) is a private library for design references: UI screenshots, websites and app flows. Its MCP server lets Claude, Cursor and other AI tools search your saved references by look, layout and mood, and look at the images, before they write code.

| | |
| --- | --- |
| Server URL | `https://cuelore.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1. Your tool registers itself and sends you to Cuelore to sign in and approve. You never paste a key. |
| Account | Free to start at [cuelore.com](https://cuelore.com) |

Works with Claude, ChatGPT, Gemini, Cursor, VS Code, Lovable, Bolt, Figma Make, Windsurf, Zed and any tool that supports remote MCP servers.

## Claude Code

```bash
claude mcp add --transport http cuelore https://cuelore.com/mcp
```

Then run `/mcp` in Claude Code, choose Cuelore and sign in.

## Claude Desktop and claude.ai

One click: open [Cuelore in Claude's connector directory](https://claude.ai/directory/cuelore), press Connect and sign in.

Or add it by address:

1. Open Settings, then Connectors.
2. Choose Add custom connector and paste `https://cuelore.com/mcp`.
3. Sign in to Cuelore and approve.

There is also a free Claude skill, [Design from my references](https://github.com/nowela-org/cuelore-skills): Claude picks the right board, reads its style guide and designs from it.

## Cursor

One click: [add Cuelore to Cursor](https://cursor.com/install-mcp?name=cuelore&config=eyJ1cmwiOiJodHRwczovL2N1ZWxvcmUuY29tL21jcCJ9), press Install, then Connect, and sign in.

Or add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "cuelore": {
      "url": "https://cuelore.com/mcp"
    }
  }
}
```

## Lovable

1. Open Settings, then Connectors.
2. Add a custom MCP server with `https://cuelore.com/mcp` and press Add & authorize.
3. Sign in to Cuelore and approve.

## Figma Make

1. In a Make file, open Add context, Connectors, then Manage.
2. Choose Create, name it Cuelore and paste `https://cuelore.com/mcp`.
3. Press Connect, sign in to Cuelore and approve.

Custom connectors need a paid Figma plan.

## Other tools

Add a remote MCP server with the address `https://cuelore.com/mcp`, then connect and sign in. Setup for ChatGPT, Gemini, VS Code, Bolt, Windsurf and Zed is on the [setup page](https://cuelore.com/docs/ai).

## Tools

| Tool | Access | What it does |
| --- | --- | --- |
| `search_inspiration` | Read | Searches your saves by meaning, look and the words on them, with filters for category, industry, tag, colour and board. Given an item id, it finds references that look like that one. |
| `get_item` | Read | One reference in full: the image (or a video's frames), description, what is worth borrowing, colours, type, tags and similar items. |
| `list_library` | Read | What the library holds: categories, industries, tags, boards and saves with several images, with counts. |
| `get_collection` | Read | Everything on one board, or every image of one save. |
| `get_style_guide` | Read | A board as a style guide: its colours with roles as CSS variables, type, mood and what to borrow. |
| `add_item` | Write (Pro) | Saves a link or image to your library. |
| `update_item` | Write (Pro) | Changes the title, note, tags, category or boards of a save. |
| `delete_item` | Write (Pro) | Removes a save from your library. |

## Try it

```
Find a calm pricing page in my Cuelore library.
```

```
Design this settings screen using my saved dark dashboards as reference.
```

```
Show me more like item 42.
```

## Glama listing

[![Cuelore MCP connector](https://glama.ai/mcp/connectors/com.cuelore/cuelore/badges/score.svg)](https://glama.ai/mcp/connectors/com.cuelore/cuelore)

Cuelore is listed on Glama as a [connector](https://glama.ai/mcp/connectors/com.cuelore/cuelore), where you can browse the tools and the quality score. It is also in the [official MCP Registry](https://registry.modelcontextprotocol.io/?search=com.cuelore) as `com.cuelore/cuelore`.

## Links

- Website: https://cuelore.com
- Setup guide for every tool: https://cuelore.com/docs/ai
- Claude skills: https://github.com/nowela-org/cuelore-skills

## About this repository

This repository documents the hosted Cuelore MCP server. The server itself runs at `https://cuelore.com/mcp`; there is nothing to install locally. Registry metadata is in [`server.json`](server.json).
