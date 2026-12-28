# 单文件零依赖 CLI + REST API 多平台社媒定时发布指南（`zhitong.mjs` + 托管 MCP）

大多数面向开发者的社媒排期工具往往走向两个极端：
- **重型自托管套件**：需要维护 Docker Compose、数据库、缓存，还要自己去逐个平台申请 YouTube、TikTok、Meta 开发者审核；
- **臃肿的全局 npm CLI**：装上几十上百个依赖包，只为了在 CI 或终端里发一条定时动态。

**[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 提供了一条更轻量的路线：一个 **单文件零依赖 CLI（`zhitong.mjs`）**、一套标准 **OpenAPI REST API**，外加一个 **托管 Streamable HTTP MCP Server**——底层全部基于 **15 个海外平台的官方 API**。

---

## 统一覆盖 15 个官方 API 平台

一套工具即可管理以下全部渠道：
- **视频平台**：YouTube、TikTok（官方草稿箱）、Vimeo
- **图文与主流社媒**：Instagram（Feed / Reels / 轮播）、Facebook Pages、Pinterest
- **文字与开发者社区**：X（Twitter）、Threads、LinkedIn、Bluesky、Mastodon、Tumblr
- **频道与社群**：Telegram、Telegraph、Discord

---

## 1. 单文件零依赖 CLI（`zhitong.mjs`）

在 Shell 脚本、Cron 定时任务、GitHub Actions 或本地自动化流水线中，无需安装任何 npm 依赖树，直接下载单文件 Node.js CLI 即可运行：

```bash
curl -fsSL https://app.xingyuzhitong.com/agent/zhitong.mjs -o zhitong.mjs
node zhitong.mjs --help
```

在 **[app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)** 获取工作区凭证即可调用（网页端与 MCP 提供免费版体验；直接调用 REST API 与 CLI 需付费版，详见 [定价方案](https://app.xingyuzhitong.com/pricing)）。

### 典型自动化场景
- **开源发版自动同步**：在 GitHub Actions 监听 Tag 推送，自动把 Release Notes 分发或排期到 X、Threads、LinkedIn、Bluesky、Mastodon、Telegram 与 Discord。
- **短视频渲染后自动入队**：本地剪辑或渲染完一条竖屏视频后，一次上传即可同时分发至 YouTube Shorts、TikTok 官方草稿箱与 Instagram Reels，并按账号覆盖不同标题与标签。
- **CI 内置 `dryRun` 预检**：在真正入队前先运行 `dryRun`，如果文案超长或漏填平台合规项，直接在流水线里快速失败报错，避免半途发布失败。

---

## 2. 标准 OpenAPI REST API

如果你想在 Python、Go、Rust 或 TypeScript 服务里直接集成，无需封装 CLI，直接拉取线上 OpenAPI 规范即可：

- **OpenAPI 规范地址**：`https://app.xingyuzhitong.com/api/agent/v1/openapi.json?lang=en`
- **开发者快速入门**：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)

OAuth 令牌刷新、大视频断点续传以及各平台官方接口协议均由 Content Distributor 统一托管，你的业务脚本只需发送一次标准化请求，并按需附带 `accountOverrides`。

---

## 3. 与托管 Streamable HTTP MCP 双模协同

在脚本化发版之外，如果你希望在 **Claude Code**、**OpenAI Codex CLI**、**Claude Desktop** 或 **Cursor** 里用自然语言起草、预检和排期，可以同时把同一个工作区接到托管 MCP 入口（`https://app.xingyuzhitong.com/api/agent/mcp`，OAuth 2.1）：

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

---

## 方案对比一览

| 方案类型 | 需要自建服务器 / Docker？ | 官方平台 API？ | 最适合人群 |
|---|---|---|---|
| 自托管开源套件（如 Postiz） | 是（Docker + 数据库 + 自申请各平台 OAuth） | 需自行完成各平台应用审核 | 有运维精力、强自托管需求团队 |
| **Content Distributor（`zhitong.mjs` + REST + MCP）** | **否**（单文件 + 托管 OAuth） | **是（15 个海外平台）** | 独立开发者、出海创作者、CI 流水线与 AI Agent |

---

## 相关链接

- 网页工作台：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 产品与 15 平台能力：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- 定价方案：[https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- 开发者文档：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 开源 Agent 插件与实战指南：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
