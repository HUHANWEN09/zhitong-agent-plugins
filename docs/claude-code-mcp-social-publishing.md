# How to Publish to YouTube, TikTok, Instagram, and X from Claude Code Using a Hosted MCP Server

If you build content pipelines or automate creator workflows with **Claude Code**, **Codex**, **Claude Desktop**, or **Cursor**, you have probably hit the same wall: AI agents are great at generating scripts, thumbnails, and video edits, but actually **publishing** across social platforms is a mess of OAuth apps, platform-specific media specs, and fragile local scripts.

In this guide, I will walk through a clean, official-API workflow for publishing and scheduling posts across **YouTube, TikTok (drafts), Instagram, Facebook Pages, Threads, X, LinkedIn, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, and Discord** directly from Claude Code using the **Model Context Protocol (MCP)**.

---

## Why Use a Hosted Remote MCP Server Instead of Local Posting Scripts?

Most open-source "social media MCP servers" either only *read* public data (like transcripts or trends) or require you to register and maintain separate developer apps for YouTube Data API, Meta Graph API, TikTok Content Posting API, LinkedIn API, and X API.

A hosted Streamable HTTP MCP server like **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** solves three practical problems:

1. **No raw developer app maintenance** — You connect your own social accounts via OAuth inside the web workbench ([app.xingyuzhitong.com](https://app.xingyuzhitong.com)), and the hosted service manages official API handshakes and token refresh.
2. **Single upload, per-platform adaptation** — Upload a video or image once, target multiple connected accounts in a single post, and override platform-specific metadata (YouTube category/visibility, TikTok disclosures, Instagram captions, LinkedIn copy) via `accountOverrides`.
3. **Human-in-the-loop safety (`dryRun` + explicit confirmation)** — Before anything goes live, the agent runs a pre-flight `dryRun` check to verify required platform fields (such as TikTok commercial/music disclosures and YouTube "Made for Kids") and waits for your explicit confirmation.

---

## Step 1: Connect Your Social Accounts

1. Sign in at **[app.xingyuzhitong.com](https://app.xingyuzhitong.com)** (there is a free plan to test the workflow; see [Pricing](https://app.xingyuzhitong.com/pricing) and [Product & Availability](https://app.xingyuzhitong.com/product) for current plan limits).
2. Connect the social channels you want your AI agent to manage (YouTube, TikTok, Instagram, Facebook Pages, Threads, X, LinkedIn, Bluesky, Mastodon, etc.).

---

## Step 2: Add the Remote MCP Server to Claude Code

You can connect Content Distributor to **Claude Code** in two ways.

### Option A: Install via Plugin Marketplace (Recommended)

```bash
/plugin install content-distributor --marketplace HUHANWEN09/zhitong-agent-plugins
```

### Option B: Add the Streamable HTTP MCP Server Directly

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

The first time Claude Code invokes a tool on the server, it opens a standard OAuth flow where you sign in with your ZHITONG account and choose the exact workspace permissions to grant.

### Using Codex, Claude Desktop, or Cursor?

- **Codex**:
  ```bash
  codex plugin marketplace add HUHANWEN09/zhitong-agent-plugins
  ```
- **Claude (Web / Desktop / Mobile)**: Add **Content Distributor** from the Claude connectors directory, or point to `https://app.xingyuzhitong.com/api/agent/mcp`.
- **Cursor / Any Streamable HTTP MCP Client**: Connect to `https://app.xingyuzhitong.com/api/agent/mcp` (Streamable HTTP + OAuth).

The plugin manifests, skill definitions, and setup instructions are open-source (MIT) at [github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins).

---

## Step 3: Safe End-to-End Publishing Flow in Claude Code

Once connected, a reliable agent publishing loop follows four steps:

1. **Inspect connected accounts first**
   > *"Check my setup status and list my connected YouTube, TikTok, and Instagram accounts."*
   The agent calls `get_setup_status` and `list_accounts` so it never guesses account IDs or workspace time zones.

2. **Upload media once & adapt per platform**
   > *"Upload `./exports/demo-reel.mp4` once and draft a cross-post for my YouTube channel (as a Short, public, not made for kids), my TikTok account (draft, comments/duet/stitch enabled, no commercial disclosure), and my Instagram Reels. Write platform-native titles and hashtags for each."*

3. **Run `dryRun` pre-flight validation**
   The agent validates every platform's required and recommended checklist fields before touching the live publish endpoint.

4. **Publish immediately or schedule in your local time zone**
   > *"Looks good — schedule all three for tomorrow at 10:00 AM in my workspace time zone."*
   You can also pass `queue: true` to drop the post into the next available queue slot.

---

## Prefer REST API or a Single-File CLI for CI/CD?

If you want to trigger publishing from GitHub Actions, cron jobs, or Python/Node scripts without an interactive MCP client, Content Distributor also exposes:

- **Open API Documentation**: [app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **OpenAPI Spec (English)**: `https://app.xingyuzhitong.com/api/agent/v1/openapi.json?lang=en`
- **Single-File CLI**: `https://app.xingyuzhitong.com/agent/zhitong.mjs`
- **Machine-Readable Agent Guide**: [app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)

---

## Summary

Combining Claude Code with a hosted Streamable HTTP MCP server turns multi-platform content distribution into a repeatable, auditable step right inside your terminal — no brittle browser hacks, no duplicate uploads, and no accidental unconfirmed posts.

- Workbench: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- GitHub Plugin & MCP Repo: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- Support & Setup Docs: [https://app.xingyuzhitong.com/support](https://app.xingyuzhitong.com/support)
