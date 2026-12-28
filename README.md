# Content Distributor by ZHITONG — Hosted MCP Server & AI Agent Plugins

Connect **Claude Code**, **Codex**, **Claude (web/desktop/mobile)**, **Cursor**, and any Streamable HTTP MCP client to **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** — a hosted multi-platform social media publishing workbench using each platform's official API.

Draft, adapt per platform, schedule, and publish posts and videos across your own connected social accounts without managing raw OAuth apps or local posting scripts. **Nothing is published without your confirmation.**

| Plugin / Endpoint | What it does |
|---|---|
| [content-distributor](plugins/content-distributor) | Draft, schedule, and publish posts to your connected social accounts via official APIs, read account & post metrics, and manage comments/messages where supported. |
| Remote MCP (Streamable HTTP) | `https://app.xingyuzhitong.com/api/agent/mcp` (OAuth 2.1, no local server required) |
| REST API & Single-File CLI | [API Quick Start](https://app.xingyuzhitong.com/developers) · [OpenAPI (EN)](https://app.xingyuzhitong.com/api/agent/v1/openapi.json?lang=en) · [zhitong.mjs CLI](https://app.xingyuzhitong.com/agent/zhitong.mjs) |
| Official n8n Community Node | [`@xingyuzhitong/n8n-nodes-content-distributor`](https://www.npmjs.com/package/@xingyuzhitong/n8n-nodes-content-distributor) ([GitHub](https://github.com/xingyuzhitong/n8n-nodes-content-distributor)) — upload media, draft, check readiness, schedule & publish in n8n |

---

## Supported Social Platforms (Official APIs)

| Platform | Capabilities |
|---|---|
| **YouTube** | Video upload, scheduling, title/tags/category/visibility, Made for Kids settings |
| **TikTok** | Direct post or inbox delivery with visibility, comment/Duet/Stitch, commercial & music disclosures |
| **Instagram** | Feed posts, Reels, carousels, captions & scheduling |
| **Facebook** | Page posts, photos, videos & scheduling |
| **Threads** | Text & media publishing |
| **X (Twitter)** | Posts, media & scheduling |
| **LinkedIn** | Profile & page publishing |
| **Pinterest** | Pins & board targeting |
| **Bluesky / Mastodon / Tumblr** | Cross-posting & scheduling |
| **Telegram / Telegraph** | Channel posts & instant articles |
| **Vimeo / Discord** | Video uploads & community channel updates |

See [Product & Availability](https://app.xingyuzhitong.com/product) and [Pricing](https://app.xingyuzhitong.com/pricing) for current plan limits and supported account types.

---

## Quick Start

### 1. Claude Code (Plugin Marketplace — Recommended)

```bash
/plugin install content-distributor --marketplace HUHANWEN09/zhitong-agent-plugins
```

Or on older versions of Claude Code:

```bash
/plugin marketplace add HUHANWEN09/zhitong-agent-plugins
/plugin install content-distributor@zhitong
```

Or add the hosted remote MCP server directly via CLI:

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

Or install the `social-publishing` Agent Skill (`skills.sh` / Vercel `skills` CLI):

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

### 2. Claude (Web, Desktop & Mobile)

Add **Content Distributor** as a remote connector in Claude (**Settings → Connectors → Add custom connector**), using:

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

> Note: `claude_desktop_config.json` is only for local `stdio` servers; remote Streamable HTTP MCP servers must be added through Claude **Connectors**.

### 3. Codex (CLI & IDE Extension)

Connect directly via `codex mcp`:

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Or install from the plugin marketplace:

```bash
codex plugin marketplace add HUHANWEN09/zhitong-agent-plugins
```

Restart the app, open the Plugins directory, choose the **ZHITONG** marketplace, and install **Content Distributor**.

### 4. Cursor & Other Streamable HTTP MCP Clients

Add the remote MCP server URL:

```
https://app.xingyuzhitong.com/api/agent/mcp
```

Transport: **Streamable HTTP** with **OAuth**. On first use, sign in with your [ZHITONG](https://app.xingyuzhitong.com) account and select the exact workspace permissions to grant.

---

## Safe Agentic Publishing Workflow

Unlike raw posting scripts, Content Distributor is designed for human-in-the-loop AI workflows:

1. **Workspace & Account Check** — Agents inspect connected accounts (`list_accounts`) and workspace readiness (`get_setup_status`) before drafting.
2. **Single Upload, Per-Platform Adaptation** — Upload media once, target multiple accounts in one post, and override titles, tags, covers, or disclosures per account (`accountOverrides`).
3. **Pre-Flight `dryRun` Checklist** — Agents validate required and recommended platform fields (e.g., TikTok disclosures, YouTube Made for Kids) before publishing.
4. **Explicit Confirmation & Scheduling** — Supports immediate publishing, exact time-zone scheduling, or smart queue slots (`queue: true`).

---

## FAQ

- **Do I need to create my own YouTube, TikTok, or Meta developer apps?**  
  No. Connect your accounts via OAuth inside [app.xingyuzhitong.com](https://app.xingyuzhitong.com); the hosted workbench handles official API handshakes, token refresh, and media upload workflows.
- **Can AI agents publish without asking?**  
  Publishing requires explicit user intent or confirmation, and agents run `dryRun` checks first so missing platform settings are caught before anything goes live.
- **Is there a non-MCP API for scripts and CI pipelines?**  
  Yes. See [Open API Documentation](https://app.xingyuzhitong.com/developers) and the single-file CLI (`https://app.xingyuzhitong.com/agent/zhitong.mjs`).

---

## Guides & Tutorials

- [How to Publish to YouTube, TikTok, Instagram, and X from Claude Code Using a Hosted MCP Server](docs/claude-code-mcp-social-publishing.md)
- [How to Publish to 15 Social Platforms from OpenAI Codex CLI Using Official APIs and MCP](docs/openai-codex-cli-mcp-social-publishing.md)
- [How to Connect Cursor, Devin Desktop (formerly Windsurf), and AI Coding Agents to 15 Social Platforms via Hosted MCP](docs/cursor-windsurf-mcp-social-media-publishing.md)
- [Safe AI Social Media Publishing with `dryRun` Validation and Human Confirmation via MCP](docs/safe-ai-social-publishing-dryrun-mcp.md)
- [Single-File CLI & REST API for Multi-Platform Social Media Scheduling (`zhitong.mjs` + Hosted MCP)](docs/single-file-cli-rest-api-social-scheduling.md)
- [How to Auto-Announce GitHub Releases to X, LinkedIn, Bluesky, and Discord via Official APIs](docs/github-actions-release-announcement-social-api.md)
- [How to Publish Social Posts from n8n Using the HTTP Request Node and ZHITONG Content Distributor REST API](docs/n8n-http-request-rest-api-social-publishing.md)
- [Official API Workflow: Uploading TikTok Drafts, YouTube Videos, and Instagram Reels Together](docs/official-api-youtube-tiktok-drafts-instagram-reels.md)
- [Cross-Posting to Bluesky, Threads, Mastodon, and X via Official APIs and Hosted MCP](docs/cross-post-bluesky-threads-mastodon-x-mcp-api.md)
- [How to Distribute Product Updates Across LinkedIn, YouTube, Pinterest, Telegram, and Discord via Official APIs and MCP](docs/schedule-linkedin-youtube-pinterest-discord-mcp-api.md)
- [Ayrshare vs. Upload-Post vs. ZHITONG Content Distributor: Social Media Publishing APIs & MCP Servers for AI Agents](docs/ayrshare-upload-post-vs-zhitong-mcp-social-api.md)
- [Best Social Media MCP Servers Compared (2026): Content Distributor by ZHITONG vs. Postiz, Blotato, Buffer & Postproxy](docs/best-social-media-mcp-servers-compared-zhitong-postiz-blotato-buffer.md)
- [How to Publish One Video to YouTube, TikTok, Instagram, and 12 Other Platforms Without Losing Reach](docs/publish-one-video-to-youtube-tiktok-instagram-15-platforms.md)
- [Looking for a Buffer or Hootsuite Alternative with Official API and Hosted MCP for AI Agents?](docs/buffer-alternative-mcp-api.md)
- [Claude Desktop MCP Server vs. Zapier and Make for Social Media Publishing](docs/claude-desktop-mcp-vs-zapier-make-social-publishing.md)
- [中文指南：如何用 Claude Code 和 MCP 一键分发内容到 YouTube、TikTok、Instagram 等 15 个海外平台](docs/zh-claude-code-mcp-overseas-publishing.md)
- [中文指南：用 OpenAI Codex CLI 和官方 MCP 一键分发内容到 15 个海外平台（含 dryRun 安全预检）](docs/zh-openai-codex-cli-mcp-overseas-publishing.md)
- [中文指南：Buffer 和 Hootsuite 的 AI Agent / MCP / 官方 API 替代方案对比](docs/zh-buffer-hootsuite-alternative-mcp-api.md)
- [中文指南：出海短视频官方 API 合规——官方 API 一次分发 TikTok 草稿箱、YouTube Shorts 与 Instagram Reels](docs/zh-tiktok-draft-youtube-shorts-instagram-reels-api.md)
- [中文指南：独立开发者出海发版——用官方 API 与单文件 CLI 自动同步 X、LinkedIn、Bluesky 与 Discord](docs/zh-github-release-overseas-social-api.md)
- [中文指南：用官方 API 和托管 MCP 一稿四发 Bluesky、Threads、Mastodon 与 X（含 dryRun 安全预检）](docs/zh-cross-post-bluesky-threads-mastodon-x-mcp-api.md)
- [中文指南：用官方 API 和托管 MCP 一次分发产品更新到 LinkedIn、YouTube、Pinterest、Telegram 与 Discord](docs/zh-schedule-linkedin-youtube-pinterest-discord-mcp-api.md)
- [中文指南：Ayrshare 与海外社媒发布 API 怎么选？面向 AI Agent 与独立开发者的 15 平台 MCP + REST API 实测对比](docs/zh-ayrshare-social-api-mcp-comparison.md)
- [中文指南：2026 海外社媒发布 MCP Server 横评：Content Distributor by ZHITONG 对比 Postiz、Blotato、Buffer 与 Postproxy](docs/zh-best-social-media-mcp-servers-compared.md)
- [中文指南：一个视频怎么同时发到 YouTube、TikTok、Instagram 等 15 个海外平台？创作者合规官方 API 合规实操指南](docs/zh-publish-one-video-to-15-overseas-platforms.md)
- [AI Agent 自动发社媒如何避免误发？基于 MCP 的 dryRun 预检与人工确认实战指南（中文）](docs/zh-safe-ai-social-publishing-dryrun-mcp.md)
- [单文件零依赖 CLI + REST API 多平台社媒定时发布指南（zhitong.mjs + 托管 MCP，中文）](docs/zh-single-file-cli-rest-api-social-scheduling.md)
- [Claude Desktop 接 MCP 发社媒 vs Zapier / Make 自动化工作流（中文）](docs/zh-claude-desktop-mcp-vs-zapier-make-social-publishing.md)
- [Cursor / Devin Desktop (原 Windsurf) 接入托管 MCP：让 AI 编程工具直连 15 个海外社媒平台（中文）](docs/zh-cursor-windsurf-mcp-social-media-publishing.md)
- [How to Cross-Post YouTube Shorts, TikTok Drafts, and Instagram Reels Without Watermarks](docs/schedule-youtube-shorts-tiktok-instagram-reels-without-watermarks.md)
- [YouTube Shorts、TikTok 草稿箱与 Instagram Reels 无水印同步发布指南（中文）](docs/zh-schedule-youtube-shorts-tiktok-instagram-reels-no-watermark.md)
- [How Solo Founders Automate Product Distribution Across LinkedIn, X, Threads, and Bluesky](docs/build-indie-founder-distribution-linkedin-x-threads-bluesky.md)
- [出海独立开发者怎么同时运营 LinkedIn、X、Threads 和 Bluesky？官方 API + MCP 定时分发实战（中文）](docs/zh-indie-founder-distribution-linkedin-x-threads-bluesky.md)
- [How to Schedule Instagram, Facebook Pages, Threads, and Pinterest Together via Official APIs](docs/schedule-instagram-facebook-threads-pinterest-official-api.md)
- [Instagram、Facebook 主页、Threads 与 Pinterest 官方 API + MCP 一站式定时发布指南（中文）](docs/zh-schedule-instagram-facebook-threads-pinterest-official-api.md)
- [How to Automate Community Announcements to Telegram, Discord, and Telegraph via MCP](docs/automate-telegram-discord-telegraph-community-updates-mcp.md)
- [开源项目与出海产品自动同步 Telegram、Discord 与 Telegraph 实战（中文）](docs/zh-automate-telegram-discord-telegraph-community-updates-mcp.md)
- [Publer & Metricool Alternative for AI Workflows (15 Official APIs + Hosted MCP)](docs/publer-metricool-alternative-official-api-mcp.md)
- [Publer 和 Metricool 的 AI Agent / 官方 API 替代方案对比（中文）](docs/zh-publer-metricool-alternative-official-api-mcp.md)
- [Distribute Long-Form and Short-Form Videos Across YouTube, Vimeo, TikTok, and Instagram](docs/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram.md)
- [长短视频分层分发到 YouTube、Vimeo、TikTok 与 Instagram 指南（中文）](docs/zh-distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram.md)

---

## Links & Support

- Website: https://app.xingyuzhitong.com
- Product: https://app.xingyuzhitong.com/product
- Pricing: https://app.xingyuzhitong.com/pricing
- Developers & Open API: https://app.xingyuzhitong.com/developers
- Guides (English): https://app.xingyuzhitong.com/guides
- 中文指南 (Chinese Guides): https://app.xingyuzhitong.com/guides/zh
- Support: https://app.xingyuzhitong.com/support · [Privacy](https://app.xingyuzhitong.com/privacy) · [Terms](https://app.xingyuzhitong.com/terms)

Operated by Hanwen Hu, an individual developer, under the ZHITONG brand.

## License

The plugin package (manifests, skill text, and icon) is MIT licensed. The hosted Content Distributor service is not part of this repository; its use is governed by its [Terms of Service](https://app.xingyuzhitong.com/terms).
