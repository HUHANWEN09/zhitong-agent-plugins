# How to Connect Cursor, Windsurf, and AI Coding Agents to 15 Social Platforms via Hosted MCP

Developers building products, devlogs, or open-source releases in **Cursor**, **Windsurf**, **Claude Code**, or **Codex** often spend extra time switching tabs to publish launch announcements and demo clips across YouTube, TikTok, Instagram, X, LinkedIn, and Discord.

With **Content Distributor by ZHITONG** (`https://app.xingyuzhitong.com`), you can connect your AI coding IDE directly to a **hosted Streamable HTTP MCP server** that uses **official platform APIs only**—no local MCP process to run, no browser automation, and built-in `dryRun` preflight validation.

---

## 1. Hosted MCP Endpoint

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

Supported across 15 platforms via official APIs:
- **Short & Long Video**: YouTube, TikTok (official Draft Inbox delivery), Instagram Reels, Vimeo
- **Social & Microblogging**: X, LinkedIn, Facebook Pages, Threads, Bluesky, Mastodon, Tumblr, Pinterest
- **Community & Channels**: Telegram, Telegraph, Discord

---

## 2. Configure in Cursor (`.cursor/mcp.json`)

Create or update `.cursor/mcp.json` in your project root (or global `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

Reload MCP tools in Cursor Settings (`Cursor Settings -> MCP`), then sign in to your Content Distributor by ZHITONG workspace when prompted.

> **Using Windsurf, Claude Desktop, Claude Code, or Codex?**
> - **Windsurf / Claude Desktop**: Add the same `mcpServers` block (`url: "https://app.xingyuzhitong.com/api/agent/mcp"`) to your MCP config JSON.
> - **Claude Code**:
>   ```bash
>   claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
>   ```
> - **Codex**:
>   ```bash
>   codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
>   ```

---

## 3. Safe Developer Launch Workflow (`dryRun` + Confirmation)

When announcing a new release from inside Cursor, ask your agent to follow a strict two-step workflow:

```text
1. Call list_accounts and get_setup_status on content-distributor.
2. Draft a launch announcement for X, LinkedIn, Bluesky, and YouTube based on CHANGELOG.md, with per-platform text adaptation.
3. Run dryRun: true first and show me the exact payloads and any missing fields.
4. Do NOT publish or schedule until I reply "confirm".
```

Why this matters:
- **Zero accidental posts**: `dryRun` catches missing disclosures (such as YouTube Made for Kids or TikTok settings) before anything goes live.
- **Per-account overrides**: Keep one source video/image and tailor captions, hashtags, and links for each platform.
- **Free tier to start**: Test the workflow on the free plan before upgrading for higher quotas or direct REST API access.

---

## 4. Need Scriptable CI/CD Publishing Too?

If you prefer calling a CLI from GitHub Actions or release scripts, Content Distributor also provides a zero-dependency single-file CLI (`zhitong.mjs`) and an OpenAPI REST API (available on paid plans). See the developer portal for details.

---

## Links

- **Workspace (Free Tier Available)**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **Developer Docs (MCP, CLI & Open API)**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **Pricing**: [https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- **Agent Plugins & Skills Repo**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*Operated by Hanwen Hu (ZHITONG).*
