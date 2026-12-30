# 一组多图，怎么同时发 Instagram、TikTok、Threads、X 和 Bluesky

给 Instagram 做好了一组十张图，想顺手发到别的平台。结果 X 和 Bluesky 最多四张，Facebook、LinkedIn、Pinterest 在这里一条只能带一张。所以真正要花心思的，是哪几张发到哪里。

---

## 每个平台能放几张

下面是在内容分发里发一条内容的上限：

| 平台 | 一条最多几张 | 单张大小 | 图片和视频能混放吗 |
|---|---|---|---|
| **TikTok**（图文） | 35 | 20 MB | 不能 |
| **Instagram** | 10 | 8 MB | 能 |
| **Threads** | 10 | 8 MB | 能 |
| **Telegram** | 10 | 以预检为准 | 能 |
| **Discord** | 10 | 每个文件 10 MB | 能 |
| **Tumblr** | 10 | 以预检为准 | 能 |
| **X** | 4 | 5 MB | 不能 |
| **Bluesky** | 4 | 2 MB | 不能 |
| **Mastodon** | 4 | 由所在服务器决定 | 不能 |
| **Facebook 主页、LinkedIn、Pinterest** | 1 | 以预检为准 | 不能 |

YouTube、Vimeo、Dailymotion 只收视频，Telegraph 在这里只发文字。

---

## 拆成三条来发

同一条内容里，所有账号用的是同一组素材。所以按张数拆开：

1. **整组图：** Instagram、TikTok、Threads、Telegram、Discord、Tumblr。
2. **挑四张：** X、Bluesky、Mastodon。
3. **只用首图：** Facebook、LinkedIn、Pinterest。

每张图只上传一次，三条都能用。要是硬把十张图发给 X，预检会提示它最多收四张，不会悄悄把后六张丢掉。

---

## 图片怎么准备

- **最抓人的放第一张。** 信息流里先看到的就是它。
- **整组用同一个比例。** Instagram 会[按第一张的比例裁剪后面的图](https://developers.facebook.com/docs/instagram-platform/content-publishing/)。单张图的宽高比要在 4:5 到 1.91:1 之间。
- **导出成 JPEG。** 表里的平台都能用，也比 PNG 更容易压到 Bluesky 要求的 2 MB 以内。
- **四张版要能单独看懂。** 图上写着「往后翻看第七步」，放到 X 上就说不通了。

TikTok 图文可以指定哪一张当封面，标题最多 90 字，正文最多 4,000 字。TikTok 默认会给图文配上推荐音乐，不想要可以关掉。

---

## 用接口发

图片按 `mediaIds` 里的顺序显示：

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/drafts" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contentText": "Seven mistakes we made in our first year of exporting.",
    "mediaIds": ["SLIDE_1", "SLIDE_2", "SLIDE_3", "SLIDE_4", "SLIDE_5"],
    "platformTargets": ["INSTAGRAM_ID", "THREADS_ID", "TIKTOK_ID"],
    "platformOverrides": {
      "tiktok": {
        "title": "7 exporting mistakes",
        "photoCoverIndex": 0,
        "autoAddMusic": false
      }
    }
  }'
```

`photoCoverIndex` 从 0 开始数，0 就是第一张。多张图要用 `/drafts`，更简短的 `/publish` 一次只收一个文件。

---

## 直接让 AI 来拆

```text
我在内容分发里上传了 slide-1 到 slide-8。
帮我建三条草稿：
- 八张全用，按顺序，发 Instagram、TikTok 和 Threads
- 第 1、3、5、8 张，发 X 和 Bluesky
- 只用第 1 张，发 LinkedIn 和 Pinterest
每条配合适的英文文案。三条都做预检，先不要发布。
```

---

## 常见错误

- **在 TikTok 图文里塞一段视频。** TikTok 要么发一个视频，要么发一组图。
- **能放 35 张就做 35 张。** Instagram 和 Threads 在这里最多十张，做长了还得再删一版。
- **想给 Instagram 发纯文字。** 它必须带图片或视频。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [15 个平台的字数限制](https://app.xingyuzhitong.com/guides/zh/social-media-text-limits-and-media-specs-cheat-sheet) · [给每个平台写不同的文案](https://app.xingyuzhitong.com/guides/zh/customize-titles-captions-hashtags-per-platform-account-overrides) · [套餐价格](https://app.xingyuzhitong.com/pricing)
