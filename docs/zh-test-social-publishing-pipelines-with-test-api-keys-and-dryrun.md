# 怎么测试社媒发布脚本，又不会真的发出去

发布脚本有没有问题，最怕是在公司主页上看到一条「test 123」才知道。开发时用测试密钥，正式发布前先预检，再处理好几种常见报错，就不会误发。

---

## 测试密钥和预检有什么不同

| | 测试密钥 | 正式密钥加预检 |
|---|---|---|
| **密钥开头** | `cdk_test_` | `cdk_live_` |
| **会不会真的发布** | 不会 | 去掉 `dryRun` 就会 |
| **适合** | 开发和自动化测试 | 正式发布前的最后检查 |

两种都在[开发者设置](https://app.xingyuzhitong.com/settings/developer)里创建。REST API 需要付费套餐。

---

## 测试密钥能做什么

- 读取你真实的账号和内容
- 上传素材、创建草稿
- 做全部发布检查，即使请求里写的是直接发布

它不能修改已有草稿、回复评论或取消内容，这些请求会返回 `403`。它建的草稿和传的文件是真实存在的，会出现在工作区里，建议起个好认的名字，用完删掉。

---

## 做一次检查

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "[TEST] Nightly build check",
    "accounts": ["My LinkedIn", "My TikTok"],
    "media": {"url": "https://example.com/sample.mp4"},
    "dryRun": true
  }'
```

然后看 `targets` 里每个账号的状态：

| 状态 | 意思 | 谁来处理 |
|---|---|---|
| `validated` | 全部检查通过 | 不用处理 |
| `needs_settings` | TikTok 或 YouTube 的设置没填全 | 脚本按用户的回答补上 |
| `needs_confirmation` | 需要用户到网页上确认 | 用户，打开返回的链接 |
| `blocked` | 现在这样发不了 | 看 `reason` 和 `handledBy` |

只要有一个账号没准备好，其他通过的账号会显示 `ready`。脚本应该等到全部都是 `validated` 再往下走。

---

## 放进自动化测试

```bash
#!/usr/bin/env bash
set -euo pipefail

RESULT=$(curl -sS --fail-with-body \
  "https://app.xingyuzhitong.com/api/agent/v1/publish" \
  -H "Authorization: Bearer $ZHITONG_TEST_KEY" \
  -H "Content-Type: application/json" \
  -d @post.json)

echo "$RESULT" | jq -e '.targets | length > 0 and all(.status == "validated")' > /dev/null \
  || { echo "$RESULT" | jq '.targets'; exit 1; }
```

把测试密钥存进构建系统的机密变量。就算有人误删了 `post.json` 里的 `dryRun`，测试密钥也发不出去。

---

## 调用次数上限

每天的次数按账号所有者合计，UTC 零点（北京时间早上 8 点）重置。AI 助手和 REST API 共用。

| 套餐 | 每天次数 |
|---|---|
| **Pro** | 1,000 |
| **Pro Plus** | 5,000 |
| **Max** | 20,000 |
| **Ultra** | 50,000 |
| **Ultra Plus** | 100,000 |

注册后的前 7 天减半。创建草稿这类写操作，每分钟最多 60 次。

几个有用的响应头：

- `X-RateLimit-Remaining-Day`：今天还剩多少次。
- `Retry-After`：和 `429` 一起返回，表示要等多少秒。
- `X-Request-Id`：这次请求的编号，联系客服时带上。

---

## 哪些情况可以重试

| 返回 | 怎么办 |
|---|---|
| `429` | 按 `Retry-After` 等一会儿再试 |
| `400`、`402`、`403` | 修改请求、套餐或密钥，重试没有用 |
| `409` | 看代号，说明状态变了，或需要有人做决定 |
| `5xx` 或超时 | 先查这条内容的状态，再决定 |

创建草稿时带上 `Idempotency-Key` 请求头，16 到 128 位，可以用字母、数字、连字符和下划线。网络出错后用同一个键重发同样的请求，拿回的还是原来那条草稿，不会多出一条。

---

## 正式上线

1. 换成正式密钥，预检保留。
2. 第一条只发到一个方便清理的账号。
3. 查看结果，并到平台上打开看一眼。
4. 没问题再加上其他账号。

检查通过，说明内容已经可以提交，最后收不收还是平台说了算，所以发完一定要查结果。

**相关链接：** [开发者文档](https://app.xingyuzhitong.com/developers) · [Python 和 Node.js 示例](https://app.xingyuzhitong.com/guides/zh/call-social-publishing-rest-api-from-python-nodejs-n8n) · [看懂各种报错](https://app.xingyuzhitong.com/guides/zh/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok) · [套餐价格](https://app.xingyuzhitong.com/pricing)
