# AI Agent 自动发社媒如何避免误发？基于 MCP 的 `dryRun` 预检与人工确认实战指南

把 YouTube、TikTok、Instagram、X、LinkedIn 等海外账号直接交给 **Claude Code**、**OpenAI Codex CLI** 或 **Claude Desktop** 操作，很多开发者和创作者的第一反应是担心“AI 误操作直接发出去”：一句模糊的提示词、漏填一个平台合规字段，或者一次工具调用重试，都可能把半成品内容推送到公开账号。

要让 AI Agent 在生产环境里可靠地协助内容分发，不能只靠系统提示词里写一句“发之前问我”，而应该在协议层把 **起草预检** 和 **正式发布** 彻底拆成两个确定性阶段：

1. **服务端 `dryRun` 预检**：在触碰任何真实发布队列前，先由服务端校验已连接账号、字数上限、媒体格式和各平台必填合规项；
2. **人工显式确认**：用户审阅完预检清单后，才放行正式发布或定时排期。

本文以 **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 的托管 **Streamable HTTP MCP Server**（`https://app.xingyuzhitong.com/api/agent/mcp`）为例，演示如何构建一套安全、合规、可复用的 AI 社媒发布闭环。

---

## 为什么只靠 Prompt 约束不够安全？

大模型擅长改写文案和规划排期，但无法凭空替你校验每个海外平台最新的接口规则：

- **YouTube** 必须明确可见性（`public` / `unlisted` / `private`）以及是否面向儿童（`madeForKids`）；
- **TikTok** 通过官方 Content Posting API 投递，需要明确隐私、评论/合拍/拼接开关与商业声明，且默认先安全送入 **TikTok 草稿箱**，由创作者在 App 内做最终复核；
- **X（280 字符）**、**Bluesky（300 字素）**、**Threads（500 字符）** 与 **LinkedIn** 各自有不同的正文长度、标签与媒体规范。

服务端 `dryRun` 预检可以在用户确认之前，一次性把缺漏字段、失效授权和格式超限全部暴露出来。

---

## 第一步：接入托管 MCP Server（免本地部署）

Content Distributor by ZHITONG 提供基于 **OAuth 2.1** 的托管 Streamable HTTP MCP 入口，无需本地起 Docker，也无需自行申请各平台开发者应用：

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

### Claude Code
```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

### Claude Desktop（`claude_desktop_config.json`）
```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

首次使用时按提示完成 [app.xingyuzhitong.com](https://app.xingyuzhitong.com) OAuth 登录即可（提供免费版体验；如需直接调用 REST API，请参考 [定价方案](https://app.xingyuzhitong.com/pricing)）。

---

## 第二步：四步安全发布闭环

在 Claude Code、Codex 或 Claude Desktop 中，建议固定采用以下四步工作流：

1. **检查工作区与账号状态**：让 Agent 调用 `get_setup_status` 和 `list_accounts`，核对哪些海外渠道已授权就绪。
2. **一稿多端差异化适配**：只上传一次视频或图文素材，再通过 `accountOverrides` 为 YouTube、TikTok 草稿箱、Instagram、Facebook Pages、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph、Discord 等 15 个官方 API 平台分别配置标题、正文与合规字段。
3. **执行 `dryRun: true` 预检**：要求 Agent 先跑预检并输出完整核对表（目标账号、排期时区、缺失或告警项）。
4. **人工确认后放行**：只有当你明确回复“确认发布 / Approved”后，Agent 才发起真正的排期或发布调用。

### 可直接复用的安全提示词模板

```text
先调用 list_accounts 检查我已绑定的 YouTube、TikTok、Instagram 和 Bluesky 账号。
然后用 ./launch-clip.mp4 准备一次多平台发布，并为各平台做差异化适配：
- YouTube：Shorts 标题、简介、标签，visibility=public，madeForKids=false
- TikTok：上传到官方草稿箱，开启评论
- Instagram：Reels 文案与话题标签
- Bluesky：精简到 300 字素以内

请先执行 dryRun=true 预检，把校验结果和定时的时间（明天 09:00 UTC）完整列给我看。
在我明确回复「确认」之前，不要执行任何真实发布或定时排期。
```

---

## 官方 API 合规与账号安全

与容易触发风控验证或封号的浏览器模拟脚本（Playwright/Selenium/Cookie 注入）不同，Content Distributor by ZHITONG 全程仅通过 **15 个平台官方 API 与 OAuth 授权** 完成上传与发布，将账号风险降到最低。

---

## 相关链接

- 网页工作台（含免费版）：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 支持的 15 个海外平台：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- 开发者文档（MCP / CLI / REST API）：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 开源 Agent 插件与实战指南仓库：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
