---
name: heyrank-seo
description: Use HeyRank to answer SEO questions about a website from its real Google Search Console data, list page-level fixes, track SEO tasks and manage a content calendar. Use when the user asks why traffic changed, which queries or pages to improve, what to fix first, or what to write next.
---

# HeyRank SEO

HeyRank is an AI SEO agent. Its remote MCP server gives you the user's own
Google Search Console data and an SEO agent that already knows their site.

## Connect

- Endpoint: `https://www.heyrank.app/api/mcp` (streamable HTTP)
- Auth: OAuth sign-in, or a HeyRank API key sent as `Authorization: Bearer <key>`
- Free plan: 1 site, 10 agent messages. Docs: https://www.heyrank.app/mcp

## Tools

| Tool                                                                               | Use it to                                                                                  |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `list_sites`, `get_site`                                                           | Find the site the user means. Start here.                                                  |
| `gsc_performance_summary`                                                          | Clicks, impressions, CTR and position for a period.                                        |
| `gsc_top_queries`, `gsc_top_pages`                                                 | Top queries and pages from Search Console.                                                 |
| `send_message`                                                                     | Ask the HeyRank agent a full SEO question about the site. Slower, uses one message credit. |
| `list_actions`, `get_action`, `create_action`, `update_action`                     | Read and update the site's SEO task queue.                                                 |
| `list_content_calendar`, `get_calendar_article`, `mark_calendar_article_published` | Plan, read and close out articles.                                                         |

## Workflow

1. Call `list_sites` and pick the site by domain.
2. For numbers, use the `gsc_*` tools first. They are fast and cost nothing.
3. For a diagnosis or a plan ("why did traffic drop", "what should I fix first"),
   call `send_message` with the question.
4. When the user agrees to a fix, record it with `create_action`, and mark it
   done with `update_action` once it ships.

## Rules

- Quote Search Console numbers as they come back. Do not estimate traffic.
- Search Console data lags about two days; say so when the user asks about today.
- `send_message` spends one of the user's message credits; do not call it in a loop.
