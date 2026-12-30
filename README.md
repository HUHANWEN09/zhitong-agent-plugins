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
- [How to Schedule Social Posts Across Time Zones Without Getting the Hour Wrong](docs/schedule-social-posts-across-timezones-without-mistakes.md) ([Live](https://app.xingyuzhitong.com/guides/schedule-social-posts-across-timezones-without-mistakes))
- [跨时区定时发海外社媒，怎么不算错时间](docs/zh-schedule-social-posts-across-timezones-without-mistakes.md) ([Live](https://app.xingyuzhitong.com/guides/zh/schedule-social-posts-across-timezones-without-mistakes))
- [Social Media Text Limits and File Sizes: A Cheat Sheet for 15 Platforms](docs/social-media-text-limits-and-media-specs-cheat-sheet.md) ([Live](https://app.xingyuzhitong.com/guides/social-media-text-limits-and-media-specs-cheat-sheet))
- [15 个海外平台的字数和文件大小限制速查表](docs/zh-social-media-text-limits-and-media-specs-cheat-sheet.md) ([Live](https://app.xingyuzhitong.com/guides/zh/social-media-text-limits-and-media-specs-cheat-sheet))
- [A Post Failed on One Platform: How to Find the Cause and Fix It](docs/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok.md) ([Live](https://app.xingyuzhitong.com/guides/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok))
- [海外社媒发布失败怎么办：看懂报错，找到原因](docs/zh-troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok.md) ([Live](https://app.xingyuzhitong.com/guides/zh/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok))
- [Publish to Social Media from Python, Node.js or n8n](docs/call-social-publishing-rest-api-from-python-nodejs-n8n.md) ([Live](https://app.xingyuzhitong.com/guides/call-social-publishing-rest-api-from-python-nodejs-n8n))
- [用 Python、Node.js 或 n8n 把内容发到海外社媒](docs/zh-call-social-publishing-rest-api-from-python-nodejs-n8n.md) ([Live](https://app.xingyuzhitong.com/guides/zh/call-social-publishing-rest-api-from-python-nodejs-n8n))
- [Retry a Failed Social Post Without Posting Twice](docs/retry-failed-social-posts-reschedule-webhooks-api.md) ([Live](https://app.xingyuzhitong.com/guides/retry-failed-social-posts-reschedule-webhooks-api))
- [多平台发布有一个失败了，怎么只重试那一个](docs/zh-retry-failed-social-posts-reschedule-webhooks-api.md) ([Live](https://app.xingyuzhitong.com/guides/zh/retry-failed-social-posts-reschedule-webhooks-api))
- [Get Social Analytics and Answer Comments with an AI Agent or API](docs/pull-social-analytics-and-manage-comments-via-mcp-api.md) ([Live](https://app.xingyuzhitong.com/guides/pull-social-analytics-and-manage-comments-via-mcp-api))
- [让 AI 汇总海外社媒数据、帮你回评论](docs/zh-pull-social-analytics-and-manage-comments-via-mcp-api.md) ([Live](https://app.xingyuzhitong.com/guides/zh/pull-social-analytics-and-manage-comments-via-mcp-api))
- [Organize Many Social Accounts: Groups, Connection Links and Saved Settings](docs/manage-brand-workspaces-account-groups-and-connect-links-via-api.md) ([Live](https://app.xingyuzhitong.com/guides/manage-brand-workspaces-account-groups-and-connect-links-via-api))
- [海外账号多了怎么管：分组、连接链接和账号记忆](docs/zh-manage-brand-workspaces-account-groups-and-connect-links-via-api.md) ([Live](https://app.xingyuzhitong.com/guides/zh/manage-brand-workspaces-account-groups-and-connect-links-via-api))
- [Upload a Large Video Once and Post It to Many Platforms](docs/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms.md) ([Live](https://app.xingyuzhitong.com/guides/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms))
- [大视频只传一次，发到多个海外平台](docs/zh-upload-large-videos-multipart-and-reuse-media-id-across-14-platforms.md) ([Live](https://app.xingyuzhitong.com/guides/zh/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms))
- [Test a Social Publishing Script Without Posting Anything](docs/test-social-publishing-pipelines-with-test-api-keys-and-dryrun.md) ([Live](https://app.xingyuzhitong.com/guides/test-social-publishing-pipelines-with-test-api-keys-and-dryrun))
- [怎么测试社媒发布脚本，又不会真的发出去](docs/zh-test-social-publishing-pipelines-with-test-api-keys-and-dryrun.md) ([Live](https://app.xingyuzhitong.com/guides/zh/test-social-publishing-pipelines-with-test-api-keys-and-dryrun))
- [One Post, Different Text for YouTube, TikTok, X and LinkedIn](docs/customize-titles-captions-hashtags-per-platform-account-overrides.md) ([Live](https://app.xingyuzhitong.com/guides/customize-titles-captions-hashtags-per-platform-account-overrides))
- [一条内容发多个平台，怎么给每个平台写不同的文案](docs/zh-customize-titles-captions-hashtags-per-platform-account-overrides.md) ([Live](https://app.xingyuzhitong.com/guides/zh/customize-titles-captions-hashtags-per-platform-account-overrides))
- [An n8n Workflow That Asks Before It Posts](docs/n8n-workflow-draft-check-approve-publish-social-posts.md) ([Live](https://app.xingyuzhitong.com/guides/n8n-workflow-draft-check-approve-publish-social-posts))
- [用 n8n 自动发社媒，发之前先让人点个头](docs/zh-n8n-workflow-draft-check-approve-publish-social-posts.md) ([Live](https://app.xingyuzhitong.com/guides/zh/n8n-workflow-draft-check-approve-publish-social-posts))
- [How to Post One Carousel to Instagram, TikTok, Threads, X and Bluesky](docs/publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky.md) ([Live](https://app.xingyuzhitong.com/guides/publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky))
- [一组多图，怎么同时发 Instagram、TikTok、Threads、X 和 Bluesky](docs/zh-publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky.md) ([Live](https://app.xingyuzhitong.com/guides/zh/publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky))
- [Schedule LinkedIn Posts to Your Personal Profile](docs/schedule-linkedin-personal-profile-posts.md) ([Live](https://app.xingyuzhitong.com/guides/schedule-linkedin-personal-profile-posts))
- [LinkedIn 个人主页怎么定时发帖](docs/zh-schedule-linkedin-personal-profile-posts.md) ([Live](https://app.xingyuzhitong.com/guides/zh/schedule-linkedin-personal-profile-posts))
- [Schedule YouTube Videos and Shorts Without Opening Studio](docs/schedule-youtube-videos-and-shorts.md) ([Live](https://app.xingyuzhitong.com/guides/schedule-youtube-videos-and-shorts))
- [YouTube 长视频和 Shorts 怎么定时发，不用打开创作者工作室](docs/zh-schedule-youtube-videos-and-shorts.md) ([Live](https://app.xingyuzhitong.com/guides/zh/schedule-youtube-videos-and-shorts))
- [TikTok: Publish Directly or Send to Your Inbox?](docs/tiktok-direct-post-vs-inbox.md) ([Live](https://app.xingyuzhitong.com/guides/tiktok-direct-post-vs-inbox))
- [发 TikTok，直接发布和送到收件箱该怎么选](docs/zh-tiktok-direct-post-vs-inbox.md) ([Live](https://app.xingyuzhitong.com/guides/zh/tiktok-direct-post-vs-inbox))
- [Schedule Instagram Reels, Carousels and Photos](docs/schedule-instagram-reels-carousels-and-photos.md) ([Live](https://app.xingyuzhitong.com/guides/schedule-instagram-reels-carousels-and-photos))
- [Instagram 的 Reels、多图和单图怎么提前排好](docs/zh-schedule-instagram-reels-carousels-and-photos.md) ([Live](https://app.xingyuzhitong.com/guides/zh/schedule-instagram-reels-carousels-and-photos))
- [One Campaign, Three Posts: Facebook, Threads and Pinterest](docs/one-campaign-facebook-threads-pinterest.md) ([Live](https://app.xingyuzhitong.com/guides/one-campaign-facebook-threads-pinterest))
- [一个活动发 Facebook、Threads 和 Pinterest，三条分别怎么写](docs/zh-one-campaign-facebook-threads-pinterest.md) ([Live](https://app.xingyuzhitong.com/guides/zh/one-campaign-facebook-threads-pinterest))
- [Turn a Long Post into a Thread on X, Bluesky and Mastodon](docs/turn-long-posts-into-threads-on-x-bluesky-mastodon.md) ([Live](https://app.xingyuzhitong.com/guides/turn-long-posts-into-threads-on-x-bluesky-mastodon))
- [长文怎么拆成一串，发到 X、Bluesky 和 Mastodon](docs/zh-turn-long-posts-into-threads-on-x-bluesky-mastodon.md) ([Live](https://app.xingyuzhitong.com/guides/zh/turn-long-posts-into-threads-on-x-bluesky-mastodon))
- [Managing Client Social Accounts: Access, Approval and Handover](docs/agency-client-social-accounts-approval-workflow.md) ([Live](https://app.xingyuzhitong.com/guides/agency-client-social-accounts-approval-workflow))
- [帮客户代运营社媒账号，授权、审稿和交接怎么安排](docs/zh-agency-client-social-accounts-approval-workflow.md) ([Live](https://app.xingyuzhitong.com/guides/zh/agency-client-social-accounts-approval-workflow))
- [Turn One Podcast Episode into a Week of Clips](docs/turn-podcast-episodes-into-a-week-of-clips.md) ([Live](https://app.xingyuzhitong.com/guides/turn-podcast-episodes-into-a-week-of-clips))
- [一期播客，怎么变成一周的短视频](docs/zh-turn-podcast-episodes-into-a-week-of-clips.md) ([Live](https://app.xingyuzhitong.com/guides/zh/turn-podcast-episodes-into-a-week-of-clips))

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
