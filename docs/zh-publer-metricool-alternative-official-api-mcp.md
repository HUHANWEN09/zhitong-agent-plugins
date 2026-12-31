# Publer 和 Metricool 的替代方案：MCP、API 和免费版对比

Publer 和 Metricool 都有官方 MCP，所以这一页里的三个工具都能接 Claude、ChatGPT 或 Cursor。真正的区别是：哪个套餐才能用 MCP，能发到哪些平台，数据分析做到什么程度。

三个工具里，[Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 是我们自己做的。Publer 和 Metricool 的信息都来自它们的官方页面，查证日期是 2026 年 12 月 28 日，决定之前请点开链接再确认一遍。

---

## 一张表看区别

| | Content Distributor by ZHITONG | Publer | Metricool |
|---|---|---|---|
| **官方 MCP** | 所有套餐，免费版也能用 | [Business 和 Enterprise 套餐](https://publer.com/help/en/article/how-to-set-up-and-use-publers-mcp-server-14orlq0/) | [所有套餐，免费版也能用](https://metricool.com/metricool-mcp-claude/) |
| **REST API** | 付费版，每月 7 美元起 | Business 和 Enterprise 套餐 | Advanced 及以上套餐 |
| **免费版** | 每月 10 次投递、每天 2 次，可选 2 个平台各 1 个账号 | 3 个账号（不含 X），每个账号最多排 10 条 | 1 个品牌，每月排 20 条，不含 LinkedIn 和 X |
| **付费怎么算** | 固定价：Pro 每月 7 美元，最多 10 个账号 | 按账号数和成员数计算 | 按品牌数：Starter 年付每月 20 美元起，月付 25 美元起 |
| **主要长处** | 平台多，网页和 AI 都能发 | 批量排期、旧帖循环发布、多工作区 | 数据分析、竞品跟踪、广告报表 |

「一次投递」指一条内容发到一个账号。同一个视频发三个账号，算三次。

---

## 支持哪些平台

- **三家都支持：**Facebook、Instagram、TikTok、YouTube、Threads、LinkedIn、X、Pinterest、Bluesky，其中有些要付费套餐。
- **Publer 还有：**Google 商家资料、WordPress、Mastodon、Telegram。
- **Metricool 还有：**Google 商家资料、Twitch。
- **Content Distributor 还有：**Mastodon、Telegram、Discord、Tumblr、Vimeo、Telegraph；不支持 Google 商家资料、WordPress 和 Twitch。

---

## 这些情况更适合 Publer

- 一次要排很多条。Publer 可以用 CSV 文件一次导入最多 500 条。
- 想把表现好的旧帖循环再发，或者给多个品牌、客户分开建工作区。
- 要发 WordPress 或 Google 商家资料。

## 这些情况更适合 Metricool

- 最看重数据。它能看竞品和广告数据，MCP 也能读取分析结果。
- 想在免费版里用 MCP，而且要排的条数超过我们免费版的额度。
- 需要白标或帖子审批，这些在它的高档套餐里有。

## 这些情况更适合 Content Distributor

- 想用较低的固定价格同时用上 AI 和 REST API。Pro 每月 7 美元，两样都有。
- 除了 YouTube、TikTok，还要发 Discord、Telegram 这类社群渠道。
- 想让 AI 先预检。`publish_post` 带上 `dryRun: true`，会逐个账号告诉你能发、缺设置还是发不了，这一步不会发布任何内容。
- 用脚本发布。有单文件的[命令行工具](https://app.xingyuzhitong.com/developers)，登录后所有套餐都能用。

---

## 用自己的 AI 试一下

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Claude 桌面版要把同一个地址加成自定义连接器。浏览器弹出后登录，再对 AI 说：

```text
列出我在 Content Distributor 里连接的账号。
用下面这段文字，给 LinkedIn 和 Bluesky 各准备一条草稿，Bluesky 用短一点的版本。
先做预检，把每个账号的结果告诉我，先不要发布。
```

---

## 换工具之前要知道

- 排好的帖子不会自动搬过来。先等旧工具里的发完，或者重新排一遍，避免同一条发两次。
- 在我们这里发 X 要用每月的点数，因为 X 的接口本身收费。
- 我们的数据分析比 Metricool 简单。需要竞品或广告报表的话，建议继续用 Metricool 看数据。

**相关链接：**[套餐价格](https://app.xingyuzhitong.com/pricing) · [开发者文档](https://app.xingyuzhitong.com/developers) · [Publer 套餐页](https://publer.com/plans) · [Metricool 价格页](https://metricool.com/pricing/)
