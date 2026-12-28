# 一条视频发 TikTok、YouTube Shorts 和 Instagram Reels：官方接口怎么用

一条竖屏视频，通常要发 YouTube Shorts、TikTok 和 Instagram Reels 三个地方。三家的上传流程不一样，必填项也不一样。这篇讲怎么在一条内容里把三家都准备好，以及想在 TikTok App 里再加工时，怎么用它的收件箱。

---

## 三个平台分别要你决定什么

| | 要决定的事 | 需要知道的 |
|---|---|---|
| **YouTube** | 标题、可见范围、是不是儿童内容 | 标题最多 100 个字符，标签、分类、自定义封面可选填 |
| **TikTok** | 谁能看，是否允许评论、合拍、拼接，有没有商业声明 | 可以直接公开，也可以先送到收件箱 |
| **Instagram Reels** | 文案和封面 | 要用专业账号（商家或创作者） |

---

## TikTok：直接发，还是到 App 里完成

**直接发布。**在 Content Distributor 里填好文案、可见范围和声明，由 TikTok 发布出去。

**送到收件箱。**视频进入你的 TikTok 收件箱，你在 TikTok App 里点开通知，加音乐、文字、特效，再自己发出去。这种方式只支持视频。文案和各项设置请在 TikTok 里填，因为最后一步是在那边完成的。

需要 TikTok 自带的音乐或剪辑功能，就用收件箱；视频已经是成品，就直接发布。

---

## 让 AI 一次准备好三家

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录就行，不用复制密钥。所有套餐都能用 MCP，包括免费版。

然后对它说：

```text
用这个视频：https://example.com/clip.mp4
给我的 YouTube、TikTok、Instagram 账号准备一条内容。
- YouTube：标题用 "Fix a leaking tap in 40 seconds"，公开，不是儿童内容
- TikTok：送到我的收件箱
- Instagram：短文案，3 个话题
先做预检，把结果给我看。
```

视频只传一次，各平台的设置都跟着这一条内容走。

---

## 用命令行（付费版）

```bash
node zhitong.mjs publish \
  --file ./clip.mp4 \
  --text "Fix a leaking tap in 40 seconds" \
  --accounts "My YouTube,My TikTok,My Instagram" \
  --overrides overrides.json \
  --dry-run
```

`overrides.json` 按账号编号写各自的设置：

```json
{
  "YouTube 账号编号": {
    "title": "Fix a leaking tap in 40 seconds",
    "privacyLevel": "public",
    "madeForKids": false
  },
  "TikTok 账号编号": {
    "tiktokDelivery": "inbox"
  }
}
```

编号用 `node zhitong.mjs accounts` 查看。

---

## 发完以后

显示已发布时，YouTube 可能还在处理，高清画质会晚一点出现。TikTok 要先审核，之后才会对所有人可见。在工作台打开这条内容，或者直接问 AI，都能看到每个平台各自的状态。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
