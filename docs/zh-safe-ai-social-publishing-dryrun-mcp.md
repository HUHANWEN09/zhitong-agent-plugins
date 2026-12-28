# AI 自动发社媒，怎么避免误发：预检和人工确认

让 AI 写文案，风险不大；让它按「发布」，就不一样了。选错账号、文案没改完、漏了商业声明，都会立刻公开。解决办法不是不让 AI 碰，而是把准备、检查、发布分开，并且想清楚在哪一步要它问你。

下面用 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 的 MCP 说明具体怎么做。

---

## 分成三步

1. **存草稿。**`create_draft` 保存文案、素材、目标账号和各账号的设置。这时什么都没有公开，你可以在网页工作台打开草稿来改。
2. **做预检。**`publish_post` 带上 `dryRun: true`，会逐个检查目标账号并给出结果，草稿不会变。
3. **发布或排期。**同一个工具去掉 `dryRun` 就是正式发布，给了时间就是排期。

## 预检会告诉你什么

| 状态 | 你要做的 |
|---|---|
| `ready` | 不用做什么 |
| `needs_settings` | 补上缺的设置，比如 YouTube 是不是儿童内容、TikTok 谁能看 |
| `needs_confirmation` | 按提示做一个决定 |
| `blocked` | 看原因：授权过期、文件太大、超出套餐额度等 |

还有一个容易漏的地方它也会拦：文案读起来像推广，TikTok 却没有填商业声明，这时会先停下来，让 AI 来问你。

预检也有管不到的事。平台收到内容以后，仍可能按自己的内容规则拒绝，所以发完还要看最终状态。

---

## 想清楚什么时候要它问你

最容易忽略的一点：**你让 AI 发布，就等于已经同意。**它不会再问第二遍。想先看，就在提示词里写明：

```text
给 LinkedIn 和 X 准备这条内容。
先做预检，把账号名、最终文案和发布时间列给我。
等我说「发布」再发。
```

如果每次都要这样，就写进 AI 每次都会读的说明文件，例如 `CLAUDE.md` 或 `AGENTS.md`：

```text
发布或排期社媒内容之前，必须先把预检结果给我看。
```

---

## 还能怎么减少失误

- **搭流程时用测试密钥。**付费版的 REST API 有 `cdk_test_` 开头的测试密钥，可以建草稿，但调用发布时只做检查。
- **重试时用同一个幂等键。**请求超时后用原来的键再发一次，拿到的还是同一条草稿，不会多出一条。
- **先查状态再重试。**结果不明确时，先查这条内容的状态，平台可能已经收下了。
- **排期留一点余量。**排在一小时以后的内容，还来得及取消。

---

## 接上你的 AI

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录就行，不用复制密钥。所有套餐都能用 MCP，包括免费版。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
