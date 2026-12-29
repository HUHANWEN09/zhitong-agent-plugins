# 一条内容发多个平台，怎么给每个平台写不同的文案

同一段文案很难处处合适：YouTube 要有能被搜到的标题，X 只够写两句话，LinkedIn 的读者想看前因后果。不用为此建四条内容，主文案写一次，只改不一样的地方就行。

---

## 三层文案，越具体越优先

1. **主文案：** 默认所有平台都用它。
2. **按平台改：** 替换这个平台上所有账号的文案。
3. **按账号改：** 只替换这一个账号的，优先级最高。

在[网页工作台](https://app.xingyuzhitong.com)先写主文案，再打开要改的平台或账号。没改过的地方会一直跟着主文案走。

---

## 各平台值得改哪里

| 平台 | 重点改什么 | 上限 |
|---|---|---|
| **YouTube** | 标题、简介、标签 | 标题 100，简介 5,000，标签合计 500 |
| **TikTok** | 短文案，几个话题 | 视频 2,200 |
| **Instagram** | 第一句话，话题 | 2,200 |
| **X** | 只讲一个重点，放一个链接 | 没有 X Premium 时 280，一个汉字算两个 |
| **LinkedIn** | 背景和心得 | 3,000 |
| **Pinterest** | 能说清画面的标题 | 标题 100，描述 800 |

---

## 用接口怎么写

下面这条草稿有一份主文案，给 YouTube 单独写了标题和简介，给 X 写了短版，还给其中一个账号写了西班牙语：

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/drafts" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contentText": "We rebuilt search from scratch. Here is what changed and why.",
    "mediaIds": ["MEDIA_ID"],
    "platformTargets": ["YOUTUBE_ID", "X_ID", "LINKEDIN_ID", "THREADS_ES_ID"],
    "platformOverrides": {
      "youtube": {
        "title": "How We Rebuilt Search in Six Weeks",
        "description": "What was slow, what we tried, and what worked.",
        "tags": ["search", "engineering"]
      },
      "x": { "contentText": "Search is 4x faster. Here is how we did it." }
    },
    "accountOverrides": {
      "THREADS_ES_ID": { "contentText": "Rehicimos la búsqueda desde cero." }
    }
  }'
```

`POST /publish` 也能这样写，只是主文案的字段叫 `text`，不叫 `contentText`。

---

## 或者直接告诉 AI

```text
用内容分发给这条视频建一份草稿，发到我的 YouTube、X 和 LinkedIn。
YouTube：标题要方便搜索，70 个字符以内，简介写三个要点。
X：一句话，200 个字符以内。
LinkedIn：一小段心得，不加话题标签。
保存之前，先把三个版本都给我看。
```

---

## 话题标签

`hashtags` 最多填 30 个，不用带 `#`。它们会加进正文，所以也占字数。挑三个相关的，通常比堆三十个好看。

YouTube 的**标签**（`tags`）是另一回事，它是单独填写的关键词，不会显示在简介里。

---

## 首条评论

有人喜欢正文保持干净，把链接放在第一条评论里。下面三个平台可以和内容一起写好：

| 平台 | 首条评论上限 |
|---|---|
| **X** | 280，一个汉字算两个 |
| **Bluesky** | 300 |
| **Mastodon** | 500 |

内容发布后会自动发出这条评论。其他平台请把链接写进正文，或者自己去评论。

---

## 常见错误

- **给 TikTok 视频加标题。** 只有图文才有标题，最多 90 个字，视频只有文案。
- **改了主文案，以为单独写过的平台也会变。** 平台有了自己的文案后，要到那里单独改。
- **同时设了 `queue` 和发布时间。** 两个只能选一个。
- **忘了链接也占字数。** 在 X 上，每条链接算 23 个。

最后做一次预检，它会按每个账号的限制，检查对应的那一版文案。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [15 个平台的字数限制](https://app.xingyuzhitong.com/guides/zh/social-media-text-limits-and-media-specs-cheat-sheet) · [分组和账号记忆](https://app.xingyuzhitong.com/guides/zh/manage-brand-workspaces-account-groups-and-connect-links-via-api) · [套餐价格](https://app.xingyuzhitong.com/pricing)
