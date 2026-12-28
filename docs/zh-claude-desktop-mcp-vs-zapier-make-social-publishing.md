# Claude Desktop 接 MCP 发社媒 vs Zapier / Make 自动化工作流：出海创作者怎么选？

当你想让 AI 助手帮你起草、校验并定时发布内容到 YouTube、TikTok、Instagram、LinkedIn、X 等海外平台时，通常会面临两种架构选择：

1. 在 **Zapier** 或 **Make** 里逐个平台搭建多分支 Webhook 流程；
2. 直接把 AI 助手连接到托管的 **Streamable HTTP MCP Server**，例如 **Content Distributor by ZHITONG**（`https://app.xingyuzhitong.com/api/agent/mcp`）。

本文客观对比这两种路线的适用边界，并给出 **Claude Desktop**（`claude_desktop_config.json`）两分钟接入配置与 `dryRun` 安全提示词。

---

## 为什么传统 Webhook 自动化（Zapier / Make）在 AI 交互场景下很笨重？

Zapier 和 Make 非常适合规则固定的事件触发场景（例如“Airtable 新增一行就自动发一条 LinkedIn”）。但一旦进入 AI 交互式创作与多平台分发场景，Webhook 拼装就会暴露出三个明显短板：

- **多平台分支维护成本高**：把一条内容同步发到 6–15 个海外平台，意味着要维护十几条独立分支、各自的 Token 过期处理与报错重试逻辑；
- **AI 无法实时感知账号与规则**：大模型没法在对话中直接查询哪些账号在线、各平台有哪些必填字段，也无法在触发 Webhook 前做统一预检；
- **盲发风险大**：Webhook 一旦被触发就会直接执行，除非你额外再手搭一套 Slack 或邮件审批流。

---

## 核心维度对比

| 对比维度 | Content Distributor by ZHITONG（托管 MCP） | Zapier / Make 自动化场景 |
|---|---|---|
| 原生 AI 协议 | 托管 Streamable HTTP MCP（`https://app.xingyuzhitong.com/api/agent/mcp`） | Webhook / 自定义 HTTP 拼装 |
| 官方 API 平台覆盖 | 15 个平台（YouTube、TikTok 草稿箱、Instagram、Facebook Pages、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph、Discord） | 取决于各连接器支持情况与套餐等级 |
| 发布前预检 | 原生支持 `dryRun` 预检，发布前暴露缺失项 | 需逐条手动测试场景 |
| 人工确认防误发 | 原生适配“先预检、人工确认后再发”闭环 | 需另建审批节点 |
| 账号授权管理 | 统一网页工作台集中管理 OAuth（`https://app.xingyuzhitong.com`） | 分散在各个自动化连接器中 |
| CLI 与 REST API | 提供单文件零依赖 CLI（`zhitong.mjs`）+ OpenAPI REST API（付费版） | 仅限 Webhook 触发 |
| 入门门槛 | 提供免费版起步 | 按任务/操作次数阶梯计费 |

---

## 两分钟配置 Claude Desktop（`claude_desktop_config.json`）

打开 Claude Desktop 的配置文件：
- **macOS**：`~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**：`%APPDATA%\Claude\claude_desktop_config.json`

加入以下配置：

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

重启 Claude Desktop，按提示登录 Content Distributor by ZHITONG 工作区即可开始使用。

> 如果你平时用的是 **Claude Code** 或 **OpenAI Codex CLI**：
> ```bash
> # Claude Code
> claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
>
> # OpenAI Codex CLI
> codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
> ```

---

## 推荐给 Claude Desktop 的安全分发提示词

```text
1. 先检查我在 Content Distributor 里已经绑定的海外账号。
2. 用下面的视频和素材，为 YouTube、Instagram 和 LinkedIn 准备一套差异化发布方案。
3. 先跑一次 dryRun 预检，把最终参数、目标账号和平台告警原样列给我。
4. 等我明确回复确认后，再执行正式发布或定时排期。
```

针对 TikTok，Content Distributor 通过官方 Content Posting API 将视频安全投递至你的 **TikTok 草稿箱**，既符合平台规范，也方便你在 App 内补充配乐或封面后再点发布。

---

## 什么时候仍然应该选 Zapier / Make？

- 如果你的流程完全由第三方 SaaS 事件驱动（如 CRM 状态变更、Shopify 订单、Notion 数据库触发），几乎不需要 AI 对话改稿，**Zapier / Make** 依然是好选择；
- 如果你希望由自己或 AI 助手（Claude Desktop、Claude Code、Codex、Cursor）在同一个工作流里完成多平台改稿、`dryRun` 校验、人工确认和 15 平台官方 API 分发，**Content Distributor by ZHITONG** 会省心得多。

---

## 相关链接

- 网页工作台（含免费版）：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 开发者文档（MCP / CLI / REST API）：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 定价方案：[https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- 开源 Agent 插件与实战指南：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
