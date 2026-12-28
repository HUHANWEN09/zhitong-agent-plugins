# Instagram、Facebook 主页、Threads 和 Pinterest 怎么一起定时发布

Instagram、Facebook 主页、Threads 和 Pinterest 可以共用一套图片和视频，用法却不一样。Instagram 和 Threads 看重新鲜，Pinterest 的内容发出很久以后还能被搜到。文案、链接，有时连图片比例，都要跟着变。

---

## 四个版本怎么准备

| | 发什么 | 文字 | 链接 |
|---|---|---|---|
| **Instagram** | 图片、轮播或 Reels | 第一句要抓人，配几个具体话题 | 正文里的链接点不了，引导到主页 |
| **Facebook 主页** | 图片或视频 | 背景讲得更完整一点 | 正文里可以放 |
| **Threads** | 图片、视频或文字 | 像聊天，500 个字符以内 | 正文里可以放 |
| **Pinterest** | 竖图或竖屏视频 | 标题和描述用别人会搜的词 | 有单独的目标链接栏 |

---

## 先检查账号

- **Instagram** 要用专业账号（商家或创作者），个人账号不能通过官方接口发布。
- **Facebook** 发到你管理的公共主页，不能发到个人主页。
- **Pinterest** 要发到图板里，排期前先建好一个。
- 视频大小：Instagram 最大 300 MB，Pinterest 最大 100 MB。

---

## 一起排期

1. 在 [Content Distributor](https://app.xingyuzhitong.com) 连接四个账号。授权都在各平台自己的页面上完成，不用把密码给我们。
2. 图片或视频只传一次。
3. 写好文案，再逐个账号调整，给 Pinterest 补上标题和目标链接。
4. 看一遍预览，然后发布或选时间。

## 也可以让 AI 准备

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
用这张图：https://example.com/spring-collection.jpg
给我的 Instagram、Facebook 主页、Threads 和 Pinterest 账号准备一条内容。
- Instagram：第一句讲颜色，配 4 个具体话题
- Facebook：两句话，加上 https://example.com/spring
- Threads：随意一点，结尾问一个真问题
- Pinterest：标题用别人会搜的词，写好描述，链接 https://example.com/spring
按周四 15:00（UTC）做一次预检，把结果给我看，先不要排期。
```

---

## 一张图怎么照顾四个平台

只做一张图的话，用 4:5 竖图。它适合 Instagram 和 Facebook 的信息流，放在 Pinterest 上也不难看，那边常用的是 2:3。很看重 Pinterest，就另外做一张 2:3 的，单独排一条。

重要的内容放中间，图上的文字要大到手机上能看清。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
