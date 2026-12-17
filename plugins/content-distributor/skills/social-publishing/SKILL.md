---
name: social-publishing
description: "Publish, schedule, and manage posts on the user's own connected social accounts (YouTube, TikTok, Instagram, Facebook, Threads, X, LinkedIn, LinkedIn Pages, Pinterest, Bluesky, Mastodon, Tumblr, Telegram, Telegraph, and Vimeo) through Content Distributor. Use when the user wants to post or cross-post content, schedule posts, check whether a post went out, see analytics, or reply to comments and direct messages."
---

# ZHITONG 内容分发 / Content Distributor

MCP (Streamable HTTP): https://app.xingyuzhitong.com/api/agent/mcp

先调用 `get_usage_guide`（可先读 MCP 初始化说明），以线上手册为准。REST 客户端请读取[完整指南 / Full usage guide](https://app.xingyuzhitong.com/api/agent/v1/guide)。
Start with `get_usage_guide` or the MCP initialization instructions. Use the live guide as the source of truth.

## 发帖前核对表 / Pre-publish checklist

1. 核对工作区与账号 / Verify workspace and accounts
2. 分填正文与话题 / Separate body and hashtags
3. 补平台字段及单账号覆盖 / Fill platform fields and account overrides
4. 选择时间或队列 / Choose a time or queue
5. 先预检，再补齐字段 / Dry-run and fill in fields
6. 交给用户确认 / Hand off for user confirmation

由用户选择 TikTok 可见范围、互动及商业声明，和 YouTube 儿童受众。AI 不替用户预设这些选项或开启 TikTok 直发。 发布、删除、回复及私信前，取得用户对具体内容和操作的明确确认。

The user chooses TikTok visibility, interactions and commercial disclosures, and YouTube Made for Kids. Never preset these choices or enable TikTok direct publishing for the user. Get explicit confirmation from the user of the exact content and action before publishing, deleting, replying or sending a direct message.
