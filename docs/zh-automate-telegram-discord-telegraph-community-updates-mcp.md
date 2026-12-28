# 产品更新怎么同步到 Telegram、Discord 和 Telegraph

关注你 Telegram 频道、加入 Discord 服务器的人，是主动选择听你说话的。新版本往往是他们最先试，问题也是他们最先发现，可他们常常最晚收到消息，因为发到这里又是一道手工活。

这篇讲怎么把一次更新同时发到 Telegram、Discord 和 Telegraph，顺便发到 X、YouTube 这些公开平台。

---

## 三个渠道各能收什么

| | 适合 | 要知道的限制 |
|---|---|---|
| **Telegram** | 在手机上看一眼就懂的通知 | 纯文字最多 4,096 个字符；图片、视频下面的文案最多 1,024 个；文件最大 50 MB |
| **Discord** | 详细列表，以及讨论的地方 | 最多 2,000 个字符；文件最大 10 MiB；支持 Markdown |
| **Telegraph** | 长文章，页面干净，有独立链接 | 只有文字和链接，最多 64 KB；必须有标题 |

Telegraph 是 Telegram 做的文章页面服务。通过 Content Distributor 发过去的是普通段落和链接，不支持图片、视频和 Markdown 小标题，所以文章要用短段落来写。

---

## 渠道只需要接一次

1. 登录 [app.xingyuzhitong.com](https://app.xingyuzhitong.com)。
2. **Telegram：**把机器人加为频道管理员，并允许它发消息。
3. **Discord：**在频道设置里创建 Webhook，把地址贴过来。一个 Webhook 对应一个频道。
4. **Telegraph：**连接账号，填好页面上显示的作者名。
5. 把它们存成一个账号分组，比如叫「社群」。

免费版可以选两个平台、各接一个账号；三个渠道都要发，需要付费版。

---

## 先发长文

想在通知里附上完整文章，顺序就很重要：

1. 先把完整更新发到 Telegraph。
2. 打开这条已发布的内容，复制页面链接。
3. 把链接放进 Telegram 和 Discord 的短版本里。

Telegram 通常会用自带的阅读页打开 Telegraph 链接，读者不用离开 App。

第 1 步之前请仔细检查文章，因为 Telegraph 页面发出后，不能通过 Content Distributor 删除。

---

## 交给 AI 来做

先接上，只需要一次。Claude Code：

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

OpenAI Codex CLI：

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录，然后让它写长文：

```text
读 RELEASE_NOTES.md，把完整更新写成一篇 Telegraph 文章。
标题清楚，段落短，用纯文字，不要 Markdown。
做一次预检，把全文给我看，先不要发布。
```

文章发布以后，再让它写短版本：

```text
取刚才发布的 Telegraph 页面链接。
给我的 Telegram、Discord、X 和 Bluesky 账号准备一条内容：
- Telegram：三行字加链接
- Discord：用 Markdown 列出改动，加链接
- X 和 Bluesky：一句话加链接
做一次预检，把每个版本给我看。
```

---

## 让人愿意一直关注

- **第一句就说读者能得到什么，**版本号放后面。
- **不用什么都通知。**小修小补攒到一起，一周发一次。
- **留下来回答问题。**Discord 的 Webhook 只能发、不能回复，频道还是要有人看。
- **看回复，别只看浏览量。**Discord 的 Webhook 不提供统计。

想在 GitHub 发版时自动触发，可以看[发版后自动同步的做法](https://app.xingyuzhitong.com/guides/zh/github-release-overseas-social-api)。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
