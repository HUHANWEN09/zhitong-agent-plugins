# Cross-Posting to Bluesky, Threads, Mastodon, and X via Official APIs and Hosted MCP

Developers, open-source maintainers, and creators no longer publish short-form updates in just one place. Audiences are split across **X**, **Bluesky**, **Threads**, and **Mastodon**—each with its own character limits, link-card handling, media constraints, and authentication model.

Manually pasting the same announcement into four different web apps wastes time and leads to inconsistent formatting. On the other hand, unofficial browser bots break frequently and risk account locks.

This guide shows how to cross-post and schedule updates across **Bluesky, Threads, Mastodon, and X** (plus 11 other networks) from one workspace or directly from **Claude, Claude Code, OpenAI Codex CLI, or Cursor** using the hosted **Content Distributor by ZHITONG** MCP server (`https://app.xingyuzhitong.com/api/agent/mcp`).

---

## Platform Constraints at a Glance

| Platform | Typical Short-Post Limit | Adaptation Tips | API Path |
| --- | --- | --- | --- |
| **X** | 280 chars (standard) | Concise hook, 1–2 relevant tags, clean URL | Official API |
| **Bluesky** | 300 graphemes | Conversational tone, native link card, alt text on images | Official API |
| **Threads** | 500 chars | Slightly richer context, discussion-oriented ending | Official API |
| **Mastodon** | 500 chars (default) | Clear hashtags for discovery, image alt text expected | Official API |

**Content Distributor by ZHITONG** supports **15 platforms through official APIs**: YouTube, TikTok (official drafts inbox), Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, and Discord. There is a free plan to start; the standalone REST API requires a paid plan.

---

## Step 1: Connect Hosted MCP to Your AI Client

Pick the client you already work in:

### Claude Code
```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

### Cursor / Windsurf / Claude Desktop
Add this to `.cursor/mcp.json` or `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

Optionally install the open-source multi-platform publishing skill for reusable drafting and safety workflows:

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

Sign in once via OAuth to your [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) workspace. Your connected Bluesky, Threads, Mastodon, and X credentials stay managed inside the hosted workspace rather than sitting in local `.env` files.

---

## Step 2: Draft Once, Adapt Automatically Per Network

Instead of posting identical text everywhere, ask your AI agent to inspect your connected accounts and generate platform-native variants from a single source (such as a release note, blog post, or product update):

```text
List my connected Bluesky, Threads, Mastodon, and X accounts in ZHITONG Content Distributor.
Using the summary in docs/release-v2.1.md, write a tailored post for each network respecting its character limit and community norms.
Run dryRun: true on all four calls first and show me the exact payloads and validation results before publishing.
```

---

## Step 3: Verify `dryRun: true` Output, Then Schedule

Review the preflight response to confirm:

1. Every variant fits within its network's character cap without awkward truncation.
2. Target `accountId` values match the exact profiles you intend to publish to.
3. Attached screenshots or cover images pass media validation.

Once approved, schedule all four networks in one turn:

```text
Approved. Schedule all four posts for tomorrow at 14:00 UTC and return the job IDs.
```

---

## Why Teams Prefer Official APIs + MCP Over Browser Scrapers

- **No fragile DOM selectors**: Official API integrations keep working when platforms redesign their web UIs.
- **Explicit safety gate**: `dryRun: true` catches formatting or permission issues before anything goes public.
- **Unified visibility**: Check publishing outcomes, post metrics, and supported comments/messages from the same workspace or MCP session.

---

## Links

- **Workspace (Free Plan Available)**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **Developer & MCP Docs**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **LLM Index (`llms.txt`)**: [https://app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)
- **Open-Source Agent Skills & Guides**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- **Official MCP Registry ID**: `com.xingyuzhitong/content-distributor`
