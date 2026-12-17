# HeyRank MCP server

[HeyRank](https://www.heyrank.app) is an AI SEO agent that reads your Google
Search Console data and returns page-level fixes. This repository lists its
remote MCP server for MCP clients and registries. The server itself is hosted;
there is nothing to install or run.

- Endpoint: `https://www.heyrank.app/api/mcp` (streamable HTTP)
- Auth: OAuth sign-in, or an API key from the HeyRank app as `Authorization: Bearer <key>`
- Docs: https://www.heyrank.app/mcp
- Free plan: 1 site and 10 agent messages, no credit card

## Tools

- `list_sites`, `get_site`: sites in your HeyRank workspace
- `gsc_performance_summary`, `gsc_top_queries`, `gsc_top_pages`: Search Console clicks, impressions, CTR and positions
- `send_message`: ask the HeyRank SEO agent a question about your site
- `list_actions`, `get_action`, `create_action`, `update_action`: your SEO task queue
- `list_content_calendar`, `get_calendar_article`, `mark_calendar_article_published`: your content calendar

## Setup

**Claude Code**

```bash
claude mcp add --transport http --scope user heyrank https://www.heyrank.app/api/mcp
```

**Cursor, Windsurf and other clients** (`mcp.json`)

```json
{
  "mcpServers": {
    "heyrank": { "url": "https://www.heyrank.app/api/mcp" }
  }
}
```

**Claude.ai and ChatGPT**: add a custom connector with the URL
`https://www.heyrank.app/api/mcp` and sign in with your HeyRank account.

## Files in this repository

| File                                      | Read by                                                           |
| ----------------------------------------- | ----------------------------------------------------------------- |
| `server.json`                             | Official MCP Registry, then GitHub MCP Registry, PulseMCP, Glama  |
| `glama.json`                              | Glama ownership claim, awesome-mcp-servers CI                     |
| `.mcp.json`, `.claude-plugin/plugin.json` | Claude Code plugin directories                                    |
| `.cursor-plugin/plugin.json`              | Cursor Marketplace, cursor.directory                              |
| `gemini-extension.json`                   | Gemini CLI Extensions gallery (repo topic `gemini-cli-extension`) |
| `SKILL.md`                                | skills.sh, ClawHub, MCP Market                                    |

## License

MIT for the files in this repository. Use of the HeyRank service is covered
by its [terms](https://www.heyrank.app/terms).
