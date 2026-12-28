# Claude 接 MCP，还是用 Zapier、Make：发社媒该怎么选

想让 Claude 帮你把内容发到 YouTube、TikTok、Instagram、LinkedIn 和 X，常见做法有两种：一种是让 Claude 通过 MCP 直接连上发布工具，另一种是在 Zapier 或 Make 里搭流程，由流程去发。两种做法解决的问题不一样，很多人是一起用的。

我们做的 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 属于前一种，看的时候请考虑这个立场。Zapier 的信息来自它的官方页面，查证日期是 2026 年 12 月 28 日。

---

## 先说结论

- **别的软件里发生了一件事，要跟着发一条内容：**用 Zapier 或 Make。「表格新增一行，就发一条 LinkedIn」正是它们擅长的。
- **你正在和 AI 一起改内容：**让 Claude 通过 MCP 连上发布工具。你可以问它连了哪些账号，边聊边改文案，做完预检再排期。

---

## 放在一起比

| | Content Distributor（MCP） | Zapier | Make |
|---|---|---|---|
| **主要用途** | 起草、预检、排期、查看社媒内容 | 连接几千个软件 | 可视化搭多步流程 |
| **MCP** | 云端托管，登录授权 | [官方托管](https://zapier.com/mcp)，登录授权 | 以官网为准 |
| **由什么触发** | 你或 AI 提出要求 | 其他软件里的事件，或 AI | 事件或定时 |
| **社媒平台** | 15 个平台，同一套操作 | 看各个应用的连接器 | 看各个应用的连接器 |
| **发布前检查** | 自带：`dryRun` 逐个账号给结果 | 试运行，或自己加审批步骤 | 试运行，或自己加审批步骤 |
| **用量怎么算** | 一条内容发一个账号算一次 | 多数按任务数 | 以官网价格页为准 |

---

## 在 Claude 桌面版里连接

Content Distributor 是云端服务，要用「连接器」来加。`claude_desktop_config.json` 这个文件只管在你电脑上运行的服务，把云端地址填进去是不生效的。

1. 在 Claude 里打开 **Customize → Connectors**（有的版本在 **Settings → Connectors**）。
2. 选 **Add custom connector**。
3. 填这个地址：

```text
https://app.xingyuzhitong.com/api/agent/mcp
```

4. 点 **Connect**，登录你的 Content Distributor 账号。

Claude 免费版可以加一个自定义连接器。团队版和企业版要先由管理员替整个组织添加。

---

## 可以直接用的提示词

```text
1. 列出我在 Content Distributor 里连接的账号。
2. 用下面的视频链接和要点，给 YouTube、Instagram、LinkedIn 各准备一条内容，每个平台单独写文案。
3. 先做预检，把每个账号的结果告诉我。
4. 等我说可以，再发布或排期。
```

最后一句很关键。你直接说「发布」，AI 会当成你已经同意；想先看检查结果，就要讲明让它等你。

---

## 两种一起用

常见分工是：Zapier 或 Make 负责盯事件、收集素材，发布工具负责社媒这一段。付费版可以让流程调用 [REST API](https://app.xingyuzhitong.com/developers) 建草稿，你在网页工作台看过之后再发。

**相关链接：**[产品介绍](https://app.xingyuzhitong.com/product) · [套餐价格](https://app.xingyuzhitong.com/pricing) · [Zapier MCP](https://zapier.com/mcp)
