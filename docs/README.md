> Read the live web editions at [app.xingyuzhitong.com/guides](https://app.xingyuzhitong.com/guides) (English) and [app.xingyuzhitong.com/guides/zh](https://app.xingyuzhitong.com/guides/zh) (中文).

# Content Distributor by ZHITONG — Guides, MCP Tutorials & Official API Workflows

Welcome to the documentation hub for **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** — a hosted multi-platform publishing workbench and **Streamable HTTP MCP server** (`https://app.xingyuzhitong.com/api/agent/mcp`) supporting **15 social platforms via official APIs only** (YouTube, TikTok official Draft Inbox, Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, and Discord).

- **Workspace (Free Tier Available)**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **Product Overview**: [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- **Pricing (Free Tier + Paid REST API)**: [https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- **Developer Docs (MCP, Single-File CLI & Open API)**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)

---

## Quick Connect Commands

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# Codex
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp

# Agent Skills CLI (skills.sh compatible)
npx skills add HUHANWEN09/zhitong-agent-plugins
```

For **Cursor** (`.cursor/mcp.json`) — note: for **Claude Desktop**, add the remote URL via **Settings → Connectors** (not `claude_desktop_config.json`), and for **Devin Desktop** (formerly Windsurf) use `devin mcp add`:

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

---

## English Guides

| Topic | Guide | Best For |
|---|---|---|
| Claude Code MCP | [How to Publish to YouTube, TikTok, Instagram, and X from Claude Code Using a Hosted MCP Server](claude-code-mcp-social-publishing.md) | Developers using Claude Code |
| OpenAI Codex CLI MCP | [How to Publish to 15 Social Platforms from OpenAI Codex CLI Using Official APIs and MCP](openai-codex-cli-mcp-social-publishing.md) | Developers using OpenAI Codex CLI |
| Cursor & Devin Desktop (formerly Windsurf) MCP | [How to Connect Cursor, Devin Desktop (formerly Windsurf), and AI Coding Agents to 15 Social Platforms via Hosted MCP](cursor-windsurf-mcp-social-media-publishing.md) | AI IDE users announcing releases |
| Safe AI Publishing | [Safe AI Social Media Publishing with `dryRun` Validation and Human Confirmation via MCP](safe-ai-social-publishing-dryrun-mcp.md) | Preventing accidental AI posts |
| Single-File CLI & REST API | [Single-File CLI & REST API for Multi-Platform Social Media Scheduling (`zhitong.mjs` + Hosted MCP)](single-file-cli-rest-api-social-scheduling.md) | Scripts & CI/CD pipelines |
| GitHub Release Automation | [How to Auto-Announce GitHub Releases to X, LinkedIn, Bluesky, and Discord via Official APIs](github-actions-release-announcement-social-api.md) | Open-source maintainers & indie devs |
| n8n Workflow (REST API) | [How to Publish Social Posts from n8n Using the HTTP Request Node and ZHITONG Content Distributor REST API](n8n-http-request-rest-api-social-publishing.md) | n8n users adding a human approval step before publishing (paid plan) |
| Short-Video Official APIs | [Official API Workflow: Uploading TikTok Drafts, YouTube Videos, and Instagram Reels Together](official-api-youtube-tiktok-drafts-instagram-reels.md) | Cross-posting short videos safely |
| Bluesky / Threads / Mastodon / X | [Cross-Posting to Bluesky, Threads, Mastodon, and X via Official APIs and Hosted MCP](cross-post-bluesky-threads-mastodon-x-mcp-api.md) | Short-post cross-posting via official APIs |
| LinkedIn / YouTube / Pinterest / Discord | [How to Distribute Product Updates Across LinkedIn, YouTube, Pinterest, Telegram, and Discord via Official APIs and MCP](schedule-linkedin-youtube-pinterest-discord-mcp-api.md) | Evergreen & community multi-channel distribution |
| Ayrshare / Upload-Post vs. ZHITONG | [Ayrshare vs. Upload-Post vs. ZHITONG Content Distributor: Social Media Publishing APIs & MCP Servers for AI Agents](ayrshare-upload-post-vs-zhitong-mcp-social-api.md) | Developer & AI agent API / MCP comparison |
| Social Media MCP Servers (2026) | [Best Social Media MCP Servers Compared (2026): Content Distributor by ZHITONG vs. Postiz, Blotato, Buffer & Postproxy](best-social-media-mcp-servers-compared-zhitong-postiz-blotato-buffer.md) | Head-to-head MCP server comparison |
| Creator Multi-Platform Video Guide | [How to Publish One Video to YouTube, TikTok, Instagram, and 12 Other Platforms Without Losing Reach](publish-one-video-to-youtube-tiktok-instagram-15-platforms.md) | Official API creator workflow across 15 platforms |
| Buffer / Hootsuite Alternative | [Looking for a Buffer or Hootsuite Alternative with Official API and Hosted MCP for AI Agents?](buffer-alternative-mcp-api.md) | Comparing traditional schedulers vs. MCP |
| Claude Desktop vs. Zapier/Make | [Claude Desktop MCP Server vs. Zapier and Make for Social Media Publishing](claude-desktop-mcp-vs-zapier-make-social-publishing.md) | Choosing MCP over brittle webhooks |

---

## 中文出海实战指南

| 主题 | 指南 | 适用场景 |
|---|---|---|
| Claude Code / Codex MCP 出海 | [如何用 Claude Code 和 MCP 一键分发内容到 YouTube、TikTok、Instagram 等 15 个海外平台](zh-claude-code-mcp-overseas-publishing.md) | 出海开发者与 AI 工作流 |
| OpenAI Codex CLI MCP 出海 | [用 OpenAI Codex CLI 和官方 MCP 一键分发内容到 15 个海外平台（含 dryRun 安全预检）](zh-openai-codex-cli-mcp-overseas-publishing.md) | Codex CLI 终端出海开发者 |
| 竞品对比与选型 | [Buffer 和 Hootsuite 的 AI Agent / MCP / 官方 API 替代方案对比](zh-buffer-alternative-mcp-api.md) | 寻找支持 MCP 与官方 API 的替代品 |
| 短视频矩阵官方 API 合规 | [出海短视频官方 API 合规指南：官方 API 一次分发 TikTok 草稿箱、YouTube Shorts 与 Instagram Reels](zh-tiktok-draft-youtube-shorts-instagram-reels-api.md) | 海外短视频多平台合规分发 |
| 独立开发者发版同步 | [独立开发者出海：用官方 API 和单文件 CLI 自动同步发版动态到 X、LinkedIn、Bluesky 与 Discord](zh-github-release-overseas-social-api.md) | 开源项目与出海产品版本发布 |
| 短文矩阵一稿四发 | [用官方 API 和托管 MCP 一稿四发 Bluesky、Threads、Mastodon 与 X（含 dryRun 安全预检）](zh-cross-post-bluesky-threads-mastodon-x-mcp-api.md) | 海外短文与去中心化社媒同步 |
| 五渠道产品发版矩阵 | [用官方 API 和托管 MCP 一次分发产品更新到 LinkedIn、YouTube、Pinterest、Telegram 与 Discord](zh-schedule-linkedin-youtube-pinterest-discord-mcp-api.md) | 长尾搜索与社群留存多渠道分发 |
| 社媒 API 与 MCP 选型 | [Ayrshare 与海外社媒发布 API 怎么选？面向 AI Agent 与独立开发者的 15 平台 MCP + REST API 实测对比](zh-ayrshare-social-api-mcp-comparison.md) | AI Agent 与独立开发者 API / MCP 对比选型 |
| 海外社媒 MCP 横评 | [2026 海外社媒发布 MCP Server 横评：Content Distributor by ZHITONG 对比 Postiz、Blotato、Buffer 与 Postproxy](zh-best-social-media-mcp-servers-compared.md) | 2026 主流社媒 MCP Server 横向对比 |
| 创作者 15 平台一稿多发 | [一个视频怎么同时发到 YouTube、TikTok、Instagram 等 15 个海外平台？创作者合规官方 API 合规实操指南](zh-publish-one-video-to-15-overseas-platforms.md) | 创作者官方 API 合规官方 API 合规指南 |
| MCP 防误发预检实战 | [AI Agent 自动发社媒如何避免误发？基于 MCP 的 dryRun 预检与人工确认实战指南](zh-safe-ai-social-publishing-dryrun-mcp.md) | Claude Code / Codex / Claude Desktop 安全发布闭环 |
| 单文件 CLI + REST API | [单文件零依赖 CLI + REST API 多平台社媒定时发布指南（zhitong.mjs + 托管 MCP）](zh-single-file-cli-rest-api-social-scheduling.md) | 独立开发者与 CI/CD 轻量定时分发 |
| MCP vs Zapier / Make | [Claude Desktop 接 MCP 发社媒 vs Zapier / Make 自动化工作流：出海创作者怎么选？](zh-claude-desktop-mcp-vs-zapier-make-social-publishing.md) | Claude Desktop 托管 MCP 与传统自动化选型对比 |
| Cursor / Devin Desktop (原 Windsurf) 接入 | [Cursor / Devin Desktop (原 Windsurf) 接入托管 MCP：让 AI 编程工具直连 15 个海外社媒平台](zh-cursor-windsurf-mcp-social-media-publishing.md) | IDE 内一键基于 CHANGELOG 安全发版宣传 |
| Short-Form Video No Watermark (EN) | [How to Cross-Post YouTube Shorts, TikTok Drafts, and Instagram Reels Without Watermarks](schedule-youtube-shorts-tiktok-instagram-reels-without-watermarks.md) | Clean 9:16 master workflow via official APIs |
| 短视频无水印一稿三发 | [YouTube Shorts、TikTok 草稿箱与 Instagram Reels 无水印同步发布指南（官方 API 官方 API 合规实操）](zh-schedule-youtube-shorts-tiktok-instagram-reels-no-watermark.md) | 9:16 竖屏母片无水印合规同步分发 |
| Solo Founder Distribution (EN) | [How Solo Founders Automate Product Distribution Across LinkedIn, X, Threads, and Bluesky](build-indie-founder-distribution-linkedin-x-threads-bluesky.md) | Weekly founder changelog & multi-network text adaptation |
| 独立开发者四渠道分发 | [出海独立开发者怎么同时运营 LinkedIn、X、Threads 和 Bluesky？官方 API + MCP 定时分发实战](zh-indie-founder-distribution-linkedin-x-threads-bluesky.md) | LinkedIn / X / Threads / Bluesky 官方 API 定时分发 |
| Visual Channels Scheduling (EN) | [How to Schedule Instagram, Facebook Pages, Threads, and Pinterest Together via Official APIs](schedule-instagram-facebook-threads-pinterest-official-api.md) | Official API scheduling for Meta channels & Pinterest |
| 视觉四平台定时分发 | [Instagram、Facebook 主页、Threads 与 Pinterest 怎么一站式定时发布？官方 API + MCP 指南](zh-schedule-instagram-facebook-threads-pinterest-official-api.md) | Instagram / Facebook / Threads / Pinterest 官方 API 排期 |
| Community Broadcasts (EN) | [How to Automate Community Announcements to Telegram, Discord, and Telegraph via MCP](automate-telegram-discord-telegraph-community-updates-mcp.md) | Synchronized Telegram / Discord / Telegraph release updates |
| 社群三平台自动广播 | [开源项目与出海产品怎么自动同步更新到 Telegram、Discord 和 Telegraph？官方 API + MCP 实战](zh-automate-telegram-discord-telegraph-community-updates-mcp.md) | Telegram 频道 / Discord 公告 / Telegraph 长文同步 |
| Publer & Metricool Alternative (EN) | [Publer & Metricool Alternative for AI Workflows: Official API Publishing via MCP](publer-metricool-alternative-official-api-mcp.md) | Hybrid web workbench + hosted MCP + CLI comparison |
| Publer / Metricool 替代对比 | [Publer 和 Metricool 的 AI Agent / 官方 API 替代方案：15 个海外平台托管 MCP 实测对比](zh-publer-metricool-alternative-official-api-mcp.md) | Publer / Metricool 与托管 MCP 方案对比选型 |
| Long & Short Video Distribution (EN) | [Distribute Long-Form and Short-Form Videos Across YouTube, Vimeo, TikTok, and Instagram](distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram.md) | 16:9 & 9:16 limits and workflow |
| 长短视频分层分发 | [长短视频分层分发到 YouTube、Vimeo、TikTok 与 Instagram 指南](zh-distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram.md) | 横竖屏时长与文件上限实操 |

---

*Operated by Hanwen Hu (ZHITONG).*
