# 15 个海外平台的字数和文件大小限制速查表

文案写好了，视频也导出了，哪些平台能直接发？这里列的是通过各平台官方接口发布时的限制，有些会比 App 里看到的更严。

---

## 字数限制

| 平台 | 正文 | 标题 |
|---|---|---|
| **YouTube** | 5,000（简介） | 100 |
| **TikTok** | 视频 2,200，图文 4,000 | 90，只有图文有 |
| **Instagram** | 2,200 | 无 |
| **Facebook 主页** | 63,206 | 无 |
| **Threads** | 500 | 无 |
| **X** | 280，X Premium 会员最多 25,000 | 无 |
| **LinkedIn**（个人和公司主页） | 3,000 | 无 |
| **Pinterest** | 800（描述） | 100 |
| **Bluesky** | 300 | 无 |
| **Mastodon** | 500 | 无 |
| **Telegram** | 4,096，带图片或视频时 1,024 | 无 |
| **Discord** | 2,000 | 无 |
| **Tumblr** | 4,096 | 无 |
| **Vimeo** | 5,000（简介） | 128 |
| **Telegraph** | 30,000 | 256 |

---

## 一个字不一定算一个

- **X 上一个汉字算两个**，所以 280 的上限只够写 140 个汉字。每条链接不论长短[都算 23 个](https://docs.x.com/fundamentals/counting-characters)，表情算两个。
- **Bluesky 按看到的字算**，一个汉字算一个，一个表情也算一个。
- **话题标签也占字数。** 在 X 上加十个标签，可能就用掉三分之一。

---

## 图片和视频限制

| 平台 | 每条能放几个 | 我们能送到的最大视频 | 视频时长 |
|---|---|---|---|
| **YouTube** | 1 个视频 | 256 GB | 15 分钟，[验证后](https://support.google.com/youtube/answer/71673?hl=zh-Hans) 12 小时 |
| **Vimeo** | 1 个视频 | 500 GB | 看你的 Vimeo 套餐 |
| **TikTok** | 1 个视频或 35 张图 | 4 GB | 最长 10 分钟 |
| **Facebook 主页** | 1 个 | 1.25 GB | 发布时检查 |
| **Threads** | 10 个 | 1 GB | 最长 5 分钟 |
| **Instagram** | 10 个，至少要有 1 个 | 300 MB | 3 秒到 15 分钟 |
| **X** | 4 个 | 100 MB | 看你的 X 账号 |
| **LinkedIn** | 1 个 | 100 MB | 3 秒到 30 分钟 |
| **Pinterest** | 1 个，必须有 | 100 MB | 4 秒到 15 分钟 |
| **Bluesky** | 4 个 | 100 MB | 发布时检查 |
| **Tumblr** | 10 个 | 100 MB | 发布时检查 |
| **Telegram** | 10 个 | 50 MB | 没有单独限制 |
| **Mastodon** | 4 个 | 40 MB，你的服务器可能更低 | 由服务器决定 |
| **Discord** | 10 个 | 每个 10 MB | 没有单独限制 |
| **Telegraph** | 只能发文字 | 无 | 无 |

有些平台在自己的 App 里允许更大的文件，表里写的是我们实际能送到的大小。套餐也有单个文件的上限：免费版 100 MB，付费版 4 GB。

---

## 图片另有限制

- **Instagram：** 最大 8 MB，比例在 4:5（竖）到 1.91:1（横）之间。
- **Threads：** 最大 8 MB。
- **X：** 最大 5 MB。
- **Bluesky：** 最大 2 MB。
- **TikTok 和 Pinterest：** 最大 20 MB。

---

## 文案太长，有三种办法

1. **给那个平台单独写短一点的版本**，其他平台照用原文。做法见[每个平台怎么写不同的文案](https://app.xingyuzhitong.com/guides/zh/customize-titles-captions-hashtags-per-platform-account-overrides)。
2. **拆成一串连续的帖子**，X、Bluesky 和 Mastodon 支持。
3. **全文放到 Telegraph**，短帖里附上链接。

---

## 发布前先检查一遍

可以交给 AI，用接口的话就带上 `"dryRun": true`：

```text
用内容分发检查这条内容，看我连接的账号哪些发不了。
列出每个文案太长或文件不合适的账号，写明上限是多少、超了多少。
只给这些账号写一个短版本，先不要发布。
```

平台会调整这些数字。预检用的是当前生效的限制，和表格对不上时，以预检为准。本页最近一次核对是 2026 年 12 月。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [长视频和短视频分开发](https://app.xingyuzhitong.com/guides/zh/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [上传大视频](https://app.xingyuzhitong.com/guides/zh/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms) · [套餐价格](https://app.xingyuzhitong.com/pricing)
