# 让 AI 汇总海外社媒数据、帮你回评论

六个平台就要开六个 App，每天看数据、翻评论。其实可以让 AI 一次收齐，写好回复草稿，你点头的它才发。

下面说清楚能看什么、能回什么，以及各平台不允许做什么。

---

## 能看哪些数据

| 想看什么 | AI 用的工具 | REST 接口 |
|---|---|---|
| 所有账号的概况 | `get_analytics_summary` | `GET /analytics/summary` |
| 某个账号的详情 | `get_account_insights` | `GET /accounts/{accountId}/insights` |
| 每条内容的表现 | `get_content_performance` | `GET /analytics/content` |
| 某一条的实时数据 | `get_post_metrics` | `GET /posts/{postId}/metrics` |
| 发成功和失败了多少 | `get_publishing_stats` | `GET /publishing-stats` |

可以查 1 到 90 天。通过 AI 或接口查超过 7 天的数据，需要 Pro Plus 及以上套餐。

---

## 怎么看才不会误会

- **没有数据不等于 0。** 平台没提供的数字，返回里会说明。让 AI 写「暂无」，别写成 0。
- **各平台的「播放」不是一回事。** 每家算法不同，只在同一个平台内部比较。
- **X 比较特殊。** 账号数据里不含 X，但可以查单条帖子的数据。
- **Telegram** 不提供单条数据。
- **Facebook 主页的收入是预估值**，和实际到账可能有出入。

---

## 让 AI 写周报

```text
用内容分发给我做一份最近 7 天的账号报告。
每个账号写：发了几条、播放和互动、表现最好的一条和链接。
只在同一个平台内部比较。
没有的数字写「暂无」。最后给三条下周可以试的建议。
```

---

## 评论能做到什么程度

评论功能需要付费套餐。

| 平台 | 查看 | 回复 | 隐藏 |
|---|---|---|---|
| **Facebook 主页** | 可以 | 可以 | Facebook 允许时可以 |
| **Instagram** | 可以 | 可以 | 可以 |
| **Threads** | 可以 | 可以 | 可以 |
| **TikTok** | 可以，要逐条视频查 | 可以 | 可以 |
| **Bluesky、Mastodon** | 可以 | 只能回自己帖子下的 | 不可以 |
| **Tumblr** | 可以 | 不可以 | 不可以 |
| **YouTube** | 不可以，请用 YouTube 工作室 | 不可以 | 不可以 |

- **TikTok 评论要单独授权一次。** 先在网页工作台连接好。TikTok 上还能给评论点赞，也能删除自己写的评论。
- **别人的评论删不了**，支持隐藏的平台可以隐藏。
- **可以在自己的帖子下主动发评论**，支持 X、Bluesky、Mastodon 和 TikTok，比如补个链接或更正。

---

## 怎么放心地让 AI 回复

```text
看一下内容分发里最近两天的新评论。
跳过垃圾评论和只有表情的。真正的提问都写一条回复草稿，用对方的语言。
按「评论、我的回复、链接」列出来。
只发我同意的，一个字都不要改。
```

回复一发出去就是公开的。你给了原话，AI 会照发；如果是 AI 写的，先看一遍再同意。

---

## 私信

Facebook 主页收到的私信可以查看和回复。Mastodon 的私信只能看。Threads 不向其他应用开放私信。Instagram 的私信权限还在等 Meta 审核，目前请用 Instagram App 处理。

私信和评论都是实时从平台读取的，我们不留存。

---

## 常见错误

- **发出去一小时就下结论。** 有些平台的数据要一天甚至更久才出来。
- **用 Pro 套餐让 AI 查 90 天。** 会收到升级提示。改查 7 天，或到网页工作台的数据页看。
- **让 AI 自动回复。** 公开说错一句话，代价比省下的那一分钟大。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [连接 Claude Code](https://app.xingyuzhitong.com/guides/zh/claude-code-mcp-overseas-publishing) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
