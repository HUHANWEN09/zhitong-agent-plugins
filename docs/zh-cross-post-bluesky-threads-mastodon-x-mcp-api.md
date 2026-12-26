# 中文指南：用官方 API 和托管 MCP 一稿四发 Bluesky、Threads、Mastodon 与 X（含 dryRun 安全预检）

海外独立开发者和出海内容团队越来越明显地感受到一个趋势：英文科技与创作者受众不再只集中在 X，而是分散在 **X、Bluesky、Threads、Mastodon** 四个短文与社群平台。每发一条产品更新或开源发版公告，手动在四个网页后台来回复制、改字数、补图片说明，不仅费时，还容易发漏或格式错乱。

本文介绍如何通过 **Content Distributor by ZHITONG** 托管远程 MCP 服务（`https://app.xingyuzhitong.com/api/agent/mcp`），直接在 **Claude、Claude Code、OpenAI Codex CLI 或 Cursor** 中用官方 API 实现 **Bluesky、Threads、Mastodon、X 一稿四发与定时排期**，全程先用 `dryRun: true` 预检再发布，零浏览器爬虫风险。

---

## 四个平台的核心规则与适配要点

| 平台 | 常见字数上限 | 适配要点 | 接口路径 |
| --- | --- | --- | --- |
| **X** | 280 字符（标准档） | 开头直击痛点，1–2 个精准标签，链接简洁 | 官方 API |
| **Bluesky** | 300 字形（graphemes） | 口语化交流感强，原生链接卡片友好，配图建议加 Alt 文本 | 官方 API |
| **Threads** | 500 字符 | 可展开多一两句背景或使用场景，结尾适合抛问题引导讨论 | 官方 API |
| **Mastodon** | 500 字符（多数实例默认） | 靠话题标签发现流量，配图高度重视 Alt 描述 | 官方 API |

**Content Distributor by ZHITONG** 共支持 **15 个海外平台官方 API 分发**：YouTube、TikTok（官方草稿箱）、Instagram、Facebook Pages、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph、Discord（具体可用功能取决于套餐档位、已授权账号权限及平台限制）。提供免费版起步，独立 REST API 需付费版。

---

## 第一步：一条命令挂载托管 MCP 到你的 AI 客户端

### Claude Code
```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

### Cursor / Windsurf / Claude Desktop
在 `.cursor/mcp.json` 或 `claude_desktop_config.json` 中加入：

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

如需同时加载多平台改写与安全护栏技能包，可执行：

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

首次使用时在浏览器完成 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) OAuth 登录，所有社媒账号令牌集中托管在工作台内，无需在本地代码仓保存任何平台密钥。

---

## 第二步：一稿生成四个平台的原生适配文案，并跑 `dryRun` 预检

把你的更新日志或草稿交给 AI 助手，并要求它**先做预检再发布**：

```text
先列出我在 ZHITONG Content Distributor 里已绑定的 Bluesky、Threads、Mastodon 和 X 账号。
根据 docs/release-v2.1.md 的核心更新，为四个平台分别改写符合各自字数上限和社区语气的英文帖子。
先用 dryRun: true 跑完四个平台的发布校验，把最终参数、字数和校验结果展示给我确认，未经批准不要公开。
```

---

## 第三步：核对预检结果后一键定时排期

确认四条文案都没有超字数、目标账号正确、配图校验通过后，下达确认指令：

```text
确认无误。把这四条内容排期到明天 UTC 14:00 同步发布，并返回任务编号。
```

发布完成后，也可以随时在同一个 MCP 对话里查询发布结果、账号与帖子表现数据，或在支持接口的平台上管理评论与消息。

---

## 相关资源

- **产品官网（含免费版）**：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **开发者与 MCP 文档**：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **LLMs 索引文档（`llms.txt`）**：[https://app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)
- **开源 Agent 技能与中英文实战指南**：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- **官方 MCP Registry 标识**：`com.xingyuzhitong/content-distributor`

*个人开发者胡翰文（ZHITONG）维护。*
