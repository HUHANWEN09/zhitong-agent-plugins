# How to Automate Community Announcements to Telegram, Discord, and Telegraph Alongside X and YouTube via MCP

Developer tools, open-source maintainers, and creator memberships rarely live on a single feed. While public discovery happens on **YouTube**, **X**, **LinkedIn**, and **Bluesky**, your most loyal users usually follow updates inside **Telegram channels**, **Discord announcement servers**, and clean reading pages on **Telegraph**.

Manually pasting every changelog or new video link across community channels is tedious and easy to forget. With **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)**, you can publish to **Telegram**, **Discord**, and **Telegraph** together with **12 other social platforms (15 official API platforms total)** from one workspace, one CLI (`zhitong.mjs`), or your AI coding agent via hosted **Streamable HTTP MCP**.

---

## 1. One Update, Three Community-Native Formats

Each community channel serves a slightly different reader habit:

| Channel | Official API Capability | Recommended Adaptation (`accountOverrides`) |
|---|---|---|
| **Telegram** | Broadcast text, images, or videos to channels via official Bot API | Crisp headline + 3 bullet points + direct link button or URL |
| **Discord** | Post structured announcements to designated server channels via official Discord API | Markdown-friendly release summary with clear version tag and changelog highlights |
| **Telegraph** | Publish clean instant-view long-form articles via official Telegraph API | Full changelog, tutorial breakdown, or creator newsletter edition |
| **Mainstream Feeds** | YouTube, TikTok (Draft Inbox), Instagram, Facebook Pages, Threads, X, LinkedIn, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo | Short teaser pointing back to your full update or demo clip |

---

## 2. Connect Your AI Agent via Hosted MCP (`dryRun` Safety Built In)

Point **Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Windsurf**, or **Claude Desktop** to the hosted MCP endpoint (OAuth 2.1, no local server):

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

### Safe Release Broadcast Prompt

```text
1. Call list_accounts on content-distributor to confirm my connected Telegram, Discord, Telegraph, X, and Bluesky accounts.
2. Read ./RELEASE_NOTES.md and prepare a synchronized announcement:
   - Telegraph: full structured release article
   - Telegram: concise 4-bullet broadcast with key takeaways
   - Discord: Markdown changelog summary for our #announcements channel
   - X & Bluesky: short teaser under 260 characters
3. Run dryRun=true first and show me every generated payload and target channel.
4. Do NOT publish or schedule until I reply "Approved".
```

---

## 3. Scriptable CI/CD Option (`zhitong.mjs` + OpenAPI REST API)

Prefer triggering community broadcasts automatically when a GitHub Release is published? Download the zero-dependency single-file CLI (`zhitong.mjs`) or call the OpenAPI REST API directly (REST API access is available on paid plans; a free tier is available for web workbench and MCP evaluation—see [Pricing](https://app.xingyuzhitong.com/pricing)).

---

## Resources

- **Web Workbench (Free Tier Available)**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **All 15 Official API Platforms**: [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- **Developers (MCP, CLI & Open API)**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **Open-Source Agent Plugins & Guides**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*Operated by Hanwen Hu (ZHITONG).*
