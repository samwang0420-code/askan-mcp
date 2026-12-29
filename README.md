# ASKAN MCP Servers

Metadata, Hermes Agent plugin files, and documentation for the hosted **ASKAN** Model Context Protocol (MCP) servers.

ASKAN provides focused research tools with transparent per-call pricing for SEO & GEO, Search & SERP, Social & Media, E-commerce, and Knowledge & Data. Every endpoint uses the **Streamable HTTP** transport and authenticates with an ASKAN workspace API key.

- Website: https://askan.top
- Tool catalog: https://askan.top/mcps
- Transport: `streamable-http`
- Auth header: `Authorization: Bearer <ASKAN_API_KEY>`
- Get a key: https://askan.top → **Console → Keys**

## Install in Hermes Agent

This repository is an Agent Plugins v1 package (`plugin.json` + `mcp.json` + one skill) that connects Hermes to the five hosted ASKAN MCP servers.

From the Hermes Marketplace, install the catalog entry:

```bash
hermes plugins install askan-mcp --enable
```

Or install directly from this repository:

```bash
hermes plugins install samwang0420-code/askan-mcp --no-enable
hermes plugins enable askan-mcp
```

On first install Hermes prompts for `ASKAN_API_KEY`. If you already have a key in `~/.hermes/.env`, it skips the prompt. To set it later:

```bash
hermes config set ASKAN_API_KEY <your ASKAN workspace key>
```

Then start a new session (or run `/reload mcp`). Tools are namespaced by server, for example `mcp__askan-seo__seo_keyword_metrics` and `mcp__askan-social__find_social_profiles`.

All five servers are marked `untrusted` inside Hermes because tool calls can spend ASKAN account credits. Hermes asks for approval before each non-read-only tool call and fails closed in unattended runs.

### What Hermes connects to — and what it sends

- `https://mcp.askan.top/seo/mcp` — 26 SEO & GEO tools
- `https://mcp.askan.top/search/mcp` — 11 search tools
- `https://mcp.askan.top/social/mcp` — 28 social tools
- `https://mcp.askan.top/ecommerce/mcp` — 13 e-commerce tools
- `https://mcp.askan.top/knowledge/mcp` — 39 knowledge tools

That is 117 tools in total. The 11-tool core endpoint at `https://mcp.askan.top/mcp` remains available for existing integrations and manual `hermes mcp add` setups, but is not bundled in this package.

**Disclosure:** This is a hosted-only connector with no local code, shell commands, background processes, files written, or telemetry. Every tool call goes to `mcp.askan.top`, and ASKAN forwards queries to third-party data providers; inputs and returned data also reach the user's model provider through the session. The tool list comes from the hosted server at run time and is not covered by the repository's pinned commit. Tool calls can consume paid ASKAN credits; failed or empty calls are free. The API key is stored by Hermes as `ASKAN_API_KEY` and sent only as an `Authorization: Bearer` header to `mcp.askan.top`.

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