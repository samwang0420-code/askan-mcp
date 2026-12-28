# ASKAN MCP Servers

Metadata and documentation for the hosted **ASKAN** Model Context Protocol (MCP) servers.

ASKAN provides focused, fixed-price research tools for SEO & GEO, Search & SERP, Social & Media, E-commerce, and Knowledge & Data. Every endpoint uses the **Streamable HTTP** transport and authenticates with an ASKAN workspace API key.

- Website: https://askan.top
- Tool catalog: https://askan.top/mcps
- Transport: `streamable-http`
- Auth header: `Authorization: Bearer <ASKAN_API_KEY>`
- Get a key: https://askan.top → **Console → Keys**

## Server endpoints

| Server | Registry name | Endpoint | Tools |
| --- | --- | --- | ---: |
| SEO & GEO | `io.github.samwang0420-code/askan-seo` | `https://mcp.askan.top/seo/mcp` | 26 |
| Search & SERP | `io.github.samwang0420-code/askan-search` | `https://mcp.askan.top/search/mcp` | 11 |
| Social & Media | `io.github.samwang0420-code/askan-social` | `https://mcp.askan.top/social/mcp` | 28 |
| E-commerce | `io.github.samwang0420-code/askan-ecommerce` | `https://mcp.askan.top/ecommerce/mcp` | 13 |
| Knowledge & Data | `io.github.samwang0420-code/askan-knowledge` | `https://mcp.askan.top/knowledge/mcp` | 39 |

Each channel is a standalone MCP server so clients can load only the tools relevant to a task. A combined catalog of 117 tools is available when all five channels are connected; a tool temporarily paused upstream is omitted from `tools/list` until it is restored.

An older combined endpoint remains available at `https://mcp.askan.top/mcp` for existing integrations. New setups should use the five channel endpoints above.

## What each server does

### SEO & GEO — 26 tools

Keyword metrics and keyword ideas, domain organic overview, competitor keyword gap, backlink profile and individual backlinks, link opportunities, similar sites, traffic breakdown, technology detection, ranked keywords, top pages, site URL inventory, page crawl audit, and beta AI-answer visibility checks across major AI search engines. Includes four one-call research bundles.

### Search & SERP — 11 tools

Web search across multiple engines, global news search, Google Trends, query suggestions, image and video search, and webpage screenshots.

### Social & Media — 28 tools

Cross-platform social profiles, posts, comments, user activity, post engagement, hashtags, communities, similar accounts, keyword demand, creator discovery and ranking, commercial content, contact discovery, live streams, and Douyin index / danmaku data.

### E-commerce — 13 tools

Product search and details, product offers, deals, reviews, marketplace bestsellers, seller profiles, category browsing, product suggestions, and affiliate discovery.

### Knowledge & Data — 39 tools

Local business and place research, property listings, jobs and employers, Trustpilot and software reviews, GitHub repository and developer data, and graded collectible card data.

Most tools have a fixed per-call price and some scale with requested parameters; each tool description in `tools/list` states its exact price and included steps. Pricing starts at $0.01 per successful non-empty result; failed or empty calls are free.

## Client configuration

### Cursor

```json
{
  "mcpServers": {
    "askan-seo": {
      "url": "https://mcp.askan.top/seo/mcp",
      "headers": { "Authorization": "Bearer <ASKAN_API_KEY>" }
    }
  }
}
```

Add entries for the other channels with their URLs and the same header when needed.

### Claude Code

```bash
claude mcp add --transport http --scope user askan-seo \
  https://mcp.askan.top/seo/mcp \
  --header "Authorization: Bearer <ASKAN_API_KEY>"
```

### Codex

```toml
[mcp_servers.askan-seo]
url = "https://mcp.askan.top/seo/mcp"
http_headers = { Authorization = "Bearer <ASKAN_API_KEY>" }
```

### Clients that only support stdio

```json
{
  "mcpServers": {
    "askan-seo": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.askan.top/seo/mcp",
        "--header",
        "Authorization: Bearer <ASKAN_API_KEY>"
      ]
    }
  }
}
```

## Verification

Call `tools/list` with the `Authorization` header. A healthy installation returns all tools for the connected channel (26 / 11 / 28 / 13 / 39). For example, with Claude Code:

```bash
claude mcp list
```

Keep API keys private. Never commit a key or paste it into an issue.

## Registry metadata

The `servers/` directory contains the MCP Registry `server.json` metadata for each channel:

```text
servers/seo/server.json
servers/search/server.json
servers/social/server.json
servers/ecommerce/server.json
servers/knowledge/server.json
```

See [PUBLISHING.md](PUBLISHING.md) for validation and publication steps.

## Security

See [SECURITY.md](SECURITY.md). Report vulnerabilities privately through GitHub Security Advisories rather than public issues.

## License

The documentation and registry metadata in this repository are licensed under the MIT License; see [LICENSE](LICENSE). The hosted ASKAN service and its API remain subject to ASKAN's service terms.