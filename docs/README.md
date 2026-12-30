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
| #41 | [How to Schedule Social Posts Across Time Zones Without Getting the Hour Wrong](schedule-social-posts-across-timezones-without-mistakes.md) | Post at 9 a.m. in your audience's city, not yours: how time zones, clock changes and queues work, with examples for the web, AI agents and the API. |
| #43 | [Social Media Text Limits and File Sizes: A Cheat Sheet for 15 Platforms](social-media-text-limits-and-media-specs-cheat-sheet.md) | Character limits, file sizes and media rules for 15 social platforms when you publish through their official APIs, plus the mistakes that get posts rejected. |
| #45 | [A Post Failed on One Platform: How to Find the Cause and Fix It](troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok.md) | What the common publishing error codes mean, which ones you can fix yourself, and when to check the platform before you resend. |
| #47 | [Publish to Social Media from Python, Node.js or n8n](call-social-publishing-rest-api-from-python-nodejs-n8n.md) | Working Python and Node.js code that checks a post, schedules it and reads the result, plus two ways to do the same in n8n. |
| #49 | [Retry a Failed Social Post Without Posting Twice](retry-failed-social-posts-reschedule-webhooks-api.md) | Retry only the account that failed, reschedule or cancel safely, and verify signed webhooks so you hear about problems without checking. |
| #51 | [Get Social Analytics and Answer Comments with an AI Agent or API](pull-social-analytics-and-manage-comments-via-mcp-api.md) | Which numbers, comments and messages you can read on each platform, how to get a weekly report from an AI agent, and how to approve replies first. |
| #53 | [Organize Many Social Accounts: Groups, Connection Links and Saved Settings](manage-brand-workspaces-account-groups-and-connect-links-via-api.md) | Use account groups, one-time connection links and saved settings to keep many social accounts in order and avoid posting to the wrong one. |
| #55 | [Upload a Large Video Once and Post It to Many Platforms](upload-large-videos-multipart-and-reuse-media-id-across-14-platforms.md) | Upload a video of up to 4 GB in parts that can resume, then use the same file for several accounts. Includes a Python script and platform size limits. |
| #57 | [Test a Social Publishing Script Without Posting Anything](test-social-publishing-pipelines-with-test-api-keys-and-dryrun.md) | Build and test a publishing script with a key that can't publish, run dry runs before real posts, and handle rate limits and retries correctly. |
| #59 | [One Post, Different Text for YouTube, TikTok, X and LinkedIn](customize-titles-captions-hashtags-per-platform-account-overrides.md) | Write one main text, then change titles, captions, tags and first comments only where a platform or account needs something different. |
| #61 | [An n8n Workflow That Asks Before It Posts](n8n-workflow-draft-check-approve-publish-social-posts.md) | Build an n8n workflow that saves a social post as a draft, checks it, waits for a person to approve, and only then publishes it. |
| #63 | [How to Post One Carousel to Instagram, TikTok, Threads, X and Bluesky](publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky.md) | How many images each platform takes, which size to export, and how to send one carousel to Instagram, TikTok, Threads, X and Bluesky. |
| #65 | [Schedule LinkedIn Posts to Your Personal Profile](schedule-linkedin-personal-profile-posts.md) | Schedule text, image and video posts to your LinkedIn personal profile: limits, formatting, time zones and an API example. |
| #67 | [Schedule YouTube Videos and Shorts Without Opening Studio](schedule-youtube-videos-and-shorts.md) | Schedule YouTube videos and Shorts: the two settings you have to choose, what counts as a Short, and what happens at the scheduled time. |
| #69 | [TikTok: Publish Directly or Send to Your Inbox?](tiktok-direct-post-vs-inbox.md) | Publish a TikTok directly or send it to your inbox? See who writes the caption, where music is added, and when scheduling makes sense. |
| #71 | [Schedule Instagram Reels, Carousels and Photos](schedule-instagram-reels-carousels-and-photos.md) | Schedule Instagram Reels, carousels and photos: the account type you need, limits for each format, covers, cropping and an API example. |
| #73 | [One Campaign, Three Posts: Facebook, Threads and Pinterest](one-campaign-facebook-threads-pinterest.md) | One announcement written three ways for a Facebook Page, Threads and Pinterest, with limits, a full example and one API request. |
| #75 | [Turn a Long Post into a Thread on X, Bluesky and Mastodon](turn-long-posts-into-threads-on-x-bluesky-mastodon.md) | Post a long text as a thread on X, Bluesky and Mastodon. See where it breaks, how to choose the breaks yourself, and what happens if one part fails. |
| #77 | [Managing Client Social Accounts: Access, Approval and Handover](agency-client-social-accounts-approval-workflow.md) | A setup for posting on behalf of clients: whose workspace to use, access without passwords, preview links for approval, and a clean handover. |
| #79 | [Turn One Podcast Episode into a Week of Clips](turn-podcast-episodes-into-a-week-of-clips.md) | Turn one podcast episode into a week of posts: where each piece goes, fixed weekly times with a publishing queue, and one prompt to plan it all. |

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
| #07 | [Buffer 和 Hootsuite 的替代方案：MCP、API 和价格对比](zh-buffer-hootsuite-alternative-mcp-api.md) | 从 MCP、API、支持平台、免费版和价格对比 Buffer、Hootsuite 与 Content Distributor，也写明了哪些情况更适合用 Buffer。 |
| #42 | [跨时区定时发海外社媒，怎么不算错时间](zh-schedule-social-posts-across-timezones-without-mistakes.md) | 人在国内，要按海外当地时间发内容：时区怎么写、夏令时怎么避坑、队列怎么用，附网页、AI 和接口三种做法。 |
| #44 | [15 个海外平台的字数和文件大小限制速查表](zh-social-media-text-limits-and-media-specs-cheat-sheet.md) | 通过官方接口发布时，15 个海外平台的字数、文件大小和素材要求一览，以及最容易被退回的几种情况。 |
| #46 | [海外社媒发布失败怎么办：看懂报错，找到原因](zh-troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok.md) | 看懂常见的发布错误代号：哪些重新登录就好，哪些要改文件或文案，哪些要先去平台上看一眼再重发。 |
| #48 | [用 Python、Node.js 或 n8n 把内容发到海外社媒](zh-call-social-publishing-rest-api-from-python-nodejs-n8n.md) | 用 Python 和 Node.js 检查、排期并读取发布结果的完整代码，以及在 n8n 里的两种接法。 |
| #50 | [多平台发布有一个失败了，怎么只重试那一个](zh-retry-failed-social-posts-reschedule-webhooks-api.md) | 只重试失败的那个账号，安全地改期或取消，并用带签名的回调及时知道哪条内容出了问题。 |
| #52 | [让 AI 汇总海外社媒数据、帮你回评论](zh-pull-social-analytics-and-manage-comments-via-mcp-api.md) | 各平台能看哪些数据、能不能回评论和私信，怎么让 AI 写周报，以及怎么先看过再让它回复。 |
| #54 | [海外账号多了怎么管：分组、连接链接和账号记忆](zh-manage-brand-workspaces-account-groups-and-connect-links-via-api.md) | 用账号分组、一次性连接链接和账号记忆管好一批海外账号，避免发错号，也不用互相要密码。 |
| #56 | [大视频只传一次，发到多个海外平台](zh-upload-large-videos-multipart-and-reuse-media-id-across-14-platforms.md) | 最大 4 GB 的视频分段上传，断网能接着传，传好后多个账号共用。附 Python 脚本和各平台大小上限。 |
| #58 | [怎么测试社媒发布脚本，又不会真的发出去](zh-test-social-publishing-pipelines-with-test-api-keys-and-dryrun.md) | 用不会真正发布的测试密钥开发脚本，正式发布前先预检，并正确处理调用上限和重试。 |
| #60 | [一条内容发多个平台，怎么给每个平台写不同的文案](zh-customize-titles-captions-hashtags-per-platform-account-overrides.md) | 主文案只写一次，再按平台或账号单独改标题、文案、标签和首条评论，附接口写法和给 AI 的指令。 |
| #62 | [用 n8n 自动发社媒，发之前先让人点个头](zh-n8n-workflow-draft-check-approve-publish-social-posts.md) | 用 n8n 搭一条发帖流程：先存草稿、做预检，等人点头之后才发布。附节点设置和可以直接导入的示例。 |
| #64 | [一组多图，怎么同时发 Instagram、TikTok、Threads、X 和 Bluesky](zh-publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky.md) | 各平台一条能放几张图、导出多大尺寸合适，以及怎样把一组多图同时发到 Instagram、TikTok、Threads、X 和 Bluesky。 |
| #66 | [LinkedIn 个人主页怎么定时发帖](zh-schedule-linkedin-personal-profile-posts.md) | LinkedIn 个人主页怎么定时发文字、图片和视频：字数和文件限制、排版、时区，以及接口示例。 |
| #68 | [YouTube 长视频和 Shorts 怎么定时发，不用打开创作者工作室](zh-schedule-youtube-videos-and-shorts.md) | YouTube 长视频和 Shorts 怎么定时发：必须选的两项设置、什么算 Shorts、到点之后会发生什么，以及每天能发几条。 |
| #70 | [发 TikTok，直接发布和送到收件箱该怎么选](zh-tiktok-direct-post-vs-inbox.md) | 发 TikTok 是直接发布还是送到收件箱？对比谁来写文案、在哪里加音乐、能不能定时，以及接口怎么写。 |
| #72 | [Instagram 的 Reels、多图和单图怎么提前排好](zh-schedule-instagram-reels-carousels-and-photos.md) | Instagram 的 Reels、多图和单图怎么提前排好：账号要求、每种形式的限制、封面、裁剪和接口示例。 |
| #74 | [一个活动发 Facebook、Threads 和 Pinterest，三条分别怎么写](zh-one-campaign-facebook-threads-pinterest.md) | 同一个活动，发 Facebook 主页、Threads 和 Pinterest 该怎么分别写。附各平台限制、完整例子和一次发三条的请求。 |
| #76 | [长文怎么拆成一串，发到 X、Bluesky 和 Mastodon](zh-turn-long-posts-into-threads-on-x-bluesky-mastodon.md) | 长文怎么拆成一串发到 X、Bluesky 和 Mastodon：会在哪里断开、怎么自己决定断点，发到一半失败了怎么办。 |
| #78 | [帮客户代运营社媒账号，授权、审稿和交接怎么安排](zh-agency-client-social-accounts-approval-workflow.md) | 帮客户代运营社媒账号：工作区归谁、不给密码怎么授权、怎样用预览链接审稿，合作结束怎么交接。 |
| #80 | [一期播客，怎么变成一周的短视频](zh-turn-podcast-episodes-into-a-week-of-clips.md) | 把一期播客变成一周的短视频：哪段发哪里、用发布队列设好固定时段，再用一段话让 AI 排完整周。 |
