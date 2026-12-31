# 用 OpenAI Codex CLI 发布海外社媒内容

OpenAI 的 Codex CLI 支持云端 MCP，所以它不只能写发布文案。接上 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 以后，它可以列出你的社媒账号，给每个平台准备合适的版本，做完预检再排期。

---

## 1. 添加服务

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录。没有弹出，就运行：

```bash
codex mcp login content-distributor
```

也可以添加我们的插件市场，再从里面安装 `content-distributor`，插件带有给 AI 看的使用说明：

```bash
codex plugin marketplace add HUHANWEN09/zhitong-agent-plugins
```

## 2. 至少连一个账号

账号在[网页工作台](https://app.xingyuzhitong.com)里连接，因为每个平台都要在它自己的页面上由你授权。你让 Codex 发到还没连的平台，它也可以把连接地址给你。

免费版足够试用：两个平台各一个账号，每月 10 次投递，每天 2 次。

## 3. 先做个小任务

```text
列出我在 Content Distributor 里连接的账号。
每个账号能发什么，有没有需要处理的？
```

## 4. 用项目里的内容来写

Codex 本来就能读你的仓库，直接告诉它看哪里：

```text
读 README.md 和最近 10 次提交。
写一条简短的更新，说说这周用户能感受到的变化。
- LinkedIn：写成一个小故事，正文里不放话题
- X：一句话加链接
- Bluesky：同样的意思，语气随意一点
建成一条草稿，每个账号用各自的文案。
先做预检，发布之前全部给我看。
```

## 5. 你点头再发

回复「发布」，或者「排到明天早上 9 点，柏林时间」。记得说清时区。内容由我们的服务器到点发出，不用一直开着 Codex。

---

## 它会用到哪些工具

| 工具 | 作用 |
|---|---|
| `list_accounts` | 查看连接的账号和状态 |
| `import_media_from_url` | 用 HTTPS 直链导入图片或视频 |
| `create_draft` | 给多个账号存一条草稿 |
| `publish_post` | 预检（`dryRun`）、发布或排期 |
| `get_post` | 查看每个平台的状态 |
| `cancel_post` | 取消排期 |

---

## 遇到问题怎么办

- **看不到工具。**运行 `codex mcp list`，确认里面有 `content-distributor`，再重启 Codex。
- **账号显示已过期。**到工作台重新连接这个账号，其他账号的排期不受影响。
- **想不通过 AI 自动跑。**用[命令行或 REST API](https://app.xingyuzhitong.com/developers)。命令行登录后所有套餐都能用，REST API 要付费版。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
