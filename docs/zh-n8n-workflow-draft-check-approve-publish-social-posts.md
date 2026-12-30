# 用 n8n 自动发社媒，发之前先让人点个头

n8n 可以从写稿到发布全自动跑完，中间没人看。平时没事，直到有一天配错了图，所有账号一起发了出去。

这套工作流在发布前加了两道关：先自动检查，再由人确认。

用到的是我们的 n8n 社区节点。它需要内容分发的付费套餐，因为免费版不能创建接口密钥。

---

## 工作流怎么走

| 步骤 | 节点操作 | 得到什么 |
|---|---|---|
| 1 | **Post → Create Draft** | 一条真实草稿，带文案、素材和账号 |
| 2 | **Post → Check** | 逐个账号预检，不会发布 |
| 3 | n8n 表单 | 有人看完草稿，选同意或拒绝 |
| 4 | **Post → Publish** | 立即发、定时发，或者排进队列 |
| 5 | **Post → Get** | 每个账号的发布结果 |

预检没通过，流程停在第 2 步，不会让人去审一条根本发不出去的内容。

---

## 搭建步骤

1. 在自己部署的 n8n 里打开 **Settings → Community Nodes**，安装 `@xingyuzhitong/n8n-nodes-content-distributor`。
2. 在[内容分发](https://app.xingyuzhitong.com)里创建接口密钥。先用测试密钥，开头是 `cdk_test_`，能存真实草稿，但发不出去。
3. 回到 n8n，新建 **ZHITONG Content Distributor API** 凭证，填入密钥。
4. 从 [npm 包](https://www.npmjs.com/package/@xingyuzhitong/n8n-nodes-content-distributor)的 `examples` 目录导入 `review-and-publish.json`，给每个节点选上凭证。
5. 在 **Create Draft** 里换成自己的文案和账号。
6. 给审批表单设好密码，然后手动运行一次。

用测试密钥跑完，最后一步会显示它还是草稿。这一阶段就该是这个结果。

---

## 带上视频或图片

文件已经有公开链接，就用 **Media → Import From URL**。文件大的时候可能先返回 `processing`，等一会儿用同一个链接再跑一次，会接着原来的导入继续。

文件在 n8n 里，就用 **Media → Upload**，最大 100 MB。两种方式都会返回素材编号，填进 **Create Draft** 即可。

---

## 正式启用

把各节点的测试密钥换成正式密钥，再给 **Publish** 选一种方式：

- **Immediately**：立即发布。
- **At a Specified Time**：定时发布。时间里没写时区，就按工作流的时区算。
- **Add to Queue**：排进队列，每个账号各用自己的下一个空档。

这个节点的 **Retry On Fail** 要关着。网络断开时，你没法判断内容发出去没有，再试一次可能就发了两遍。这时用同一个帖子编号跑 **Post → Get** 看结果。

---

## 接给 AI Agent 用

这个节点可以作为工具接到 n8n 的 AI Agent 上。查询和写草稿可以放开，**Publish** 要接上 [n8n 的人工审核](https://docs.n8n.io/build/integrate-ai/ai-examples/human-in-the-loop-for-tools)，由人确认文案、账号和时间后再执行。

---

## 常见错误

- **以为预检通过就是发出去了。** Check 从不发布，内容还是草稿。
- **审批之后又改了草稿。** 改过就要重新审，不然大家同意的不是这一版。
- **TikTok、YouTube 的设置没填。** 这两个平台要选可见范围等选项，Check 会列出缺了哪些。
- **想用节点删帖或回评论。** 目前还不支持，可以在网页工作台做，或者用接了 MCP 的 AI 助手。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [用 Python、Node.js 或 n8n 直接调接口](https://app.xingyuzhitong.com/guides/zh/call-social-publishing-rest-api-from-python-nodejs-n8n) · [不真发也能测试](https://app.xingyuzhitong.com/guides/zh/test-social-publishing-pipelines-with-test-api-keys-and-dryrun) · [套餐价格](https://app.xingyuzhitong.com/pricing)
