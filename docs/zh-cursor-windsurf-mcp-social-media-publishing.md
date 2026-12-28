# Cursor / Windsurf 接入托管 MCP：让 AI 编程工具直连 15 个海外社媒平台

对于在 **Cursor**、**Windsurf**、**Claude Code** 或 **OpenAI Codex CLI** 里写代码、做独立产品或维护开源项目的开发者来说，写完功能后最打断心流的事，往往是切出编辑器，去 YouTube、TikTok、Instagram、X、LinkedIn、Bluesky 和 Discord 逐个后台贴发版公告和演示视频。

通过 **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 提供的 **托管 Streamable HTTP MCP Server**，你可以在 Cursor 或 Windsurf 里直接连接 15 个海外平台的官方 API——不用在本地跑 MCP 进程，不用脆弱的浏览器模拟脚本，并且内置 `dryRun` 预检防误发。

---

## 1. 托管 MCP 接入地址

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

通过官方 API 统一覆盖 15 个海外平台：
- **长短视频**：YouTube、TikTok（官方草稿箱投递）、Instagram Reels、Vimeo
- **主流社媒与短文**：X、LinkedIn、Facebook Pages、Threads、Bluesky、Mastodon、Tumblr、Pinterest
- **社群与频道**：Telegram、Telegraph、Discord

---

## 2. 在 Cursor 中配置（`.cursor/mcp.json`）

在项目根目录创建或编辑 `.cursor/mcp.json`（或全局 `~/.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

进入 `Cursor Settings -> MCP` 刷新工具列表，按提示完成 Content Distributor by ZHITONG 工作区 OAuth 登录即可生效。

> **其他 AI 客户端快速配置**：
> - **Windsurf / Claude Desktop**：把同一段 `mcpServers` 配置（`url: "https://app.xingyuzhitong.com/api/agent/mcp"`）写入客户端的 MCP 配置文件即可。
> - **Claude Code**：
>   ```bash
>   claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
>   ```
> - **OpenAI Codex CLI**：
>   ```bash
>   codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
>   ```

---

## 3. 推荐的独立开发者发版安全工作流（`dryRun` + 确认）

在 Cursor 对话框中直接基于当前仓库的 `CHANGELOG.md` 发起两步式发版宣传：

```text
1. 调用 content-distributor 的 list_accounts 和 get_setup_status 检查已绑定的账号。
2. 读取本仓库最新的 CHANGELOG.md，为 X、LinkedIn、Bluesky 和 YouTube 分别生成适配各平台字数和风格的发版文案。
3. 先用 dryRun: true 做一次完整预检，把所有参数和缺失项列给我。
4. 在我回复「确认」之前，不要发布也不要排期。
```

这套工作流的三大好处：
- **零误发风险**：`dryRun` 会提前拦截缺失的合规字段（如 YouTube 是否面向儿童、TikTok 选项等）；
- **一稿多端覆写**：同一段演示视频或截图，自动为不同平台匹配最合适的标题、话题标签与链接策略；
- **免费版即可跑通**：可以先用免费版验证完整 MCP 流程，再按需升级更高额度或直接调用 REST API（详见 [定价方案](https://app.xingyuzhitong.com/pricing)）。

---

## 4. 需要集成到 GitHub Actions / 发版脚本？

除了交互式 MCP，Content Distributor 还提供零依赖单文件 CLI（`zhitong.mjs`）和标准 OpenAPI REST API（付费版可用），方便直接接入 CI/CD 自动发版流水线。

---

## 相关链接

- 网页工作台（含免费版）：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 开发者文档（MCP / CLI / REST API）：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 定价方案：[https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- 开源 Agent 插件与实战指南：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
