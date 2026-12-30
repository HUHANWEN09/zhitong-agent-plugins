# 长文怎么拆成一串，发到 X、Bluesky 和 Mastodon

写了 1,200 个字符，可 X 一条只能放 280，Bluesky 300，Mastodon 500。要么删，要么拆成一串发。这篇讲怎么拆才好读，以及怎么自己决定在哪里断开。

---

## 长文会变成什么样

给一条内容打开「拆成一串」，每个平台按自己的上限分：

| | 每条上限 | 1,200 字符大约拆成 |
|---|---|---|
| **X** | 280 | 5 条 |
| **Bluesky** | 300 | 5 条 |
| **Mastodon** | 500 | 3 条 |

第一条是主帖，后面每条都回复上一条。一串最多 25 条。

本来就没超过上限的，照常只发一条。

要留意，在 X 上中文每个字算两个字符，一条大约只能放 140 个汉字。

---

## 会在哪里断开

每条会尽量装满，然后优先在段落之间断开。没有合适的段落，再依次找换行、句子结尾和空格。单词不会被切开，除非它自己就比一整条还长，比如一个超长链接。

每条末尾会加上编号，比如「2/5」。编号也占字数，可以关掉。

---

## 这样写，拆出来更好读

- **每段控制在 250 个字符以内。** 这样在每个平台上，都只会在两段之间断开。几个短段落可能合在一条里。
- **重点放在第一条。** 大多数人看完第一条，才决定要不要往下看。
- **一条只讲一件事。** 别人会单独回复或转发其中一条。
- **链接放最后。** 读到这里，对方才知道为什么要点。

图片和视频跟着第一条发。

---

## 接口里怎么打开

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/drafts" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contentText": "We moved our whole shop off spreadsheets last month.\n\nThe hard part was not the software. It was agreeing on what to call things.\n\nThree people had three names for the same product, and every report was wrong because of it.\n\nSo we spent the first week only on names. No imports, no settings.\n\nThe move itself then took two days.",
    "platformTargets": ["X_ACCOUNT_ID", "BLUESKY_ACCOUNT_ID", "MASTODON_ACCOUNT_ID"],
    "textOptions": { "thread": { "numbering": true } }
  }'
```

这段文字有 328 个字符，X 和 Bluesky 各拆成两条，Mastodon 一条就放得下。

接着调用 `POST /posts/{postId}/publish`，带 `"dryRun": true` 预检。

---

## 自己决定在哪里断

这件事很适合交给 AI，它看得懂一个意思在哪里结束：

```text
把这段文字拆成一串，发 X、Bluesky 和 Mastodon：[粘贴正文]
在意思转折的地方断开，不要等字数满了才断。
不要改我的原话，每条加编号。
排期之前，先把每一条都给我看。
```

拆好的各条拼起来，必须和原文一致。中间改了字或漏了字，系统会改用自动拆分，保证内容不缺。

---

## 开了 X Premium 的账号

Premium 账号一条最多能发 25,000 字符，所以默认整篇当一条长帖发。还是想拆成一串，说一声就行。Bluesky 和 Mastodon 不受影响。

---

## 发到一半失败了怎么办

一串是一条接一条发的。假如第四条被平台拒绝，前三条会保留，后面的先不发。帖子详情页会写明发到了第几条，点「重试」从失败的那条接着发。

---

## 常见错误

- **明明一条能放下，非要拆成一串。** 删两句就好了。
- **忘了 Threads。** Meta 的 Threads 不支持自动拆串，要另写一版 500 字符以内的。
- **最后一条没有下文。** 用一个问题或一个链接收尾。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [同时发 Bluesky、Threads、Mastodon 和 X](https://app.xingyuzhitong.com/guides/zh/cross-post-bluesky-threads-mastodon-x-mcp-api) · [15 个平台的字数限制](https://app.xingyuzhitong.com/guides/zh/social-media-text-limits-and-media-specs-cheat-sheet) · [套餐价格](https://app.xingyuzhitong.com/pricing)
