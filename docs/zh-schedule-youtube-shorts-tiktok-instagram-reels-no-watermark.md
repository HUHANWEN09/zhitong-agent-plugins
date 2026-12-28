# YouTube Shorts、TikTok 草稿箱与 Instagram Reels 无水印同步发布指南（官方 API 防风控实操）

竖屏短视频是目前海外创作者和出海团队杠杆率最高的内容形态，但每天把同一条 9:16 成片分别上传到 **YouTube Shorts**、**TikTok** 和 **Instagram Reels**，非常耗费精力。更糟的是，两种常见的“偷懒做法”往往会悄悄拉低流量甚至连累账号安全：

1. **先发一个平台、再下载带水印的视频搬运到其他平台**：各大平台普遍会对带竞品水印的视频降权限流；
2. **使用非官方浏览器模拟点击或 Cookie 脚本自动发片**：频繁异常登录极易触发风控验证、隐形限流甚至封号。

本文介绍一套全程基于 **平台官方 API** 的干净工作流：通过 **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** 只需上传一次纯净母片，即可无水印、差异化同步分发至 YouTube Shorts、TikTok 官方草稿箱、Instagram Reels 及另外 12 个海外平台。

---

## 1. 准备一份纯净的 9:16 竖屏母片

在任何平台发布之前，先从剪辑软件导出一份无平台水印的原始母片：

- **画面比例**：`9:16` 竖屏（`1080×1920`）
- **视频时长**：建议控制在 `30–55 秒`（各平台短视频推荐池兼容性最佳，也支持更长规格）
- **封装格式**：MP4（H.264 视频 + AAC 音频），不带任何第三方平台贴纸或水印
- **安全区预留**：字幕和核心画面放在中间安全区内，避免被 YouTube、TikTok、Instagram 底部文案和右侧按钮遮挡

---

## 2. 为什么必须走官方 API + 分平台差异化参数？

把完全相同的标题和标签硬套到所有平台，通常会导致某些平台表现平平或校验报错，因为各平台的推荐逻辑与必填字段并不相同：

| 平台 | 官方 API 投递方式 | 重点差异化配置 |
|---|---|---|
| **YouTube Shorts** | 通过官方 YouTube Data API 直发或定时 | 偏搜索友好的清晰标题（≤100 字符）、精简简介、明确 `visibility` 与 `madeForKids` 合规标记 |
| **TikTok** | 通过官方 Content Posting API 送入 **TikTok 草稿箱** | 先安全入草稿箱，既严格合规，又方便在手机 App 内补充原生热门配乐或选封面后再发布 |
| **Instagram Reels** | 通过官方 Meta Graph API 直发或定时 | 首行放强吸引钩子，搭配 3–5 个精准垂直话题标签 |
| **其余 12 个海外渠道** | 官方 API（Facebook Pages、Threads、X、LinkedIn、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph、Discord） | 自动适配各平台字数上限（如 X 280 字符、Bluesky 300 字素） |

---

## 3. 在网页工作台或 AI 客户端（MCP）中一键跑通

你可以在 **Content Distributor by ZHITONG** 网页工作台（`https://app.xingyuzhitong.com`，提供免费版）直接操作，也可以在 **Claude Code**、**OpenAI Codex CLI**、**Cursor**、**Windsurf** 或 **Claude Desktop** 中接入托管 **Streamable HTTP MCP Server**：

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

### 推荐的安全两步提示词（先 `dryRun` 预检，人工确认再发）

```text
1. 调用 content-distributor 的 list_accounts 核对已绑定的 YouTube、TikTok 和 Instagram 账号。
2. 使用本地母片 ./master-vertical-clip.mp4 准备一稿三发，并按平台分别定制：
   - YouTube：偏搜索友好的 Shorts 标题、简介，visibility=public，madeForKids=false
   - TikTok：投递至官方草稿箱，开启评论
   - Instagram：Reels 钩子文案 + 4 个精准垂直标签
3. 先执行 dryRun=true 预检，把完整参数校验结果与定时时间列给我看。
4. 在我明确回复「确认」之前，不要正式上传或排期。
```

服务端 `dryRun` 预检会在接触真实发布队列前提前拦截漏填字段或超长文案，确保“零误发”。

---

## 4. 需要对接本地剪辑脚本或 CI 流水线？

如果你习惯在渲染脚本结束后自动入队，还可以使用单文件零依赖 CLI（`zhitong.mjs`）或标准 OpenAPI REST API（付费版可用，详见 [定价方案](https://app.xingyuzhitong.com/pricing) 与 [开发者文档](https://app.xingyuzhitong.com/developers)）。

---

## 相关链接

- 网页工作台（含免费版）：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 支持的 15 个海外平台：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- 开发者文档（MCP / CLI / REST API）：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 开源 Agent 插件与实战指南仓库：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
