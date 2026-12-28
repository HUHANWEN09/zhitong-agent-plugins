# 长视频和短视频怎么分开发到 YouTube、Vimeo、TikTok 和 Instagram

拍一次素材，常常会剪出两条视频：一条横屏完整版，一条竖屏短版。它们适合的平台不同，标题写法不同，发布时间往往也不同。最省事的办法是建两条内容，一条视频对应一条。

这篇讲清楚每一版适合发到哪里，导出前要看哪些限制，以及怎么让 AI 把两条都准备好。

---

## 哪一版发到哪里

| 版本 | 适合的平台 | 先检查什么 |
|---|---|---|
| **长版，横屏 16:9** | YouTube、Vimeo、Facebook 主页、LinkedIn | 时长和文件大小 |
| **短版，竖屏 9:16** | YouTube Shorts、TikTok、Instagram、Threads、Facebook 主页、Pinterest | 开头几秒和文案 |

除了画幅，还有几条规则更要紧：

- **YouTube 自己决定是不是 Shorts。**方形或竖屏、[不超过三分钟](https://support.google.com/youtube/answer/15424877?hl=en)的视频会归为 Shorts；16:9 的横屏视频再短也是普通视频。没有单独的「发成 Shorts」选项。
- **YouTube 发长视频要先验证频道。**没验证的频道，单条最长 [15 分钟](https://support.google.com/youtube/answer/71673?hl=en)。
- **Facebook 会把主页视频显示为 Reels，**横屏也一样，画面方向和完整时长都会保留。
- **Instagram 的单条视频会发成 Reels，**所以更适合用竖屏短版。

---

## 导出前要看的限制

| 平台 | 我们能送到的最大文件 | 最长时长 |
|---|---|---|
| YouTube | 256 GB | 15 分钟，验证后 12 小时 |
| Vimeo | 500 GB | 取决于你的 Vimeo 套餐 |
| Facebook 主页 | 1.25 GB | 发布时由平台检查 |
| TikTok | 4 GB | 10 分钟；账号自身上限更低时，以账号为准 |
| Instagram | 300 MB | 15 分钟 |
| Threads | 1 GB | 5 分钟 |
| Pinterest | 100 MB | 15 分钟，最短 4 秒 |
| LinkedIn | 100 MB | 30 分钟 |

套餐也有单个文件的上限：免费版 100 MB，付费版 4 GB。实际操作时，长视频发 LinkedIn 通常要另外导出一个小文件，发 YouTube 和 Vimeo 用原文件就行。

---

## 一步一步来

1. **导出两个版本，**都用 MP4，视频 H.264，音频 AAC。
2. **各上传一次，**在[工作台](https://app.xingyuzhitong.com)里操作。
3. **给长版建一条内容。**YouTube 标题写得好搜一点，简介里放内容概要和章节时间。
4. **给短版另建一条内容。**文案第一句直接说重点，写短一点。
5. **按账号补齐设置。**YouTube 要选可见范围、是否面向儿童；TikTok 要选谁能看、有没有推广内容。
6. **先检查，再排期。**很多人会先发长版，这样短版发出去时，完整内容已经能看了。

---

## 让 AI 把两条都准备好

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Claude 桌面版要把同一个地址加成自定义连接器。浏览器弹出后登录，再对 AI 说：

```text
我有两条视频：
长版：https://example.com/demo-16x9.mp4
短版：https://example.com/demo-9x16.mp4

在 Content Distributor 里建两条草稿。
草稿一：长版发 YouTube 和 Vimeo，写完整简介。
草稿二：短版发 YouTube、TikTok 和 Instagram，每个平台配一段短文案。
两条都先做预检，列出还缺什么。可见范围、是否面向儿童、是否商业内容要问我，不要替我猜。
我没说可以之前，不要排期，也不要发布。
```

预检不会发布任何内容。它会逐个账号告诉你：能发、缺设置，还是这个文件发不了。

如果视频是用脚本导出的，付费版可以用[命令行工具](https://app.xingyuzhitong.com/guides/zh/single-file-cli-rest-api-social-scheduling)做同样的事。

---

## 常见的几个错误

- **把竖屏短版发到 YouTube，却以为会是普通视频。**三分钟以内就是 Shorts。
- **长版所有平台都发。**Threads 最长 5 分钟，TikTok 最长 10 分钟。
- **两条用同一个标题。**长版靠搜索被找到，短版是在信息流里被刷到的，写法不一样。

**相关链接：**[一个视频发多个平台](https://app.xingyuzhitong.com/guides/zh/publish-one-video-to-15-overseas-platforms) · [支持的平台](https://app.xingyuzhitong.com/product) · [套餐价格](https://app.xingyuzhitong.com/pricing)
