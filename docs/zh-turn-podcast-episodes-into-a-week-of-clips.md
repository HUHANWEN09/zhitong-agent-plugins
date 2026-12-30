# 一期播客，怎么变成一周的短视频

一小时的播客，通常能找出五六段可以单独看的内容。剪出来只是一半，另一半是把每段发到几个平台、错开日期、配上合适的文案。这篇讲的是后面这一半。

---

## 先准备好素材

- **完整节目的视频文件，** 如果你也发 YouTube。
- **五段竖屏短片，** 每段 30 到 60 秒，字幕已经做进画面里。

内容分发不负责剪辑，也不会往画面里加字幕，这两步要在剪辑软件里做完。只有音频的节目，要先把每段做成视频，比如配上波形或一张静态图。

---

## 哪段发哪里

| 素材 | 平台 | 文案要做到什么 |
|---|---|---|
| **完整节目** | YouTube | 标题好搜，简介有摘要和章节时间 |
| **短片** | YouTube Shorts、TikTok、Instagram Reels | 一句话，没听过节目也看得懂 |
| **最好的一句话** | X、Threads、Bluesky、LinkedIn | 原话、谁说的、节目链接 |

完整节目先发，短片才有地方可以引流。

---

## 时间只设一次：发布队列

给 15 条内容逐个选日期和时间，很磨人。可以给每个账号定好每周的固定时段，比如：

- **TikTok：** 周一到周五，下午 6 点
- **Instagram：** 周一、周三、周五，中午 12 点
- **YouTube：** 周二、周四，下午 5 点

以后只要把短片加入队列，每个账号就会各自排到下一个空位。同一段短片，TikTok 可能周一发，YouTube 周二发。

每个账号每周最多设 42 个时段。免费版同时最多有 5 条在等待发布，付费版不限。

---

## 把一段短片加入队列

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "She turned down the biggest order of her career. Here is why.",
    "accounts": ["Show YouTube", "Show Instagram"],
    "media": { "url": "https://example.com/clips/ep42-clip1.mp4" },
    "platformOverrides": {
      "youtube": {
        "title": "Why She Turned Down Her Biggest Order",
        "privacyLevel": "public",
        "madeForKids": false
      }
    },
    "queue": true,
    "dryRun": true
  }'
```

`queue` 和指定时间只能用一个。草稿没问题后，调用 `POST /posts/{postId}/publish` 并带上 `"confirm": true`，才会真正进入队列。

---

## 一段对话排完一周

```text
第 42 期已经发布：[YouTube 链接]
这是五段短片：[链接]
这是文字稿：[粘贴]

每段写一句英文开头，要用片段里真实说过的内容，
不要编原话。YouTube 单独写标题。
封面挑一帧清楚、有人脸的画面。
五段都加入 YouTube、TikTok 和 Instagram 的队列。
先把带日期的安排给我看。
```

记得把文字稿贴进去。没有文字稿，AI 只能猜片段里说了什么。

---

## 一周之后

看看哪一段表现最好、在哪个平台。同一类片段连着两次都不错，下一期就多找这样的。

---

## 常见错误

- **短片从「刚才说到哪了」开始。** 从别人会转述的那句话开始剪。
- **五段在同一天全发。** 自己和自己抢流量，要错开。
- **把节目链接写在 Instagram 或 TikTok 文案里。** 那里点不了，写清节目名，引导大家看主页链接。
- **忘了嘉宾。** 把短片发给对方，对方可能也愿意转发。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [一次录制，长短视频分开发](https://app.xingyuzhitong.com/guides/zh/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [YouTube 长视频和 Shorts 怎么定时](https://app.xingyuzhitong.com/guides/zh/schedule-youtube-videos-and-shorts) · [套餐价格](https://app.xingyuzhitong.com/pricing)
