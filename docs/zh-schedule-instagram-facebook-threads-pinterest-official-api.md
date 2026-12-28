# Instagram、Facebook 主页、Threads 与 Pinterest 怎么一站式定时发布？官方 API + MCP 视觉内容分发指南

对于出海视觉创作者、独立品牌和电商内容团队来说，**Instagram**（Reels / 图文 / 轮播）、**Facebook Pages**、**Threads** 与 **Pinterest** 是获取持续自然曝光的四大核心视觉阵地。但如果每次上新或每周发素材都要在这四个后台（外加 **YouTube** 和 **TikTok**）之间来回上传、改文案、设定时，效率会大打折扣。

通过 **[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)**，你可以在同一个工作台里通过 **官方 API** 接入这四个视觉平台（及另外 11 个海外渠道，共 **15 个官方 API 平台**），既支持网页端排期，也支持单文件 CLI（`zhitong.mjs`）以及在 **Claude Code**、**OpenAI Codex CLI**、**Cursor**、**Windsurf**、**Claude Desktop** 中直接用托管 MCP 调度。

---

## 1. 一份视觉素材，按四个平台规则差异化适配

同一张产品图或竖屏演示视频只需上传一次，通过分账号覆写（`accountOverrides`）即可为四个平台生成最对胃口的元数据：

| 平台 | 官方 API 支持能力 | 推荐差异化适配策略 |
|---|---|---|
| **Instagram** | 图文、Reels、多图轮播（官方 Meta Graph API） | 首行放强视觉钩子，正文简洁，配 3–5 个精准垂直标签 |
| **Facebook Pages** | 原生视频与图文动态（官方 Meta Pages API） | 补充完整背景说明与明确行动指引/落地页链接 |
| **Threads** | 500 字符以内图文/视频动态（官方 Threads API） | 轻松自然的幕后交流语气，避免堆砌大量标签 |
| **Pinterest** | 含标题、描述、目标链接与看板的 Pin（官方 Pinterest API） | 偏搜索友好的关键词标题与长尾描述，承接长期视觉搜索流量 |

---

## 2. 为什么必须坚持官方 API 接入？

Meta 系（Instagram、Facebook Pages、Threads）与 Pinterest 对非官方浏览器自动化、共享 Cookie 与模拟点击脚本的风控非常严格。Content Distributor by ZHITONG 全程仅走 **官方 OAuth 与官方平台接口**，统一托管令牌刷新与媒体上传，最大程度保障品牌与创作者账号安全。

---

## 3. 用 AI Agent 跑通视觉内容排期（先 `dryRun` 预检）

将 MCP 客户端接入托管 **Streamable HTTP MCP Server**（`https://app.xingyuzhitong.com/api/agent/mcp`），按两步安全提示词执行：

```text
1. 调用 content-distributor 的 list_accounts 核对已绑定的 Instagram、Facebook Pages、Threads 和 Pinterest 账号。
2. 使用 ./product-showcase.mp4（Pinterest 配图用 ./pin-cover.jpg）准备一稿四发：
   - Instagram：Reels 开头钩子文案 + 4 个垂直话题标签
   - Facebook Pages：精炼产品介绍 + 落地页链接 https://example.com
   - Threads：400 字符以内轻松分享口吻的动态
   - Pinterest：偏搜索友好的 Pin 标题、长尾描述与目标网址
3. 先执行 dryRun=true 预检，把校验结果、目标账号与定时时间（周四 15:00 UTC）完整列给我。
4. 在我明确回复「确认」之前，不要正式发布或排期。
```

---

## 4. 一套工作流无缝覆盖 15 个海外平台

如果同一次视觉素材还需要同步分发到 **YouTube Shorts**、**TikTok（官方草稿箱）**、**X**、**LinkedIn**、**Bluesky**、**Mastodon**、**Tumblr**、**Vimeo**、**Telegram**、**Telegraph** 或 **Discord**，只需在同一次排期里勾选对应账号即可。

- 网页工作台与托管 MCP **提供免费版**体验；
- 付费版提供标准 **OpenAPI REST API** 与零依赖单文件 CLI（`zhitong.mjs`），方便接入自动化素材管线（详见 [定价方案](https://app.xingyuzhitong.com/pricing)）。

---

## 相关链接

- 网页工作台（含免费版）：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- 支持的 15 个官方 API 平台：[https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- 开发者文档（MCP / CLI / REST API）：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- 开源 Agent 插件与双语指南仓库：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*由个人开发者胡翰文（ZHITONG）独立开发与维护。*
