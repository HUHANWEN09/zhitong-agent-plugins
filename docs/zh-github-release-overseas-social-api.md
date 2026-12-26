# 独立开发者出海：如何用官方 API 和单文件 CLI 自动同步发版动态到 X、LinkedIn、Bluesky 与 Discord

对出海独立开发者和开源作者来说，每次发布新版本（GitHub Release / Product Update）后，最容易消耗精力的环节不是写代码，而是把同一份更新日志改写成不同长度和风格，逐一登录 **X、LinkedIn、Bluesky、Mastodon、Telegram、Discord** 甚至 **YouTube / TikTok** 发布。

如果自己写脚本逐个对接各家开放平台，往往要维护一堆 OAuth 开发者应用、Refresh Token 刷新逻辑和媒体分片上传代码；而借助 **Content Distributor by ZHITONG**（`https://app.xingyuzhitong.com`），你只需在 Web 工作台一次性通过官方 OAuth 绑定账号，即可通过 **托管 MCP Server（Claude Code / Codex / Cursor）**、**零依赖单文件 CLI（`zhitong.mjs`）** 或 **OpenAPI REST API（付费版）**，安全合规地完成多平台同步。

---

## 一、支持 15 个海外平台官方 API，一次接入长期省心

Content Distributor by ZHITONG 全部通过各平台官方 API 交互，不依赖模拟点击或浏览器自动化脚本：

- **开发者与社区传播**：X、LinkedIn、Bluesky、Mastodon、Discord、Telegram、Telegraph
- **视频与视觉展示**：YouTube（含 Shorts）、TikTok（官方草稿箱投递）、Instagram、Facebook Pages、Threads、Pinterest、Tumblr、Vimeo

> 平台提供免费版可直接体验 Web 工作台与 MCP 接入；需要脚本直连 REST API 或更高配额时，可按需升级付费版。

---

## 二、两种最适合独立开发者的发版同步方式

### 方式 1：在 Claude Code / Codex / Cursor 中用自然语言发版（托管 MCP）

只需一行命令接入托管 Streamable HTTP MCP 端点，无需本地部署任何 MCP 进程：

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# Codex
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

发版时直接让 AI 代理读取你的 `CHANGELOG.md` 并执行 **`dryRun` 预检 + 人工确认** 两步法：

```text
请读取最新一次 Release 的 CHANGELOG.md，分别为 X、LinkedIn、Bluesky 和 Discord 适配不同长度的英文发版动态。
先调用 dryRun: true 做预检并展示各平台预览与字段检查结果，等我明确回复“确认”后再发布或加入排期队列。
```

### 方式 2：在 CI/CD 或本地发版脚本中调用单文件 CLI（`zhitong.mjs`）与 OpenAPI

- **开发者文档**：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **零依赖单文件 CLI**：[https://app.xingyuzhitong.com/agent/zhitong.mjs](https://app.xingyuzhitong.com/agent/zhitong.mjs)
- **中文 OpenAPI 规范**：[https://app.xingyuzhitong.com/api/agent/v1/openapi.json](https://app.xingyuzhitong.com/api/agent/v1/openapi.json)

实战避坑建议：
1. **务必先 `dryRun`**：校验字数上限、封面/截图尺寸与各平台必填项，避免 CI 脚本把残缺文案群发出去。
2. **善用 `accountOverrides`**：同一张发版海报或演示视频只上传一次，按账号 ID 分别覆盖 X 的精简短文与 LinkedIn/Discord 的结构化更新要点。
3. **自写 HTTP 客户端请设置 `User-Agent`**（例如 `my-release-bot/1.0`），避免部分语言默认 UA 被安全策略拦截。
4. **超时重试复用幂等键（idempotency key）**，先查 `get_post` 再决定是否重试，防止重复发帖。

---

## 相关链接

- **产品官网（含免费版）**：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **功能介绍**：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- **价格方案**：[https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- **开发者文档（MCP / CLI / REST API）**：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **开源 Agent 插件与教程库**：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（Hanwen Hu / ZHITONG）开发与维护。*
