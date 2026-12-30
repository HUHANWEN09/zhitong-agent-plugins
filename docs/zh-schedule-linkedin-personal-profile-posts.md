# LinkedIn 个人主页怎么定时发帖

做 LinkedIn 最难的是坚持。周日一口气写好三条，排好时间，这周就不用再惦记了。

这篇讲怎么给个人主页定时发帖，一条能放什么，以及怎么让 AI 帮你备稿。

**关于公司主页：** 我们还在等 LinkedIn 审核，暂时没有全面开放。下面说的都是个人主页。

---

## 一条帖子能放什么

| | 限制 |
|---|---|
| **文字** | 3,000 字符 |
| **图片** | 每条一张 |
| **视频** | 一个 MP4，3 秒到 30 分钟，最大 100 MB |
| **图片加视频** | 不支持 |

纯文字也能发。PDF 轮播、投票和多图帖这里做不了，要在 LinkedIn 里发。

给 YouTube 用的 200 MB 视频，放到这里就太大了，要另外导出一个小一点的版本。

---

## 在网页里定时

1. 打开[账号页](https://app.xingyuzhitong.com/accounts)，选 LinkedIn，在 LinkedIn 自己的页面登录授权。你的密码不会经过我们。
2. 新建内容，选中你的个人主页。
3. 写好文字，有图片或视频就加上。
4. 选时间。时区写在时间选择框旁边。
5. 看一遍预览，确认排期。

排好之后电脑关机也会照常发。想改内容，在开始发布前取消排期就行，文案会作为草稿留着。

---

## 照着别人怎么读来写

帖子一长，LinkedIn 只露出开头几行，后面要点开才能看。所以：

- **第一句就说重点。** 「三月份我们丢了最大的客户」有人看，「最近对韧性有些思考」很难。
- **段落要短，中间空一行。** 大多数人是在手机上看的。
- **话题标签两三个就够。** 它们也算在 3,000 字符里。
- **链接直接写进正文。** LinkedIn 的首条评论我们没法代发。

---

## 让 AI 备好一周的稿

Claude、Codex 等支持 MCP 的助手，接上 `https://app.xingyuzhitong.com/api/agent/mcp` 再登录就能用，所有套餐都可以。然后说：

```text
这是我这周的工作笔记：[粘贴笔记]
帮我写成三条 LinkedIn 帖子，发在我的个人主页。
用英文，第一人称，每条只讲一件事，不超过 1,200 字符，别用套话。
先把三条都给我看。我同意之后，
分别排在纽约时间周二、周三、周四早上 8:30。
```

每条都要自己看过再点头。用你的名字发出去的内容，得像你说的话，而且 AI 有可能写错数字或客户名字。

---

## 用接口发

付费套餐可以用一个请求存草稿并预检：

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "We cut onboarding from nine steps to four. Here is what we removed.",
    "accounts": ["My LinkedIn"],
    "scheduleAt": "2027-02-09T08:30:00-05:00",
    "dryRun": true
  }'
```

返回里有 `postId`。要真正排期，再调用 `POST /posts/{postId}/publish`，带上 `scheduledAt` 和 `"confirm": true`。

---

## 常见错误

- **把 X 的短文案原样贴过来。** LinkedIn 有地方讲来龙去脉，别浪费。
- **授权过期没留意。** LinkedIn 的授权有期限。账号提示需要处理时，重新连接一次，后面的排期才能继续发。
- **排完就不管了。** 别只照着「最佳发布时间」排，挑一个你能及时回复评论的时间。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [LinkedIn、X、Threads、Bluesky 一起发新品](https://app.xingyuzhitong.com/guides/zh/indie-founder-distribution-linkedin-x-threads-bluesky) · [跨时区排期不算错](https://app.xingyuzhitong.com/guides/zh/schedule-social-posts-across-timezones-without-mistakes) · [套餐价格](https://app.xingyuzhitong.com/pricing)
