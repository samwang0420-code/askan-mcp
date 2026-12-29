---
name: askan
description: Use ASKAN's hosted MCP servers for SEO & GEO diagnostics, web/SERP research, social media research, e-commerce research, and knowledge data (local businesses, jobs, reviews, GitHub, graded cards). Use when the user asks for keyword metrics, backlinks, competitor SEO, AI-answer visibility, cross-platform social profiles/posts, product or marketplace research, or company/job/review data. Tools make paid upstream calls; state the tool price before running expensive calls when it matters, and do not invent prices or results.
---

# ASKAN research workflow

ASKAN exposes five hosted MCP servers in this package:

- `askan-seo`: keywords, domain traffic, backlinks, competitor gaps, ranked keywords, top pages, site audits, AI-answer visibility.
- `askan-search`: web and news search, Google Trends, query suggestions, image/video search, webpage screenshots.
- `askan-social`: profiles, posts, comments, user activity, engagement, hashtags, communities, creators, live streams, Douyin data.
- `askan-ecommerce`: product search/details, offers, reviews, bestsellers, sellers, categories, affiliates.
- `askan-knowledge`: local businesses/places, properties, jobs and employers, Trustpilot and software reviews, GitHub, graded cards.

## Working rules

1. Choose the smallest server that fits the question; inspect tool descriptions for required inputs, coverage, and exact price.
2. Prefer one bundle tool when the user wants a multi-step report and the bundle covers the needed inputs; otherwise chain focused tools.
3. Paid calls should be intentional. If a call may be expensive or the user is exploring, explain the price and expected value first. Empty or failed calls are free per ASKAN's pricing.
4. Present findings as structured summaries with concrete numbers, URLs, and dates when returned. Never fabricate data or fill gaps from assumption.
5. If a tool returns a partial or paused state, say what is missing rather than retrying blindly. Offer the nearest supported source instead of inventing coverage.
6. Do not ask the user to paste their API key into chat. It is configured in Hermes as `ASKAN_API_KEY`.