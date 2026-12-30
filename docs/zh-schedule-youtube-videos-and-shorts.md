# YouTube 长视频和 Shorts 怎么定时发，不用打开创作者工作室

一周传好几条视频，最烦的是每次都填同一张表。这篇讲怎么在内容分发里给 YouTube 定时，哪些选项必须自己选，以及到点之后会发生什么。

---

## 有两项必须选

| 设置 | 选项 | 为什么要选 |
|---|---|---|
| **可见范围** | 公开、不公开列出、私享 | 该公开的发成私享，或者反过来，都很麻烦 |
| **是否面向儿童** | 是或否 | YouTube 要求申报，要看视频内容 |

如果你的频道每次都选一样的，保存一次就行。以后新视频会自动带上，单条也能改。

---

## 其他都是选填

- **标题：** 最多 100 字符。
- **简介：** 最多 5,000 字符，章节时间和链接写在这里。
- **标签：** 全部加起来最多 500 字符。
- **自定义封面：** YouTube 只对[已验证的频道](https://support.google.com/youtube/answer/72431?hl=zh-Hans)开放。
- **分类、视频语言、多语言标题。**
- **通知订阅者：** 一次补传很多旧视频时，可以关掉。
- **付费推广：** 视频里有收费合作就要声明。

---

## 算 Shorts 还是普通视频

这个由 YouTube 判断。方形或竖屏、[三分钟以内](https://support.google.com/youtube/answer/15424877?hl=zh-Hans)的视频，会归为 Shorts。横屏视频哪怕只有 20 秒，也还是普通视频。

所以想发 Shorts，导出成竖屏、控制在三分钟内就行，上传步骤没有区别。

---

## 到点之后会发生什么

排期时，视频先存在我们这里。到了你选的时间，再上传到 YouTube，由 YouTube 处理。所以要知道两件事：

- **到点之前，在 YouTube 工作室里看不到它。** 要查排期，看内容分发的日历。
- **不会精确到秒。** Shorts 很快，4K 长视频可能要处理很久，记得把时间往前排。

全程不用开着电脑。

---

## 用接口定时

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "How we test a new recipe before it goes on the menu.",
    "accounts": ["My YouTube"],
    "media": { "url": "https://example.com/recipe-test.mp4" },
    "platformOverrides": {
      "youtube": {
        "title": "How a Restaurant Tests a New Recipe",
        "privacyLevel": "public",
        "madeForKids": false,
        "tags": ["restaurant", "recipe testing"]
      }
    },
    "scheduleAt": "2027-02-11T17:00:00-05:00",
    "dryRun": true
  }'
```

这一步存下草稿并预检。没问题就调用 `POST /posts/{postId}/publish`，带上 `scheduledAt` 和 `"confirm": true`。

---

## 或者直接告诉 AI

```text
这里有五个视频：[链接]
准备发到我的 YouTube 频道，从周一开始每天一条，
纽约时间下午 5 点。公开，不面向儿童。
每条写一个 70 字符以内的英文标题和两句英文简介。
先把清单给我看，我说可以再排期。
```

---

## 每天能发几条

YouTube 限制每个应用的上传量，所以各套餐有每日 YouTube 条数：

| 免费版 | Pro | Pro Plus | Max | Ultra | Ultra Plus |
|---|---|---|---|---|---|
| 1 | 5 | 15 | 30 | 60 | 100 |

---

## 常见错误

- **没验证的频道上传超过 15 分钟的视频。** YouTube [不收](https://support.google.com/youtube/answer/71673?hl=zh-Hans)，要先完成验证。
- **卡着直播或活动那一分钟排。** 要给处理留出时间。
- **在这里找 YouTube 评论。** 目前还不支持，要去 YouTube 工作室看和回复。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [一次录制，长短视频分开发](https://app.xingyuzhitong.com/guides/zh/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [大文件怎么上传](https://app.xingyuzhitong.com/guides/zh/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms) · [套餐价格](https://app.xingyuzhitong.com/pricing)
