# 如何用 Claude Code 和 MCP 一键分发内容到 YouTube、TikTok、Instagram 等 15 个海外平台（官方 API 合规实战）

对于出海独立开发者、内容创作者和自动化工作流玩家来说，每次剪完一条短视频或写完一篇更新公告，都要在 **YouTube、TikTok、Instagram、Facebook、Threads、LinkedIn、X、Bluesky、Mastodon** 之间来回切网页、传文件、改文案、设定时，极其消耗精力。

随着 **MCP（Model Context Protocol）** 成为 Claude Code、Codex、Cursor 和 Claude Desktop 的通用扩展标准，现在你可以直接在终端里用自然语言指挥 AI 智能体，通过**官方平台 API**把视频、图片和文字安全地分发或定时排程到多个海外社媒平台。

本文将介绍如何使用 **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 提供的官方托管远程 MCP 服务（Streamable HTTP），在 3 分钟内完成 Claude Code 接入，并建立带 `dryRun` 预览与人工确认的安全发布流水线。

---

## 为什么选择托管远程 MCP + 官方 API（而不是本地脚本或浏览器自动化）？

很多开发者最初会尝试用 Playwright / Puppeteer 模拟点击网页，或者自己维护十几个平台的 OAuth 刷新逻辑，但很快会踩坑：

1. **风控与封号风险高**：非官方模拟登录或自动化脚本极易触发 YouTube、TikTok、Instagram 的风控验证甚至封号。
2. **OAuth 维护成本极高**：每个平台的 Token 过期策略、回调域名、媒体分片上传和审核权限都不一样。
3. **无安全护栏**：让 AI Agent 直接调无保护的发帖接口，一旦参数传错就会把半成品直接发到公网。

**[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 采用**官方平台 API** 连接 15 个海外平台，并对外暴露标准 **Streamable HTTP 托管远程 MCP 端点**（无需本地拉起 Docker 或维护长驻进程），同时内置 `dryRun` 预览校验机制。

### 支持的 15 个海外平台

| 分类 | 平台 | 说明 |
|---|---|---|
| 短视频 / 视频 | YouTube、TikTok（草稿）、Vimeo | 走官方 API；TikTok 通过官方接口投递为草稿供最终确认 |
| 视觉与主流社媒 | Instagram、Facebook Pages、Pinterest | 支持 Reels/图文/定时排程 |
| 短文与开发者社区 | X、Threads、LinkedIn、Bluesky、Mastodon、Tumblr | 一套指令适配不同字数与标签规范 |
| 频道与社群 | Telegram、Telegraph、Discord | 适合产品更新播报与社群同步 |

---

## 第一步：在浏览器完成账号授权并生成 MCP 凭证

1. 访问 **[app.xingyuzhitong.com](https://app.xingyuzhitong.com)** 注册或登录（提供免费版体验；独立 REST API 需付费版，详见 [Pricing](https://app.xingyuzhitong.com/pricing)）。
2. 在工作台通过各平台**官方 OAuth** 授权绑定你需要分发的账号（如 YouTube 频道、TikTok 账号、Instagram 专业号、X、LinkedIn、Bluesky 等）。
3. 进入 **[Developers / MCP 设置页](https://app.xingyuzhitong.com/developers)**，创建一个用于 AI 智能体的访问凭证。

---

## 第二步：将远程 MCP 接入 Claude Code（一行命令）

Content Distributor by ZHITONG 的官方托管远程 MCP 端点为：

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

在终端执行以下命令即可挂载到 Claude Code：

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

如果你同时使用 **Codex**、**Claude Desktop** 或 **Cursor**，也可以直接配置同一条 Streamable HTTP 端点，或使用配套插件仓库 **[HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)**。

---

## 第三步：在 Claude Code 中执行「安全预览 + 确认后发布」工作流

接入完成后，启动 `claude`，建议始终采用**先 `dryRun` 校验、再人工确认提交**的规范流程：

### 示例 1：一条本地短视频同步分发至 YouTube Shorts + TikTok 草稿 + Instagram Reels

> 「先列出我已绑定的 YouTube、TikTok 和 Instagram 账号，然后用 `dryRun` 模式预览把当前目录的 `demo-launch.mp4` 分发到这三个平台的标题、简介、标签和定时时间（明天上午 9 点 UTC）。不要立刻真实发布，等我确认。」

Claude Code 会先调用 MCP 工具读取已绑定账号列表并运行 `dryRun` 参数检查（核对文件格式、平台字数限制与目标账号），把完整清单展示给你。确认无误后，再回复：

> 「确认按上面的参数执行排程。」

### 示例 2：版本发布公告一键同步 X + Threads + LinkedIn + Bluesky + Mastodon

> 「读取当前仓库最新的 `CHANGELOG.md`，为 LinkedIn 写一段专业向更新说明，为 X / Threads / Bluesky / Mastodon 分别生成符合各自字数限制的短文案，先 `dryRun` 给我看，确认后再统一发布。」

---

## 常见问题（FAQ）

### 1. 这和 Buffer / Hootsuite 有什么区别？
Buffer 和 Hootsuite 偏重传统团队的网页端排期后台；**Content Distributor by ZHITONG** 面向创作者、独立开发者与 AI 工作流，除了 Web 工作台外，把 **15 个海外平台的官方 API 能力**直接封装成 **Hosted MCP Server** 与 **REST API**，非常适合在 Claude Code、Codex 等编码/创作终端内闭环完成「生成素材 -> 校对文案 -> 定时分发」。

### 2. 有免费版吗？
有。可以在 [app.xingyuzhitong.com](https://app.xingyuzhitong.com) 免费开始使用；需要独立 REST API 或更高配额时可在 [Pricing 页面](https://app.xingyuzhitong.com/pricing) 按需升级。

### 3. 如何保障账号安全？
全程使用各平台官方 OAuth 与官方 API，不模拟浏览器操作；AI 调用支持 `dryRun` 预演与显式确认，避免误发。

---

## 相关链接

- 官网工作台：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 产品功能与平台列表：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- 价格方案：[https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- 开发者与 MCP 文档：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- AI Agent 插件与指南仓库：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
