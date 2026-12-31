# Ayrshare、Upload-Post 和 Content Distributor：海外社媒发布 API 怎么选

Ayrshare、Upload-Post 和 Content Distributor 都能用一套接口发多个海外平台，也都有给 AI 用的官方 MCP。真正的区别在于它们为谁而做，这一点比功能清单更能决定你该选哪个。

[Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 是我们自己做的。另外两家的信息来自它们的官方页面，查证日期是 2026 年 12 月 28 日，购买前请到官网再确认价格。

---

## 先看你是哪种情况

- **你在做 SaaS，要替成千上万个客户发内容：**先看 Ayrshare。多用户管理和白标授权是它的主业。Content Distributor 不提供白标和多租户，条款也不允许转售接口。
- **你主要想要一个上传接口，平台越多越好，再带一点免费额度：**先看 Upload-Post。
- **你发的是自己的内容，有时手动发，有时让 AI 发：**Content Distributor 就是为这种情况做的。网页、MCP、REST API 和命令行共用同一批账号、草稿和排期。

---

## 对比表

| | Content Distributor by ZHITONG | Ayrshare | Upload-Post |
|---|---|---|---|
| **适合谁** | 创作者、小团队和他们自己的 AI | SaaS 平台、代理机构、企业 | 开发者和企业 |
| **官方列出的平台数** | 15 | 14+ | 22 |
| **官方 MCP** | 有，登录授权即可 | 有 | 有 |
| **REST API** | 付费版可用 | 有 | 有 |
| **免费选项** | 免费版：每月 10 次投递，可用网页和 MCP | Launch 套餐试用 28 天 | 免费版：每月上传 10 次，不用绑卡 |
| **最低付费价（按月付）** | 每月 7 美元（Pro，最多 10 个账号） | 每月 149 美元（Premium，1 个 profile） | 每月 24 美元（Basic） |
| **替你的客户发布** | 不提供 | 高阶套餐支持 | 以官网为准 |

来源：[Ayrshare 价格页](https://www.ayrshare.com/pricing/)、[Upload-Post 价格页](https://www.upload-post.com/pricing/)、[我们的价格页](https://app.xingyuzhitong.com/pricing)。

---

## 怎么接 Content Distributor

**MCP，所有套餐都能用。**不需要密钥，浏览器弹出后登录就行。

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# OpenAI Codex CLI
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Cursor 在 `~/.cursor/mcp.json` 里加上：

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

**REST API 和命令行。**命令行登录后所有套餐都能用，REST API 要付费版。先在工作台创建密钥，再按[开发者文档](https://app.xingyuzhitong.com/developers)接入。一般分三步：

1. 创建草稿，选好要发的账号。
2. 带上 `dryRun` 调用发布接口，看每个账号的预检结果。
3. 正式发布或排期，之后查询这条内容在各平台的状态。

---

## 不管选哪家，都先问清这几点

- **你要发的那种内容支不支持。**同样写着「支持 Instagram」，可能是图文、Reels、轮播，也可能只有其中一部分。
- **TikTok 怎么发。**是直接公开，还是先送到 TikTok 收件箱由你在 App 里完成。这两种 Content Distributor 都支持。
- **X 怎么收费。**X 的接口本身要钱，每家都得限量或者把成本算进去。我们的做法是每月给点数。
- **出错以后怎么办。**要能看到每个平台各自的状态，重试时不会重复发。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
