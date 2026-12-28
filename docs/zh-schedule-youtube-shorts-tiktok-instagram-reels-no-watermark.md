# YouTube Shorts、TikTok 和 Instagram Reels 无水印同步发布

把自己的视频从 TikTok 下载下来，再传到 Reels 或 Shorts，画面上会带着 TikTok 的水印，而且每重新压缩一次，画质就差一点。办法很简单：留好最初导出的原片，三个平台都用同一个文件。

---

## 从原片开始

1. **在平台之外剪辑，**或者发布之前先导出。剪映国际版 CapCut、DaVinci Resolve 这类工具都能存成片。导出时看一眼设置，有的免费版会加上自己的标志。
2. **导出 9:16 竖屏，**1080 × 1920，MP4 格式，视频 H.264，音频 AAC。
3. **文字离边缘远一点。**三个 App 的底部和右侧都会被按钮和文案挡住。
4. **保存好母片。**以后换文案、发别的平台还要用。

---

## 三家不一样的设置

| | YouTube Shorts | TikTok | Instagram Reels |
|---|---|---|---|
| **文字** | 标题最多 100 个字符，另有简介 | 一段文案 | 一段文案 |
| **必须选的** | 可见范围，是不是儿童内容 | 谁能看；有推广还要填商业声明 | 没有额外必填项 |
| **封面** | 自定义图片，频道要有这个权限 | 从视频里选一帧 | 图片或选一帧 |
| **账号** | 任意频道 | 任意已授权账号 | 专业账号 |

---

## 音乐要注意

在 TikTok 或 Instagram 里加的音乐，只授权在那个 App 里用。它不在你导出的文件里，也不能跟着去别的平台。稳妥的做法有两种：

- 原片里只用你有权使用的音乐。
- TikTok 那一版不加音乐，先送到 TikTok 收件箱，在 App 里加好声音再发。

---

## 三个平台一起排期

在 [Content Distributor](https://app.xingyuzhitong.com) 上传一次文件，选三个账号，分别改文案，再定时间。内容通过各平台的官方接口发出，我们不会加水印。

也可以交给 AI：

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
用我的原片：https://example.com/master.mp4
排到周五下午 6 点，伦敦时间。
- YouTube：标题用 "3 knots every beginner needs"，公开，不是儿童内容
- TikTok：送到我的收件箱，我来加音乐
- Instagram：短文案，3 个话题
先做预检，把结果给我看。
```

---

## 排期前最后看一遍

- 用的是最初导出的原片，不是从别的 App 下载的？
- 音乐和画面都有权使用？
- 推广自己的产品或收了赞助，声明打开了吗？
- 每段文案放在那个平台上都说得通吗？比如没有主页链接的地方，别写「链接在主页」。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
