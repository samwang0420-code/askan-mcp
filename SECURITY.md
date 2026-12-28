# Security Policy

## Scope

This repository contains documentation and registry metadata for the hosted ASKAN MCP servers at `https://mcp.askan.top`. It does not contain server source code or customer data.

## Reporting a vulnerability

Please report security issues privately using GitHub Security Advisories on this repository. Do not open a public issue for vulnerabilities and do not include API keys, account identifiers, or other sensitive data in any report or public issue.

We aim to acknowledge reports within 5 business days.

## API keys

ASKAN MCP endpoints use a workspace API key sent as `Authorization: Bearer <ASKAN_API_KEY>`. Treat keys like passwords:

- Store keys in a secret manager or local client configuration, not in repositories.
- Use a separate key per integration when possible.
- Revoke and rotate a key immediately if it is exposed.

## Data handling

Tools return public web, social, search, and marketplace research data. Failed or empty calls are not billed. The hosted service and its data handling are governed by ASKAN's service terms at https://askan.top.