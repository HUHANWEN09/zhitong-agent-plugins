# How to Schedule Instagram, Facebook Pages, Threads, and Pinterest Together via Official APIs and MCP

Visual creators, e-commerce brands, and indie makers rely heavily on **Instagram** (Reels, Feed, Carousels), **Facebook Pages**, **Threads**, and **Pinterest** for steady discovery traffic. Yet managing these four channels by hand—especially alongside **YouTube** and **TikTok**—turns every product launch or weekly content batch into repetitive dashboard hopping.

Using **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)**, you can connect all four visual networks (plus 11 additional platforms, **15 official API platforms total**) in one workspace and schedule tailored variations from either the web workbench, the single-file CLI (`zhitong.mjs`), or an AI coding/writing agent (**Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Windsurf**, **Claude Desktop**) over hosted MCP.

---

## 1. Tailor One Visual Asset Across Four Distinct Feeds

Uploading the exact same image or short video once is only half the job—each network rewards different metadata:

| Platform | Official API Support | Best-Practice Customization (`accountOverrides`) |
|---|---|---|
| **Instagram** | Feed posts, Reels, and Carousels via official Meta Graph API | Strong visual hook in line 1, concise caption, 3–5 niche hashtags |
| **Facebook Pages** | Native video & image posts via official Meta Pages API | Slightly fuller context + clear call-to-action or link in post copy |
| **Threads** | Text + image/video posts (up to 500 chars) via official Threads API | Conversational, behind-the-scenes framing without heavy hashtag blocks |
| **Pinterest** | Pins with title, description, destination link & target board via official Pinterest API | Search-oriented pin title and keyword-rich description for evergreen visual search traffic |

---

## 2. Why Official APIs Protect Visual Brand Accounts

Meta (Instagram, Facebook Pages, Threads) and Pinterest aggressively flag unofficial browser automation, shared session cookies, and headless scrapers. Content Distributor by ZHITONG connects exclusively through **official OAuth and official platform APIs**, keeping token refreshes and media uploads compliant.

---

## 3. Schedule a Visual Campaign from Your AI Agent (`dryRun` First)

Connect your MCP client to the hosted **Streamable HTTP MCP server** (`https://app.xingyuzhitong.com/api/agent/mcp`) and run a deterministic two-step workflow:

```text
1. Call list_accounts on content-distributor to confirm my connected Instagram, Facebook Pages, Threads, and Pinterest accounts.
2. Using ./product-showcase.mp4 (and ./pin-cover.jpg for Pinterest), draft tailored entries:
   - Instagram: Reels caption with clear opening hook and 4 niche hashtags
   - Facebook Pages: concise product story + link to https://example.com
   - Threads: casual 2-sentence launch note under 400 characters
   - Pinterest: searchable pin title, evergreen description, and destination URL
3. Run dryRun=true first and display all validation checks, target accounts, and schedule time (Thursday 15:00 UTC).
4. Do NOT publish or schedule until I reply "Approved".
```

---

## 4. Expand to All 15 Channels Without Switching Tools

When the same campaign also needs **YouTube Shorts**, **TikTok (official Draft Inbox)**, **X**, **LinkedIn**, **Bluesky**, **Mastodon**, **Tumblr**, **Vimeo**, **Telegram**, **Telegraph**, or **Discord**, simply include those connected accounts in the same schedule.

- **Free tier available** to test the web workbench and hosted MCP server.
- **OpenAPI REST API & single-file CLI (`zhitong.mjs`)** available on paid plans for automated asset pipelines (see [Pricing](https://app.xingyuzhitong.com/pricing)).

---

## Resources

- **Web Workbench (Free Tier Available)**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **All 15 Official API Platforms**: [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- **Developers (MCP, CLI & Open API)**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **Open-Source Agent Plugins & Guides**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*Operated by Hanwen Hu (ZHITONG).*
