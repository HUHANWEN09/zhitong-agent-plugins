# Publer 和 Metricool 的 AI Agent / 官方 API 替代方案：15 个海外平台托管 MCP 实测对比

很多出海创作者和内容团队最早会选用 **Publer** 或 **Metricool**，因为两者的网页日历直观、覆盖的主流社媒也不少。但一旦你想把 **Claude Code**、**OpenAI Codex CLI**、**Cursor**、**Devin Desktop** (formerly Windsurf)、**Claude Desktop** 或自动化发版脚本接入社媒分发，传统以网页操作为核心的排期工具就会遇到瓶颈：

- 缺少原生的 **托管 Streamable HTTP MCP Server** 与服务端 `dryRun` 防误发预检；
- 面向独立开发者与 CI/CD 的脚本化能力（单文件 CLI / 标准 OpenAPI REST API）门槛高或需高价套餐；
- 很难在同一个工作台里同时打通视频主流平台与 **Bluesky**、**Mastodon**、**Telegram**、**Telegraph**、**Discord** 等技术/社群渠道。

**[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 专为同时需要网页工作台与 AI Agent / API 自动化的创作者和开发者打造，底层全程通过 **15 个海外平台的官方 API** 合规接入。

---

## 核心能力横向对比

| 对比维度 | Content Distributor by ZHITONG | Publer / Metricool |
|---|---|---|
| 产品定位 | 网页工作台 + AI 原生托管 MCP + CLI + OpenAPI | 网页日历排期与数据分析套件 |
| 托管 Streamable HTTP MCP | **原生支持**（`https://app.xingyuzhitong.com/api/agent/mcp`，OAuth 2.1，内置 `dryRun`） | Publer 偏网页端；Metricool 侧重数据分析连接器 |
| 官方 API 平台覆盖 | **15 个平台**：YouTube、TikTok（直发或官方草稿箱）、Instagram、Facebook Pages、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph、Discord | 主流社媒覆盖较好，社群与去中心化渠道支持不一 |
| 服务端 `dryRun` 预检 | **内置支持**，发布或排期前提前校验必填项与字数 | 以网页端人工预览为主 |
| 零依赖 CLI 与 REST API | 单文件 `zhitong.mjs` + 标准 OpenAPI REST API（付费版） | 接口权限多绑定高阶套餐 |
| 免费体验 | **提供免费版**（可直接体验网页端与托管 MCP） | 免费版有频道或排期条数限制 |

---

## 两行命令接入 AI 客户端

无需本地起 Docker 或自建 OAuth 应用，直接连接托管 MCP 入口：

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

### 安全发布提示词模板

```text
1. 调用 content-distributor 的 list_accounts 检查已绑定的 YouTube、TikTok、Instagram、LinkedIn 与 X 账号。
2. 用 ./product-demo.mp4 为各平台生成差异化文案与合规配置（TikTok 投递直发或官方草稿箱，YouTube 明确 visibility 与 madeForKids）。
3. 先跑一次 dryRun=true 预检，把校验结果和定时时间完整列给我。
4. 在我明确回复「确认」之前，不要正式发布或排期。
```

---

## 选型建议

- 如果你的核心诉求是广告投放报表、代运营客户多级审批门户或纯手动网页日历，**Publer / Metricool** 依然值得考虑；
- 如果你希望用一个纯官方 API 底座同时满足 **网页工作台、单文件 CLI、OpenAPI REST API 以及 Claude/Codex/Cursor 托管 MCP**，且覆盖 15 个海外平台，**Content Distributor by ZHITONG** 会顺手得多。

---

## 相关链接

- 网页工作台（含免费版）：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 支持的 15 个官方 API 平台：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- 定价方案：[https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- 开发者文档（MCP / CLI / REST API）：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 开源 Agent 插件与双语指南仓库：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
