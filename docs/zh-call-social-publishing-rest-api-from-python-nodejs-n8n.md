# 用 Python、Node.js 或 n8n 把内容发到海外社媒

脚本已经能渲染视频、写好文案，就差最后一步：发到各个账号。这篇给出 Python 和 Node.js 的完整代码，以及在 n8n 里的两种做法。

只想用 `curl` 或现成命令的话，看[命令行和 REST API 教程](https://app.xingyuzhitong.com/guides/zh/single-file-cli-rest-api-social-scheduling)。

---

## 准备工作

1. 在[网页工作台](https://app.xingyuzhitong.com)连接账号。
2. 到[开发者设置](https://app.xingyuzhitong.com/settings/developer)创建接口密钥。REST API 需要付费套餐。
3. 把密钥放进环境变量 `ZHITONG_API_KEY`，不要写在代码里。

建议先用测试密钥，它以 `cdk_test_` 开头，不会真的发布任何内容。

---

## 整个流程

1. **检查：** 调用 `POST /publish`，带上 `"dryRun": true`。它会存一条草稿，逐个检查账号，并返回 `postId`。
2. **排期或发布：** 调用 `POST /posts/{postId}/publish`。
3. **看结果：** 调用 `GET /posts/{postId}`。

第二步用的就是第一步那条草稿，所以检查过的和发出去的是同一份内容。

---

## Python

```python
import os
import time
import requests

API = "https://app.xingyuzhitong.com/api/agent/v1"
http = requests.Session()
http.headers["Authorization"] = f"Bearer {os.environ['ZHITONG_API_KEY']}"

def call(method, path, body=None):
    r = http.request(method, API + path, json=body, timeout=60)
    if not r.ok:
        raise RuntimeError(f"{r.status_code} {r.text}")
    return r.json()

post = {
    "text": "Version 2 is out. Here is what changed.",
    "accounts": ["My LinkedIn", "My Bluesky"],
    "media": {"url": "https://example.com/launch.mp4"},
    "dryRun": True,
}

# 文件可能还在导入，用同样的请求多问几次
for _ in range(20):
    check = call("POST", "/publish", post)
    if check["status"] != "processing":
        break
    time.sleep(15)

not_ready = [t for t in check["targets"] if t["status"] != "validated"]
if check["status"] != "draft" or not_ready:
    raise SystemExit(f"还不能发：{check['status']} {not_ready}")

post_id = check["postId"]
call("POST", f"/posts/{post_id}/publish", {"scheduledAt": "2027-02-10T22:00:00+08:00"})
print("已排期，查看：", check["reviewUrl"])
```

`accounts` 填账号名或编号都行。两个账号重名时，接口会让你选，不会自己挑一个。只发文字就去掉 `media`。

---

## Node.js

需要 Node.js 18 或更高版本，不用装别的包。存成 `post.mjs` 运行。

```javascript
const API = "https://app.xingyuzhitong.com/api/agent/v1";

async function call(method, path, body) {
  const res = await fetch(API + path, {
    method,
    headers: {
      Authorization: `Bearer ${process.env.ZHITONG_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: body && JSON.stringify(body),
  });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}

const check = await call("POST", "/publish", {
  text: "Version 2 is out. Here is what changed.",
  accounts: ["My LinkedIn", "My Bluesky"],
  dryRun: true,
});

const notReady = (check.targets ?? []).filter((t) => t.status !== "validated");
if (check.status !== "draft" || notReady.length) {
  console.error("还不能发：", check.status, notReady);
  process.exit(1);
}

await call("POST", `/posts/${check.postId}/publish`, {
  scheduledAt: "2027-02-10T22:00:00+08:00",
});
console.log("已排期：", check.reviewUrl);
```

---

## n8n

**做法一：装社区节点。** 自己部署的 n8n，如果允许社区包，打开 **Settings → Community Nodes**，安装：

```text
@xingyuzhitong/n8n-nodes-content-distributor
```

它能上传素材、建草稿、检查、发布或排期，也能读取结果。

**做法二：用 HTTP Request 节点。** 所有 n8n 都能用。先用接口工具打开 `https://app.xingyuzhitong.com/openapi.json`，可以看到全部接口，再加一个 [HTTP Request 节点](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)：

- 方法选 `POST`，地址填 `https://app.xingyuzhitong.com/api/agent/v1/publish`
- 凭据选 **Header Auth**，名称填 `Authorization`，值填 `Bearer 你的密钥`
- 正文用上面例子里的 JSON

两种做法都建议在检查和发布之间加一步人工确认，并关掉发布节点的 **Retry On Fail**。

---

## 查看结果

发布需要时间，第一次返回的不一定是最终结果，过一会儿再查：

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/posts/POST_ID?wait=25&summary=true" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

`wait=25` 表示最多等 25 秒，状态一有变化就返回。每个账号都有自己的状态。

---

## 常见错误

- **超时后马上重发。** 先查这条内容，可能已经发出去了。
- **以为 TikTok 和 YouTube 只给文字就行。** 它们需要视频（TikTok 也可以是图片），还要给每个账号填好可见范围等设置。
- **时间没带时区。** 结尾写 `Z`，或者写 `+08:00` 这样的偏移。
- **只看 HTTP 状态码。** 返回 `200` 时，里面仍可能有账号没准备好。

**相关链接：** [开发者文档](https://app.xingyuzhitong.com/developers) · [测试密钥和预检](https://app.xingyuzhitong.com/guides/zh/test-social-publishing-pipelines-with-test-api-keys-and-dryrun) · [重试失败的内容](https://app.xingyuzhitong.com/guides/zh/retry-failed-social-posts-reschedule-webhooks-api) · [套餐价格](https://app.xingyuzhitong.com/pricing)
