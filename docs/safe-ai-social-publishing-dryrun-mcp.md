# Safe AI Social Media Publishing with `dryRun` Validation and Human Confirmation via MCP

Giving an AI coding agent like **Claude Code**, **Codex**, or **Claude Desktop** direct access to your YouTube, TikTok, Instagram, X, or LinkedIn accounts without guardrails is risky. One ambiguous prompt, a missed disclosure flag, or a tool-call retry can publish half-finished content directly to a live audience.

A reliable production workflow separates **drafting and validation** from **live publishing** using two concrete mechanisms:

1. **Deterministic `dryRun` pre-flight validation** (check connected accounts, character limits, media specs, and required platform disclosures before touching any live queue).
2. **Explicit human confirmation** before scheduling or publishing.

This guide shows how **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** implements this human-in-the-loop workflow over a hosted **Streamable HTTP MCP server** (`https://app.xingyuzhitong.com/api/agent/mcp`) backed by official platform APIs.

---

## Why System Prompts Alone Are Not Enough

Telling an LLM *"always ask me before posting"* helps, but it does not validate platform-specific requirements:

- **YouTube** requires explicit visibility settings (`public` / `unlisted` / `private`) and **Made for Kids** flags.
- **TikTok** (via the official Content Posting API) requires explicit privacy, comment/Duet/Stitch toggles, and commercial/music disclosures — and safely delivers uploads as **TikTok drafts** so creators can perform final in-app checks.
- **X (280 chars)**, **Bluesky (300 graphemes)**, **Threads (500 chars)**, and **LinkedIn** each enforce different text and media constraints.

Running a server-side `dryRun` check catches missing fields, invalid account targets, and formatting mismatches *before* the user approves the final action.

---

## Step 1: Connect the Hosted MCP Server

Content Distributor by ZHITONG exposes a hosted **Streamable HTTP** MCP endpoint secured with **OAuth 2.1** — no local Docker container or self-hosted OAuth app required:

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

### Claude Code
```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

### Codex
```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

On first use, complete OAuth sign-in with your [app.xingyuzhitong.com](https://app.xingyuzhitong.com) account (a free tier is available; REST API access is included on paid plans — see [Pricing](https://app.xingyuzhitong.com/pricing)).

---

## Step 2: The 4-Stage Safe Publishing Loop

When prompting Claude Code, Codex, or Claude Desktop, follow this deterministic 4-stage loop:

1. **Inspect workspace & accounts**: The agent calls `get_setup_status` and `list_accounts` to verify which channels are connected and ready.
2. **Prepare per-platform overrides**: Upload a video or image once, then customize titles, captions, tags, and disclosures per account (`accountOverrides`) for YouTube, TikTok drafts, Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, or Discord.
3. **Run `dryRun` pre-flight check**: Ask the agent to validate the complete payload with `dryRun: true` and print the checklist (target accounts, schedule timezone, missing required fields).
4. **Explicit approval**: Only after you review the `dryRun` summary and reply with explicit confirmation does the agent schedule or publish.

### Copy-Paste Safe Prompt Template

```text
First call list_accounts to verify my connected YouTube, TikTok, Instagram, and Bluesky accounts.
Then prepare a multi-platform release for ./launch-clip.mp4 with tailored captions per network:
- YouTube: Shorts title, description, tags, visibility=public, madeForKids=false
- TikTok: upload as draft with comments enabled
- Instagram: Reels caption + hashtags
- Bluesky: concise update under 300 graphemes

Run dryRun=true first and show me the exact validation summary and schedule time (tomorrow 09:00 UTC).
Do NOT publish or schedule until I explicitly reply "Approved".
```

---

## Official API Compliance & Account Safety

Unlike unofficial browser automation scripts (Playwright/Selenium/cookie scrapers) that frequently trigger security checkpoints or account bans, Content Distributor by ZHITONG connects exclusively through **official platform APIs** and OAuth authorization.

---

## Related Resources

- Workbench & Free Plan: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- Supported Platforms (15 networks): [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- Developers, MCP & REST API Docs: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- Agent Plugins & Guides Repository: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
