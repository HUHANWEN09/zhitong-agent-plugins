# 一次写好，同时发 Bluesky、Threads、Mastodon 和 X

Bluesky、Threads、Mastodon 和 X 看着差不多，同一段文字却很难四边都合适。字数限制不同，读的人习惯也不同。这篇讲一个简单的办法：写一次，快速改成四版，一起发出去。

---

## 先记住这几个限制

| | 字符数 | 需要知道的 |
|---|---|---|
| **X** | 280 | 带链接的内容更耗点数 |
| **Bluesky** | 300 | 一句平实的话加链接，效果就不错 |
| **Threads** | 500 | 像聊天的内容比公告更合适 |
| **Mastodon** | 500 | 很多站点看重图片描述和内容警告 |

Mastodon 的 500 是常见的默认值，有的站点允许更长。X 按加权字符计算，一个汉字算两个。

---

## 从最短的版本写起

先按 X 的 280 个字符写。写不下，多半是塞了两件事。写好以后再展开：

- **Bluesky：**保留这句话，删掉像广告的词。
- **Threads：**补上背后的故事，或者问一个你真想知道答案的问题。
- **Mastodon：**给不了解这个项目的人补一点背景，加几个具体的话题，那里很多人是顺着话题找内容的。

## 文字很长怎么办

在 X、Bluesky 和 Mastodon 上，Content Distributor 可以把长文拆成一串连续的帖子，最多 25 条，可以自动编号。Threads 不支持自动拆分，要另外写一个短版本。

这三个平台还可以设置「首条评论」，主帖发出后自动回复在下面，放链接很方便。

---

## 让 AI 一次发四个平台

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录就行，不用复制密钥。所有套餐都能用 MCP，包括免费版。

```text
这是我的更新：[贴上文字]
给我的 X、Bluesky、Threads 和 Mastodon 账号准备一条内容。
每个平台单独写一版，不超过各自的字数限制。
X 的链接放在首条评论里，不放正文。
做一次预检，把四个版本并排给我看。
```

四个版本都存在同一条内容里，排期和查结果也在一起。

---

## 发完要留下来聊

同时发四个平台，省的是复制粘贴，省不掉交流。这几个平台最有价值的往往是回复。选一两个真有人回你的地方，把省下的时间花在那里。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
