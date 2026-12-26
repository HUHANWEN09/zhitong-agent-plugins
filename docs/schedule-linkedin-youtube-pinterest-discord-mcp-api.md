# How to Distribute Product Updates Across LinkedIn, YouTube, Pinterest, Telegram, and Discord via Official APIs and MCP

Most developer tools and creator teams only automate one or two social channels—usually X or LinkedIn—while leaving **YouTube**, **Pinterest**, **Telegram**, and **Discord** to manual copy-pasting. Yet those channels often drive the highest long-tail search traffic and community retention.

This guide shows how to turn a single product demo, tutorial, or release note into platform-adapted posts across **LinkedIn, YouTube, Pinterest, Telegram, and Discord** (plus 10 additional networks) using the hosted **Content Distributor by ZHITONG** MCP server (`https://app.xingyuzhitong.com/api/agent/mcp`) through **official APIs only**.

---

## Why This 5-Channel Mix Works for Creators and SaaS Teams

| Channel | Content Format | Core Value | API Path |
| --- | --- | --- | --- |
| **YouTube** | Video / Shorts (`unlisted` or `public`) | Long-tail video search & walkthroughs | Official API |
| **LinkedIn** | Structured post + media | B2B, founder, and developer reach | Official API |
| **Pinterest** | Vertical pin + destination URL | Evergreen visual discovery traffic | Official API |
| **Telegram** | Channel announcement | Instant subscriber broadcast | Official API |
| **Discord** | Community channel update | Active user feedback loop | Official API |

**Content Distributor by ZHITONG** supports **15 social platforms via official APIs**: YouTube, TikTok (official drafts inbox), Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, and Discord. Availability depends on plan, connected account permissions, and platform limits. A free plan is available; the standalone REST API requires a paid plan.

---

## Step 1: Connect the Hosted MCP Server

Register the remote Streamable HTTP MCP endpoint in your AI coding or writing assistant:

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

For **Cursor**, **Windsurf**, or **Claude Desktop**, add:

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

Optionally install the open-source `social-publishing` agent skill:

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

Authenticate once via OAuth at [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com). No platform API keys or OAuth client secrets need to be stored in your local workspace.

---

## Step 2: Run a Multi-Channel `dryRun` Preflight Before Publishing

Ask your agent to read your release notes and assets, inspect connected accounts, and validate every payload with `dryRun: true`:

```text
Inspect my connected LinkedIn, YouTube, Pinterest, Telegram, and Discord accounts in ZHITONG Content Distributor.
Using docs/launch-brief.md and ./media/demo.mp4 + ./media/cover-vertical.png:
1. Draft a YouTube upload (unlisted) with title, description, and tags.
2. Draft a LinkedIn post explaining the problem solved and key workflow.
3. Draft a Pinterest pin using cover-vertical.png with a concise keyword-rich description.
4. Draft short release notes for Telegram and Discord.
Run dryRun: true for all 5 calls first and present the exact payloads and validation results for my approval.
```

---

## Step 3: Approve, Schedule, and Track Results

Once you verify the `dryRun` output—checking titles, aspect ratios, target account IDs, and privacy settings—approve execution:

```text
Approved. Upload the YouTube video as unlisted now, and schedule LinkedIn, Pinterest, Telegram, and Discord for tomorrow at 15:00 UTC. Return all job IDs.
```

After publication, you can query publishing results, read supported account and post metrics, or review supported comments and messages directly from your workspace or MCP client.

---

## Resources

- **Product & Free Workspace**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **Developer & MCP Documentation**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **LLM Index (`llms.txt`)**: [https://app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)
- **Open-Source Agent Skills & Guides**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- **Official MCP Registry ID**: `com.xingyuzhitong/content-distributor`
