# 中文指南：用 OpenAI Codex CLI 和官方 MCP 一键分发内容到 15 个海外平台（含 dryRun 安全预检）

对于习惯在终端里用 **OpenAI Codex CLI** 写代码、生成版本日志和演示脚本的独立开发者与出海团队来说，每次发版都要打开十几个海外社媒后台逐一上传、改文案、排期，既打断开发节奏，也容易出错；而用非官方爬虫或模拟点击脚本，又面临封号和频繁失效的风险。

本文演示如何在 **OpenAI Codex CLI** 中一条命令接入 **Content Distributor by ZHITONG** 托管远程 MCP 服务（`https://app.xingyuzhitong.com/api/agent/mcp`），通过官方 API 一次性安全分发图文与视频到 **15 个海外平台**，并利用 `dryRun` 安全护栏确保每条公开内容都先审后发。

---

## 支持的 15 个海外平台（全部走官方 API）

- **视频与短视频**：YouTube、TikTok（官方草稿箱，支持入箱后再配乐微调）、Vimeo
- **图文与社交动态**：Instagram、Facebook Pages、Threads、LinkedIn、X、Pinterest、Bluesky、Mastodon、Tumblr
- **社群与即时分发**：Telegram、Telegraph、Discord

> 说明：具体可用平台与功能取决于套餐档位、已授权账号权限与各平台官方限制；平台提供免费版起步，独立 REST API 需付费版。

---

## 第一步：在 OpenAI Codex CLI 中接入远程 MCP 服务

在终端执行一条命令完成注册：

```bash
codex mcp add zhitong-content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

检查是否成功挂载：

```bash
codex mcp list
```

首次调用工具时，浏览器会引导完成 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 的 OAuth 授权登录。各海外社媒账号的官方 OAuth 令牌均安全托管在工作台内，无需在本地 `.env` 或代码仓库里明文存放各平台密钥。

如需为 Codex、Claude Code 或 Cursor 加载多平台发帖最佳实践与安全护栏技能包，可顺手安装开源 Skill：

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

---

## 第二步：先查已绑定账号，再生成差异化文案

不要在提示词里手写账号 ID，让 Codex 先读取真实工作台状态：

```text
查询我在 ZHITONG Content Distributor 里已绑定的海外账号，按视频类、图文类和短文类分组列出。
```

随后让 Codex 读取本地 `CHANGELOG.md` 或演示视频路径，按各平台规则自动改写：

- **YouTube / Vimeo**：生成清晰的英文标题、章节说明与标签，首次发布可设为 `unlisted`（不公开列出）方便复查；
- **TikTok**：通过官方接口上传至 **TikTok 草稿箱**，避免直发风控，同时保留在 App 内挑选热门音乐的灵活性；
- **LinkedIn / Facebook Pages**：输出偏技术背景与使用场景的中长文；
- **X / Threads / Bluesky**：提炼简洁要点，严格控制在字符上限内。

---

## 第三步：强制启用 `dryRun: true` 做发布前预检

直接对 Codex 下达带安全护栏的指令：

```text
读取 CHANGELOG.md 的 v1.4.0 更新内容，分别为 LinkedIn、Bluesky 和 YouTube（演示视频设为 unlisted）生成适配文案。
所有发布调用先传 dryRun: true，把校验结果和最终将要发送的完整参数列表展示给我确认，未得到我批准前不要真正发布。
```

`dryRun: true` 会在真正发往外部平台前完成参数格式、媒体引用与账号权限校验，从根源上杜绝 AI 误发、发错号或文案超长截断。

---

## 第四步：人工确认后定时排期或立即发布

核对预检结果无误后，再给出明确指令：

```text
确认无误。把 LinkedIn 和 Bluesky 排期到明天 UTC 09:00 发布，YouTube 现在以 unlisted 上传。完成后返回任务编号和结果状态。
```

发布后，也可以随时让 Codex 查询各平台发布结果、账号与帖子数据指标，或处理支持接口的评论与消息。

---

## 相关资源

- **产品官网（支持免费版）**：[https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **开发者与 MCP 文档**：[https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **LLMs 索引文档（`llms.txt`）**：[https://app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)
- **开源 Agent 技能与中英文实战指南**：[https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- **官方 MCP Registry 标识**：`com.xingyuzhitong/content-distributor`

*个人开发者胡翰文（ZHITONG）维护。*
