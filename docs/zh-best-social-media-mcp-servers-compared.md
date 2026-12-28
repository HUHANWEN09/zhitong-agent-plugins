# 社媒发布 MCP 对比：Postiz、Blotato、Buffer、Postproxy 和 Content Distributor

有了 MCP，Claude、Codex、Cursor 这类工具就能直接操作发布服务：列出账号、写草稿、排期、查结果。现在不少社媒工具都有官方 MCP，这一页比较其中五个。

五个里的 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 是我们自己做的，所以这不是中立排名，我们也不打分。另外四家的信息都来自官方页面，查证日期是 2026 年 12 月 28 日。

---

## 对比表

| | 可发布的平台 | 免费选项 | 最低付费价（按月付） | 哪些套餐能用 MCP |
|---|---|---|---|---|
| **Content Distributor** | 15 | 免费版：每月 10 次投递 | 每月 7 美元，最多 10 个账号 | 所有套餐 |
| **[Postiz](https://postiz.com/pricing)** | 30 多个 | 试用 7 天，也可以自己部署 | 每月 29 美元 | 所有套餐 |
| **[Blotato](https://www.blotato.com/pricing)** | 13 | 有试用，不含 API 和 MCP | 每月 29 美元 | 付费套餐 |
| **[Buffer](https://buffer.com/pricing)** | 11 | 免费版：3 个频道，每个最多排 10 条 | 每个频道每月 6 美元起 | 见 [Buffer 的 MCP 页](https://buffer.com/mcp) |
| **[Postproxy](https://postproxy.dev/pricing/)** | 12 | 免费版：每月 10 条 | 每月 17 美元 | 见[它的 MCP 页](https://postproxy.dev/mcp/) |

「一次投递」指一条内容发到一个账号。

---

## 怎么选

**Postiz** 是这五个里平台最多的，而且开源，可以装在自己的服务器上。最看重自己部署、自己管数据，又愿意维护的人，选它最顺。

**Blotato** 把发布和 AI 做内容放在一起。要注意，一创建 API 密钥，免费试用就结束，测试前先安排好。

**Buffer** 有可以长期用的免费版，做的时间也久。它按频道收费，频道少的人比较划算。

**Postproxy** 以接口为主，按连接的账号计价，另有给代理机构和 SaaS 的套餐。

**Content Distributor** 适合同一批账号既想在网页上管，又想让 AI 操作的创作者和小团队。优势是固定低价、免费版就能用 MCP，发布前还能逐个账号预检。如果你需要自己部署、白标账号，或者要发的平台不在我们支持的 15 个里，就不适合选我们。

---

## 挑 MCP 时值得问的五个问题

1. **是不是官方的？**社区自己包的，接口一变就可能失效。先看厂商官网上有没有。
2. **怎么登录？**用 OAuth 登录，就不用把密钥粘进配置文件。
3. **AI 能不能先检查？**有预检或草稿，发布前就能看到目标账号和设置。
4. **发完以后告诉你什么？**要能看到每个平台各自的状态，而不是整批只有一句「成功」。
5. **限制有哪些？**比较每月条数、每个平台能接几个账号，还有 X 怎么收费。

---

## 试用 Content Distributor

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

接好以后对 AI 说：「列出我连接的账号，告诉我每个账号能发什么。」

它在 MCP 官方注册表里的名称是 `com.xingyuzhitong/content-distributor`。支持的 15 个平台是 YouTube、TikTok、Instagram、Facebook 主页、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr、Vimeo、Telegram、Telegraph 和 Discord。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [套餐价格](https://app.xingyuzhitong.com/pricing) · [开发者文档](https://app.xingyuzhitong.com/developers)
