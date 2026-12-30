# 发 TikTok，直接发布和送到收件箱该怎么选

从别的工具把视频发到 TikTok，有两种走法：替你直接发布，或者送进你的 TikTok 收件箱，由你在 App 里完成。

选哪种，决定了文案在哪里写、音乐在哪里加，以及定时有没有意义。

---

## 先说结论

- **视频已经做好，想到点就发出去：** 选直接发布。
- **想用 TikTok 里的热门声音、特效或贴纸：** 送到收件箱。
- **发一组图片：** 只能直接发布，收件箱只收视频。

---

## 两种方式对比

| | 直接发布 | 送到收件箱 |
|---|---|---|
| **谁来发** | 到你设的时间，由我们发 | 你自己在 TikTok 里发 |
| **文案和话题** | 在这里写，最多 2,200 字符 | 在 TikTok 里写 |
| **可见范围、评论、合拍、拼接** | 在这里选 | 在 TikTok 里选 |
| **TikTok 自带的声音和特效** | 用不了 | 可以用 |
| **图片** | 最多 35 张 | 不支持 |
| **怎样算完成** | 内容已经在你主页上 | 视频在收件箱里等你处理 |

两种都支持最大 4 GB 的 MP4。直接发布的视频最长 10 分钟，如果 TikTok 给你账号的上限更低，就按更低的算。

---

## 直接发布，要回答这几项

TikTok 要求这些由你本人决定，所以我们不会替你选：

- **谁可以看。** 选项由你的账号决定。TikTok 账号设成私密的，就没有「所有人」这一项。
- **评论、合拍、拼接，** 每项开或关。
- **商业内容。** 这条是不是在推广自己的品牌，或者别人的品牌。
- **音乐使用确认。** 视频里没有音乐，TikTok 也要求确认。

平时选的都一样，可以给账号保存下来。只有商业内容不能保存，每条都要自己选。

---

## 送到收件箱之后

1. 我们把视频交给 TikTok。
2. 你的 TikTok App 收到通知。
3. 点开通知，加声音、写文案、选谁可以看，然后发布。

这时我们显示的是「已送到收件箱」，不会显示已发布，因为你在 App 里做了什么，我们看不到。

另外，TikTok 规定[任意 24 小时内最多有 5 条没处理的上传](https://developers.tiktok.com/docs/en/content-posting-api-reference-upload-video)。满了就先把收件箱里的发掉或丢弃。

---

## 接口里怎么写

用 `tiktokDelivery` 选。送到收件箱：

```json
{
  "text": "Behind the scenes",
  "accounts": ["My TikTok"],
  "media": { "url": "https://example.com/clip.mp4" },
  "platformOverrides": { "tiktok": { "tiktokDelivery": "inbox" } },
  "dryRun": true
}
```

直接发布：

```json
{
  "text": "Three ways to fold a fitted sheet",
  "accounts": ["My TikTok"],
  "media": { "url": "https://example.com/clip.mp4" },
  "platformOverrides": {
    "tiktok": {
      "tiktokDelivery": "direct",
      "privacyLevel": "PUBLIC_TO_EVERYONE",
      "allowComment": true,
      "allowDuet": false,
      "allowStitch": false,
      "commercialContent": false,
      "musicUsageConfirmed": true
    }
  },
  "dryRun": true
}
```

---

## 两种搭配着用

日常视频直接定时，追热点的送收件箱，这样最省事。交给 AI 只要一段话：

```text
这里有四个视频。1、2、3 排到我的 TikTok，
每天一条，纽约时间下午 6 点，所有人可见，开评论，
关合拍和拼接，不是推广内容。
第 4 个送到我的 TikTok 收件箱，声音我自己加。
先把安排给我看，再动手。
```

---

## 常见错误

- **给收件箱视频认真写了文案。** 文案不会带过去，先存在备忘录里，到 App 里再粘贴。
- **收件箱视频定在 6 点，以为 6 点 01 分就能看到。** 到点只是送达，还要你自己点发布。
- **有赞助却没声明。** 付费合作必须声明，而且不能设成仅自己可见。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [YouTube、TikTok 和 Reels 一次准备好](https://app.xingyuzhitong.com/guides/zh/tiktok-draft-youtube-shorts-instagram-reels-api) · [发布报错怎么处理](https://app.xingyuzhitong.com/guides/zh/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok) · [套餐价格](https://app.xingyuzhitong.com/pricing)
