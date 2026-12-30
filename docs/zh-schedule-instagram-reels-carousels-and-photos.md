# Instagram 的 Reels、多图和单图怎么提前排好

一周的 Instagram 可以一次排完：周一发 Reels，周三发多图，周五发单图。这篇讲账号要满足什么条件，每种形式的限制，以及最容易出错的几个地方。

---

## 先确认账号类型

Instagram 账号必须是**专业账号**，商家或创作者都可以。个人账号没法通过官方接口发布。在 Instagram App 的设置里就能切换，不收费。

不用关联 Facebook 主页，直接用 Instagram 登录授权。

---

## 三种形式

不用专门选形式，看你放了什么素材：

| 你放的素材 | 发出来是 | 限制 |
|---|---|---|
| **一个视频** | Reels | 3 秒到 15 分钟，最大 300 MB |
| **一张图片** | 单图帖 | 最大 8 MB，宽高比 4:5 到 1.91:1 |
| **2 到 10 个文件** | 多图轮播 | 图片和视频可以混放 |

每条都必须带图片或视频。文案最多 2,200 字符。

快拍和 Instagram 曲库里的音乐，这里用不了。声音要在上传前就加进视频里。

---

## Reels 要挑封面

不挑的话，Instagram 会自己从视频里取一帧，经常是糊的。有两种办法：

- **从视频里选一帧。**
- **上传一张图**当封面。

主页九宫格只显示竖版封面的中间部分，字别放得太靠上或太靠下。

---

## 多图由第一张决定比例

Instagram 会[按第一张图的比例裁剪后面的图](https://developers.facebook.com/docs/instagram-platform/content-publishing/)。第一张是方图，第二张是 4:5，第二张的上下就会被裁掉。整组导出成同一个尺寸，最省心。

编辑时看到的顺序，就是别人左右滑动时看到的顺序。

---

## 用接口排一条 Reels

`coverFrameMs` 是封面取第几毫秒的画面，下面取 1.5 秒处：

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "The whole kitchen, before and after. Which tile would you pick?",
    "accounts": ["My Instagram"],
    "media": { "url": "https://example.com/kitchen.mp4" },
    "hashtags": ["kitchenrenovation", "beforeandafter"],
    "platformOverrides": { "instagram": { "coverFrameMs": 1500 } },
    "scheduleAt": "2027-02-08T18:00:00-05:00",
    "dryRun": true
  }'
```

这一步存草稿并预检。确认后调用 `POST /posts/{postId}/publish`，带上 `scheduledAt` 和 `"confirm": true`。多图用 `/drafts`，在 `mediaIds` 里放多个素材。

---

## 让 AI 排一周

```text
我上传了 kitchen.mp4、tiles-1 到 tiles-6 和 finished.jpg。
帮我排下周三条 Instagram，按纽约时间：
周一下午 6 点，视频发 Reels，封面取 1.5 秒左右的画面
周三中午 12 点，六张瓷砖图按顺序发多图
周五早上 9 点，发完工照片
每条写一段简短的英文文案，话题标签不超过五个。
排期之前先全部给我看。
```

---

## 常见错误

- **直接上传手机截图。** 截图通常比 4:5 更长，当单图会被拒，先裁一下。
- **把链接写在文案里。** Instagram 里点不了，引导大家去看主页简介里的链接。
- **想在这里删掉已发布的帖子。** Instagram 的帖子要在 Instagram App 里删。
- **一天发几十条。** Instagram 规定每个账号 [24 小时内最多通过接口发 50 条](https://developers.facebook.com/docs/instagram-platform/content-publishing/)，你的套餐每日条数可能更低。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [一组多图发多个平台](https://app.xingyuzhitong.com/guides/zh/publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky) · [Shorts、TikTok 和 Reels 不带水印](https://app.xingyuzhitong.com/guides/zh/schedule-youtube-shorts-tiktok-instagram-reels-no-watermark) · [套餐价格](https://app.xingyuzhitong.com/pricing)
