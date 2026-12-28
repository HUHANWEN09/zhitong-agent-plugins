# 产品更新怎么同时发 LinkedIn、YouTube、Pinterest、Telegram 和 Discord

一次产品更新，要讲给好几类人听。客户可能在 LinkedIn 上看到，遇到问题的人会在 YouTube 搜到演示，老用户则守在 Telegram 或 Discord。一份素材可以照顾到所有人，前提是每个版本都答到点子上。

---

## 一次更新，五个版本

| 渠道 | 那里的人想看什么 | 要准备什么 |
|---|---|---|
| **LinkedIn** | 对他们的工作有什么用 | 两三小段文字，配图或视频 |
| **YouTube** | 看实际怎么用 | 演示视频，标题好搜，简介写全 |
| **Pinterest** | 以后用得上的点子 | 竖图或竖屏视频，标题具体，带目标链接 |
| **Telegram** | 快点知道消息 | 几行字加链接 |
| **Discord** | 细节，还有提问的地方 | 完整的更新列表 |

---

## 排期前先知道这些差别

- **LinkedIn：**个人主页可以正常发布。公司主页目前用的是 LinkedIn 的开发层级，请求次数上限比较低。
- **YouTube：**要选可见范围，并说明是不是儿童内容。
- **Pinterest：**目标链接有单独的一栏，不要只写在描述里。
- **Telegram：**把机器人加为频道管理员，文件最大 50 MB。
- **Discord：**通过频道 Webhook 发布，正文最多 2,000 个字符，每个文件最大 10 MiB。演示视频更大的话，发 YouTube 链接就好。

---

## 设置一次，以后反复用

在 [Content Distributor](https://app.xingyuzhitong.com) 连好账号，存成一个分组，比如叫「产品更新」。下次直接选分组，不用再挑五个账号。

想让 AI 来准备，就用 MCP 接上：

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录就行，不用复制密钥。所有套餐都能用 MCP，包括免费版。

```text
读这份更新日志：[贴上内容或链接]
给账号分组「产品更新」准备一条内容。
- LinkedIn：讲清解决了客户的什么问题
- YouTube：用 https://example.com/demo.mp4，标题好搜，简介写全
- Pinterest：标题用别人会搜的词，链接到 https://example.com/new
- Telegram：三行字加链接
- Discord：列出全部改动，视频超过 10 MiB 就放 YouTube 链接
先做预检，缺什么列给我。
```

---

## 时间怎么安排

不用所有平台同一分钟发。可以先发 YouTube，等视频能看了，再把链接发到 Telegram 和 Discord；LinkedIn 放在受众的上班时间。各渠道时间不同，就分成几条内容来排。

过几天到数据页比较效果。Discord 的 Webhook 不提供统计，那边就看有多少人回复。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
