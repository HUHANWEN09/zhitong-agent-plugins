# 一个视频怎么同时发到 YouTube、TikTok、Instagram 等海外平台

同一个视频手动发八个地方，就要传八次、填八遍表，也有八次机会漏掉设置。其实可以只传一次，再发到所有连接的账号。不过动手前还是要准备一下，因为每个平台能收的文件不一样。

---

## 视频能发到哪里

Content Distributor 一共支持 15 个平台，其中 14 个能收视频：YouTube、TikTok、Instagram、Facebook 主页、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram 和 Discord。剩下的 Telegraph 只发文字文章。

不用全都发。你的受众常去的三四个平台认真做，比十四个平台发完就不管要好。

---

## 先把文件准备对

最稳妥的是 MP4，视频用 H.264，音频用 AAC。接着看大小，一稿多发最常卡在这里：

| 我们能送到的最大文件 | 平台 |
|---|---|
| 1 GB 或以上 | YouTube、TikTok、Vimeo、Facebook 主页、Threads |
| 300 MB | Instagram |
| 100 MB | X、LinkedIn、Pinterest、Bluesky、Tumblr |
| 50 MB | Telegram |
| 40 MB | Mastodon |
| 10 MB | Discord |

套餐也有单个文件的上限：免费版 100 MB，付费版 4 GB。各平台对时长和画面比例还有自己的要求，预检会逐个账号指出问题。

有的平台嫌文件太大，就另外导出一个小一点的版本，给那几个账号单独建一条内容。

---

## 一步一步来

1. **上传一次。**在[工作台](https://app.xingyuzhitong.com)上传，或者把视频直链给 AI。
2. **选账号，**也可以直接选保存好的分组。
3. **写主文案，再按平台调整。**YouTube 的标题要好搜，TikTok 和 Instagram 开头要抓人，X 不超过 280 个字符。
4. **补齐必填设置。**YouTube 要选可见范围、是不是儿童内容；TikTok 要选谁能看、有没有推广。
5. **预检，然后发布或排期。**
6. **逐个平台看结果。**哪个失败，就只重试哪个。

---

## 让 AI 来做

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
用这个视频：https://example.com/video.mp4
给我的 YouTube、TikTok、Instagram 和 X 账号准备一条内容，文案要适合各自的平台。
做一次预检，告诉我哪些账号收不了这个文件，为什么。
```

---

## 一稿多发会影响流量吗

平台之外的人都给不了保证，谁打包票都要留个心眼。你能把握的是质量：用不带别家水印的原片，文案适合那个平台，不要在同一个账号反复发一样的内容。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
