# Single-File CLI & REST API for Multi-Platform Social Media Scheduling (Zero-Dependency `zhitong.mjs` + Hosted MCP)

Most developer-focused social media schedulers force you into one of two extremes:
- **Heavy self-hosted stacks** (Docker Compose + Postgres + Redis + your own YouTube/TikTok/Meta developer apps), or
- **Bloated npm global CLIs** with dozens of dependencies just to send a scheduled post from CI or a terminal agent.

**[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** takes a lighter path: a **single-file, zero-dependency CLI (`zhitong.mjs`)**, a clean **OpenAPI REST API**, and a **hosted Streamable HTTP MCP server** — all backed by **official platform APIs** across 15 social networks.

---

## Supported Platforms (Official APIs)

One unified workflow covers:
- **Video**: YouTube, TikTok (drafts), Vimeo
- **Visual & Mainstream**: Instagram (Feed/Reels/Carousels), Facebook Pages, Pinterest
- **Text & Developer Networks**: X (Twitter), Threads, LinkedIn, Bluesky, Mastodon, Tumblr
- **Channels & Communities**: Telegram, Telegraph, Discord

---

## 1. Zero-Dependency Single-File CLI (`zhitong.mjs`)

For shell scripts, cron jobs, GitHub Actions, and local automation pipelines, you do not need to install a heavy package tree. Download the single-file Node.js CLI directly from:

```text
https://app.xingyuzhitong.com/agent/zhitong.mjs
```

```bash
curl -fsSL https://app.xingyuzhitong.com/agent/zhitong.mjs -o zhitong.mjs
node zhitong.mjs --help
```

Pair it with your workspace API credentials from **[app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)** (REST API access is available on paid plans; a free tier is available for web & MCP evaluation — see [Pricing](https://app.xingyuzhitong.com/pricing)).

### Typical CI / Release Automation Use Cases
- **Post-release announcements**: Trigger a GitHub Action on tag push to draft or schedule release notes to X, Threads, LinkedIn, Bluesky, Mastodon, Telegram, and Discord.
- **Video pipeline handoff**: After rendering a short-form clip locally, upload once and fan out to YouTube Shorts, TikTok drafts, and Instagram Reels with per-account titles and disclosures.
- **Deterministic pre-flight checks**: Validate payloads with `dryRun` before scheduling so malformed captions or missing platform fields fail fast in CI instead of failing mid-publish.

---

## 2. OpenAPI REST API

Need to call the publishing engine from Python, Go, Rust, or TypeScript without a CLI wrapper? Fetch the live OpenAPI specification:

- **OpenAPI Spec (EN)**: `https://app.xingyuzhitong.com/api/agent/v1/openapi.json?lang=en`
- **Developer Quick Start**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)

Because Content Distributor manages OAuth token refresh, resumable video uploads, and official platform API handshakes centrally, your script only sends one normalized request with optional `accountOverrides` per target channel.

---

## 3. Dual-Mode with Hosted Streamable HTTP MCP

When you want conversational drafting and scheduling inside **Claude Code**, **Codex**, **Claude Desktop**, or **Cursor**, connect the same workspace via the hosted remote MCP server (`https://app.xingyuzhitong.com/api/agent/mcp`, OAuth 2.1):

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# Codex
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

---

## Summary Comparison

| Approach | Local Server / Docker? | Official Platform APIs? | Best For |
|---|---|---|---|
| Self-hosted suites (e.g. Postiz) | Yes (Docker + DB + own OAuth apps) | Requires your own app reviews | Full self-hosting control |
| **Content Distributor (`zhitong.mjs` + REST + MCP)** | **No** (single file + hosted OAuth) | **Yes (15 platforms)** | Solo creators, indie hackers, CI pipelines & AI coding agents |

---

## Links

- Workbench: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- Product & Platforms: [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- Pricing: [https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- Developers & API Docs: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- Agent Plugins & Guides: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
