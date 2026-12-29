# 多平台发布有一个失败了，怎么只重试那一个

六个账号里有一个没发出去。如果整条重发，另外五个账号的粉丝就会看到两遍。正确做法是只重试失败的那个，再用回调让系统主动通知你。

---

## 先选对操作

| 遇到的情况 | 用什么 | 什么时候能用 |
|---|---|---|
| 某个账号失败 | **重试**这个账号 | 它的状态是 `failed` |
| 时间不对 | **改期** | 还没开始发布 |
| 不想发了 | **取消** | 还没开始发布 |
| 不小心取消了 | **恢复**成草稿 | 是你自己取消的 |
| 不确定发没发出去 | **先去平台上看** | 任何时候 |

---

## 只重试一个账号

一条内容里的每个账号都是一个「目标」，有自己的编号。先查出失败的是哪个，再重试：

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

curl -s "$API/posts/POST_ID" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"

curl -s -X POST "$API/posts/POST_ID/targets/TARGET_ID/retry" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

已经发成功的账号不受影响。重试前先解决原因，比如重新登录，不然还会失败。重发会占用套餐额度。

---

## 结果不明时

如果刚好在关键时刻断线，内容可能已经公开了。这时重试会返回 `409` 和这个代号：

```text
MAIN_WEB_DUPLICATE_RISK_CONFIRMATION_REQUIRED
```

先到平台上看一眼。确定没有，再带上这段正文重试：

```json
{ "confirmDuplicateRisk": true }
```

它的意思是：你知道有可能发出两条，也愿意接受。不要让脚本自动带上它。

---

## 改期或取消

```bash
# 改时间
curl -s "$API/posts/POST_ID/reschedule" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scheduledAt":"2027-02-11T22:00:00+08:00"}'

# 或者取消
curl -s -X POST "$API/posts/POST_ID/cancel" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

一旦开始发布，这两个操作都会返回 `409`。改期只能用在已经排好的内容上；草稿第一次定时间，要用发布接口。取消后，本月已占的额度不会退回，但同一条内容当月再提交，不会重复扣。

---

## 让系统主动通知你

Max 及以上套餐里，工作区的所有者和管理员可以添加最多 3 个回调地址，地址必须是公网 HTTPS。

```bash
curl -s "$API/webhooks" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/content-distributor"}'
```

返回里的 `secret` 要存好，它只显示这一次。

| 事件 | 什么时候发 |
|---|---|
| `post.target.published` | 某个账号发布成功 |
| `post.target.attention` | 某个账号失败，或需要你处理 |
| `post.target.patrol_alert` | 已发布的内容后来被删除，或看不到了 |

一般一分钟左右就会收到。通知里有编号、链接和结果代号，不含你的文案。

---

## 核对签名

每次通知都带一个请求头，形如 `X-Content-Distributor-Signature: t=1799676000,v1=...`。要用收到的原始正文核对，再去解析 JSON：

```python
import hashlib
import hmac
import time

def is_valid(secret: str, header: str, raw_body: bytes) -> bool:
    parts = dict(p.split("=", 1) for p in header.split(","))
    if abs(time.time() - int(parts["t"])) > 300:
        return False
    signed = parts["t"].encode() + b"." + raw_body
    expected = hmac.new(secret.encode(), signed, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts["v1"])
```

- **5 秒内返回 `2xx`**，耗时的处理放到后面做。
- **同一条可能收到多次。** 没收到成功回应时，我们会在大约 15 小时内最多重试 5 次。把事件的 `id` 存下来，见过的就跳过。
- **地址别长期失效。** 连续失败满一天且达到 30 次，这个回调会自动停用。

---

## 发出去之后又不见了

发布成功不代表一直都在。我们之后还会再检查，把被删除或看不到的内容列出来：

```bash
curl -s "$API/alerts" -H "Authorization: Bearer $ZHITONG_API_KEY"
```

标记「已处理」只是从列表里去掉提醒，不会改动平台上的内容。

---

## 也可以交给 AI

```text
查一下最近 3 天有账号失败的内容，说清每个的原因。
我同意的才重试。
结果不明的，把账号链接给我，我自己去看。不要替我确认重复风险。
```

**相关链接：** [看懂各种报错](https://app.xingyuzhitong.com/guides/zh/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok) · [Python 和 Node.js 示例](https://app.xingyuzhitong.com/guides/zh/call-social-publishing-rest-api-from-python-nodejs-n8n) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
