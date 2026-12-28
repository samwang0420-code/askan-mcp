# Publishing to the Official MCP Registry

These steps publish the five ASKAN channel servers to the official MCP Registry (`registry.modelcontextprotocol.io`). GitHub's MCP Registry (`github.com/mcp`) is curated separately and requires a follow-up request after the official registry entries are active.

## Automated publishing (configured)

This repository includes `.github/workflows/publish-mcp.yml`, which publishes all five servers using GitHub Actions OIDC (`id-token: write`) without a local GitHub login or PAT. Trigger it from **Actions → Publish to MCP Registry → Run workflow** or by pushing a `v*` tag. Pin `MCP_PUBLISHER_VERSION` deliberately when upgrading the workflow.

## Prerequisites

1. Create an empty public GitHub repository named `askan-mcp` under `samwang0420-code`, then push this folder:

   ```bash
   git init
   git add .
   git commit -m "Add ASKAN MCP server metadata and documentation"
   git branch -M main
   git remote add origin git@github.com:samwang0420-code/askan-mcp.git
   git push -u origin main
   ```

   The repository must be public at `https://github.com/samwang0420-code/askan-mcp` with a visible `LICENSE`.

2. Install the publisher CLI:

   ```bash
   brew install mcp-publisher
   # or download the release binary for your platform
   ```

3. Authenticate with the GitHub account that owns the `samwang0420-code` namespace:

   ```bash
   mcp-publisher login github
   ```

   Follow the device-flow prompt at `https://github.com/login/device`.

## Validate and publish each server

`mcp-publisher` reads `server.json` from the current directory. Run the commands from each server directory:

```bash
for channel in seo search social ecommerce knowledge; do
  (cd "servers/$channel" && mcp-publisher validate && mcp-publisher publish)
done
```

The registry name in each file must stay in the `io.github.samwang0420-code/<name>` format because GitHub authentication grants that namespace. Published versions are immutable; bump `version` in `server.json` before publishing a new release.

## Verify official registry entries

```bash
for name in askan-seo askan-search askan-social askan-ecommerce askan-knowledge; do
  curl -sS "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.samwang0420-code/$name" \
    | python3 -c 'import json,sys; d=json.load(sys.stdin); print([(s["server"]["name"], s["server"]["version"], s["_meta"]["io.modelcontextprotocol.registry/official"]["status"], s["_meta"]["io.modelcontextprotocol.registry/official"]["isLatest"]) for s in d.get("servers", [])])'
done
```

Each entry should show `active` and `isLatest: true`.

## Request inclusion in GitHub's MCP Registry

GitHub's registry is manually curated. After the official entries are live, email **partnerships@github.com** with:

- Official registry names and version
- Public repository URL (`https://github.com/samwang0420-code/askan-mcp`)
- Endpoint URLs and transport (`streamable-http`)
- Authentication method (Bearer API key; no OAuth)
- License (MIT for repository contents; hosted service proprietary)
- Short description of what each server does
- Tool catalog / docs URL (`https://askan.top/mcps`)

Do not post inclusion requests in `github/github-mcp-server` issues or discussions; maintainers redirect those requests to the official blog process above.