# 用命令行和 REST API 定时发布海外社媒内容

视频如果是脚本批量做出来的，最后一步发布也应该是一条命令。Content Distributor 有三种自动发布的方式，这一页讲清各自适合什么，并给出能直接用的例子。

---

## 先选对方式

| | 适合 | 套餐 |
|---|---|---|
| **命令行**（`zhitong.mjs`） | 在脚本或定时任务里发视频、图片 | 登录后所有套餐都能用 |
| **REST API** | 纯文字内容、自己的程序、n8n 这类工具 | 付费版 |
| **托管 MCP** | 配合 Claude Code、Codex、Cursor 等 AI 使用 | 所有套餐，包括免费版 |

三种方式和网页工作台共用同一批账号、草稿和排期。

---

## 命令行：只有一个文件，不用装依赖

需要 Node.js。所有套餐都可以用浏览器登录。放在服务器或定时任务里跑，建议改用[开发者接入页](https://app.xingyuzhitong.com/settings/developer)创建的接口密钥，这要付费版。

```bash
curl -O https://app.xingyuzhitong.com/agent/zhitong.mjs
node zhitong.mjs login       # 或者：export ZHITONG_API_KEY="你的密钥"

node zhitong.mjs doctor      # 检查权限和连接
node zhitong.mjs accounts    # 列出已连接的账号
```

先预检，再排期：

```bash
node zhitong.mjs publish \
  --file ./launch.mp4 \
  --text "Version 2 is out. Here is what changed." \
  --accounts "My YouTube,My TikTok" \
  --dry-run

node zhitong.mjs publish \
  --file ./launch.mp4 \
  --text "Version 2 is out. Here is what changed." \
  --accounts "My YouTube,My TikTok" \
  --at "2027-01-15T15:00:00Z"
```

- `--accounts` 填账号名或编号，用英文逗号隔开；`--group` 直接用保存好的账号分组。
- 视频已经在网上，就用 `--url` 代替 `--file`，要求是 HTTPS 直链。
- `--overrides settings.json` 给每个账号写不同的文案和设置。
- `--json` 输出方便程序读取的结果。
- `node zhitong.mjs status 内容编号 --wait` 等到各平台出结果。

命令行每次都要带一个文件或文件链接。只发文字，请用 REST API。

---

## REST API：建草稿、预检、发布

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

# 1. 建草稿
curl -s "$API/drafts" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: release-2-0-announcement" \
  -d '{"contentText":"Version 2 is out.","platformTargets":["账号编号"]}'

# 2. 用第 1 步返回的 postId 做预检
curl -s "$API/posts/内容编号/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dryRun":true}'

# 3. 定时发布
curl -s "$API/posts/内容编号/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scheduledAt":"2027-01-15T15:00:00Z"}'
```

账号编号从 `GET /accounts` 取。全部接口见 [OpenAPI 文件](https://app.xingyuzhitong.com/openapi.json)。

---

## 上自动化之前

- 密钥放在密钥管理工具或环境变量里，不要写进仓库。
- 开发时用测试密钥（`cdk_test_` 开头），它调用发布时只做检查。
- 请求次数按套餐有每日上限，也有每分钟上限。收到 429，按 `Retry-After` 的时间等一等。
- 排好的内容由我们的服务器发布，创建它的那台电脑可以关机。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
