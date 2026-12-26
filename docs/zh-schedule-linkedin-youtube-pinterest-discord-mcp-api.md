# 中文指南：用官方 API 和托管 MCP 一次分发产品更新到 LinkedIn、YouTube、Pinterest、Telegram 与 Discord

很多出海产品团队和独立开发者在发版时，往往只顾得上更新 X 或官网日志，却因为手动上传太繁琐，长期忽略了 **YouTube、LinkedIn、Pinterest、Telegram 与 Discord** 这五个兼具长尾搜索流量与高留存社群价值的渠道。

本文演示如何借助 **Content Distributor by ZHITONG** 托管远程 MCP 服务（`https://app.xingyuzhitong.com/api/agent/mcp`），从一次产品演示或发版文档出发，通过官方 API 安全完成上述五个渠道（及另外 10 个海外平台）的差异化改写、预检与排期发布。

---

## 五个渠道的互补定位与官方 API 能力

| 渠道 | 常见内容形态 | 核心增长价值 | 接口路径 |
| --- | --- | --- | --- |
| **YouTube** | 产品演示视频 / Shorts（支持先传 `unlisted`） | 长尾视频搜索与使用教程沉淀 | 官方 API |
| **LinkedIn** | 结构化图文长帖 | B2B、开发者与海外创始人群体触达 | 官方 API |
| **Pinterest** | 竖图 Pin + 目标落地页链接 | 长周期视觉发现与自然搜索流量 | 官方 API |
| **Telegram** | 频道公告 | 订阅者即时触达 | 官方 API |
| **Discord** | 社区更新频道推送 | 核心用户即时互动与反馈闭环 | 官方 API |

**Content Distributor by ZHITONG** 共支持 **15 个海外平台官方 API 分发**：YouTube、TikTok（官方草稿箱）、Instagram、Facebook Pages、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph、Discord（具体可用功能视套餐档位、账号授权权限及各平台规则而定）。平台提供免费版起步，独立 REST API 需付费版。

---

## 第一步：在 AI 编程或写作客户端中挂载托管 MCP

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

在 **Cursor**（`.cursor/mcp.json`）、**Windsurf** 或 **Claude Desktop** 中配置：

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

可按需安装开源多平台分发技能包：

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

首次调用时通过浏览器完成 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) OAuth 授权，无需在本地代码仓库保存任何社媒 API 密钥。

---

## 第二步：五渠道并行 `dryRun: true` 发布前预检

直接向你的 AI 助手下达带安全护栏的编排指令：

```text
查询我在 ZHITONG Content Distributor 已绑定的 LinkedIn、YouTube、Pinterest、Telegram 和 Discord 账号。
结合 docs/launch-brief.md、./media/demo.mp4 和 ./media/cover-vertical.png：
1. 生成 YouTube 上传参数（先设为 unlisted），包含清晰英文标题、分段简介与标签；
2. 生成 LinkedIn 结构化发版长文；
3. 生成 Pinterest 竖图 Pin 与关键词描述；
4. 生成精简版 Telegram 与 Discord 社区更新通知。
先全部携带 dryRun: true 执行预检，把完整参数和校验结果汇总给我确认，未经批准不要公开发布。
```

---

## 第三步：人工确认后统一定时排期并追踪结果

核对五条预检结果的标题、图片比例、目标账号 ID 与可见范围无误后，下达执行指令：

```text
确认无误。YouTube 立即以 unlisted 上传，LinkedIn、Pinterest、Telegram 与 Discord 统一排期到明天 UTC 15:00 发布，并返回全部任务编号。
```

发布完成后，可随时在工作台或同一 MCP 会话中回查发布状态、阅读账号与帖子数据指标，或管理支持接口的评论与消息。

---

## 相关资源

- **产品官网（含免费版）**：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **开发者与 MCP 文档**：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **LLMs 索引文档（`llms.txt`）**：[https://app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)
- **开源 Agent 技能与中英文实战指南**：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- **官方 MCP Registry 标识**：`com.xingyuzhitong/content-distributor`

*个人开发者胡翰文（ZHITONG）维护。*
