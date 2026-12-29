# 海外社媒发布失败怎么办：看懂报错，找到原因

同一条内容，四个平台都发出去了，偏偏第五个失败。文案和视频明明一样，问题出在哪？多数情况逃不出五种原因，看错误代号就能分清。

---

## 先看错误代号

在[网页工作台](https://app.xingyuzhitong.com)打开这条内容，或者让 AI 查它的状态。每个账号的结果是分开的，看失败的那一个就行。

| 代号 | 什么意思 | 怎么办 |
|---|---|---|
| `PLATFORM_AUTH_EXPIRED` | 平台不认之前的登录了 | 重新连接账号，再重试 |
| `PLATFORM_PERMISSION_DENIED` | 授权时少勾了权限，或权限被取消 | 重新连接，把列出的权限都同意 |
| `AGENT_PUBLISH_SETTINGS_REQUIRED` | TikTok 或 YouTube 的设置没填全 | 按返回里列的字段补上 |
| `PLATFORM_UNSUPPORTED_CONTENT` | 文件格式、大小或数量不合适 | 换文件，或去掉这个账号 |
| `PLATFORM_DUPLICATE_CONTENT` | 平台认为文案重复 | 改写文案 |
| `PLATFORM_RATE_LIMITED` | 对平台的请求太频繁 | 等一会儿再试 |
| `MAIN_WEB_WAITING_QUOTA` | 账号到了平台自己的发布上限 | 不用管，上限恢复后会自动发 |
| `MAIN_WEB_PLATFORM_PROCESSING_TIMEOUT` | 平台收到了，但一直没给结果 | 先去平台上看，再决定要不要重发 |

---

## 登录失效

改了密码、在平台设置里移除了应用、不再是主页管理员，都会让连接失效。有些平台的连接过一段时间也会到期。

到「账号」页重新连接同一个账号，再重试失败的那一个就行，不用重做整条内容。

连接时常见的几个问题：

- **看不到 Facebook 主页。** 要用管理这个主页的个人账号登录，并在授权页勾选主页。
- **Pinterest 连不上。** 需要企业账号，而且至少有一个图板。转成企业账号是免费的。
- **Telegram 频道加不了。** 先把机器人设为频道管理员，并允许它发消息。

---

## TikTok 或 YouTube 要你做选择

这两个平台有些选项必须由你定，不能让 AI 猜。

- **YouTube：** 谁可以看，是不是专门给儿童看的。
- **TikTok：** 谁可以看，能不能评论、合拍、拼接，以及同意它的音乐使用条款。内容如果在推广品牌，也要如实声明。

TikTok 上有两种组合一定会被拒：私密账号发公开内容，品牌合作内容设成仅自己可见。

---

## 文件不合适

- Telegraph 只能发文字；Instagram 和 Pinterest 必须有图片或视频。
- 没验证过的 YouTube 频道，视频最长 [15 分钟](https://support.google.com/youtube/answer/71673?hl=zh-Hans)。
- Facebook 上没问题的文案，放到 X 或 Bluesky 可能超出很多。

各平台的具体数字见[字数和文件大小速查表](https://app.xingyuzhitong.com/guides/zh/social-media-text-limits-and-media-specs-cheat-sheet)。

---

## 不确定到底发没发出去

有时平台刚收到内容，连接就断了。这时我们没法判断它发没发成功，直接重发可能会发出两条。先到平台上看一眼，确定没有，再重发。

---

## 让 AI 帮你理一遍

```text
查一下内容分发里最近 7 天失败的内容。
每条说清是哪个账号、什么原因、你能不能自己修，还是要我来处理。
需要我处理的，把链接给我。
先不要重发。
```

报错里有个 `handledBy` 字段：`agent` 表示 AI 自己改就行，`user` 表示要你本人处理，比如重新登录。

---

## 下次怎么提前发现

排期时先做一次预检。它会检查文案、文件、设置和账号，不会真的发布。不过预检料不到你下周改密码，重要内容发布前，再看一眼账号状态。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [只重试失败的账号](https://app.xingyuzhitong.com/guides/zh/retry-failed-social-posts-reschedule-webhooks-api) · [发布前怎么安全测试](https://app.xingyuzhitong.com/guides/zh/test-social-publishing-pipelines-with-test-api-keys-and-dryrun) · [套餐价格](https://app.xingyuzhitong.com/pricing)
