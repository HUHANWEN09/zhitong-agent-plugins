# Publer & Metricool Alternative for AI Workflows: Official API Publishing Across 15 Platforms via Hosted MCP

Creators and marketing teams often start with **Publer** or **Metricool** because both offer clean visual calendars and broad platform coverage. However, as soon as you try to connect **Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Devin Desktop** (formerly Windsurf), **Claude Desktop**, or an automated CI release pipeline to your social accounts, browser-first schedulers run into friction:

- No native **hosted Streamable HTTP MCP server** with server-side `dryRun` preflight validation;
- Limited scriptability for developer release workflows (single-file CLI / clean OpenAPI REST API);
- Extra clicks needed to adapt one video or changelog across both mainstream video feeds and developer/community networks like **Bluesky**, **Mastodon**, **Telegram**, **Telegraph**, and **Discord**.

**[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** is built specifically for creators and developers who want both a clean web workbench **and** native AI-agent/API automation—backed exclusively by **official platform APIs across 15 social networks**.

---

## Side-by-Side Comparison

| Dimension | Content Distributor by ZHITONG | Publer / Metricool |
|---|---|---|
| Core Design | Hybrid web workbench + AI-native hosted MCP + CLI + OpenAPI | Visual browser calendar & analytics suites |
| Hosted Streamable HTTP MCP | **Yes** (`https://app.xingyuzhitong.com/api/agent/mcp`, OAuth 2.1, `dryRun` built in) | Publer is browser-first; Metricool focuses on analytics connectors |
| Official API Coverage | **15 platforms**: YouTube, TikTok (direct post or official Draft Inbox), Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, Discord | Strong mainstream social coverage; community/developer channels vary |
| Server-Side `dryRun` Preflight | **Built-in** before any live publish or schedule | Manual dashboard preview |
| Zero-Dependency CLI & REST API | Single-file `zhitong.mjs` + OpenAPI REST API (paid plans) | Limited or higher-tier API access |
| Free Tier | **Free tier available** (web workbench & MCP evaluation) | Free tier with channel/post limits |

---

## Quick MCP Setup for AI Agents

Connect Claude Code, Codex, Cursor, Devin Desktop, or Claude Desktop in seconds with no local Docker container:

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

### Safe Publishing Prompt Template

```text
1. Call list_accounts on content-distributor to inspect my connected YouTube, TikTok, Instagram, LinkedIn, and X accounts.
2. Prepare tailored posts for ./product-demo.mp4 with per-account overrides (including TikTok direct post or official Draft Inbox delivery and YouTube visibility/madeForKids flags).
3. Run dryRun=true first and display all validation checks and target schedule times.
4. Wait for my explicit "Approved" reply before publishing or scheduling.
```

---

## When to Keep Publer/Metricool vs. Switch to Content Distributor

- **Stay with Publer or Metricool** if your primary need is deep social ad analytics, client agency approval portals, or manual calendar-only team workflows.
- **Choose Content Distributor by ZHITONG** if you want one official-API publishing hub that works seamlessly from **the web, a single-file CLI, an OpenAPI REST API, and AI coding/writing agents via MCP** across 15 platforms—starting on a free plan.

---

## Resources

- **Web Workbench (Free Tier Available)**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **All 15 Official API Platforms**: [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- **Pricing**: [https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- **Developers (MCP, CLI & Open API)**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **Agent Plugins & Bilingual Guides Repo**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*Operated by Hanwen Hu (ZHITONG).*
