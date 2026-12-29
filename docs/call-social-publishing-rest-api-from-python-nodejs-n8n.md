# Publish to Social Media from Python, Node.js or n8n

Your script already renders the video or writes the post. This guide adds the last step: send it to your social accounts, check it, and schedule it. You get working code for Python and Node.js, and two ways to do it in n8n.

If you prefer plain `curl` or a ready-made command, see [the CLI and REST API guide](https://app.xingyuzhitong.com/guides/single-file-cli-rest-api-social-scheduling).

---

## Before you start

1. Connect your accounts in the [workbench](https://app.xingyuzhitong.com).
2. Create an API key in [developer settings](https://app.xingyuzhitong.com/settings/developer). The REST API needs a paid plan.
3. Keep the key in an environment variable called `ZHITONG_API_KEY`, never in your code.

Start with a test key. It begins with `cdk_test_`, and it can't publish anything.

---

## The flow

1. **Check:** `POST /publish` with `"dryRun": true`. This saves a draft, checks every account and returns a `postId`.
2. **Schedule or publish:** `POST /posts/{postId}/publish`.
3. **Read the result:** `GET /posts/{postId}`.

Because step 2 uses the draft from step 1, you publish exactly what you checked.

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
    r = http.request(method, API + path, params={"lang": "en"}, json=body, timeout=60)
    if not r.ok:
        raise RuntimeError(f"{r.status_code} {r.text}")
    return r.json()

post = {
    "text": "Version 2 is out. Here is what changed.",
    "accounts": ["My LinkedIn", "My Bluesky"],
    "media": {"url": "https://example.com/launch.mp4"},
    "dryRun": True,
}

# The file may still be importing, so repeat the same request until it is done.
for _ in range(20):
    check = call("POST", "/publish", post)
    if check["status"] != "processing":
        break
    time.sleep(15)

not_ready = [t for t in check["targets"] if t["status"] != "validated"]
if check["status"] != "draft" or not_ready:
    raise SystemExit(f"Not ready: {check['status']} {not_ready}")

post_id = check["postId"]
call("POST", f"/posts/{post_id}/publish", {"scheduledAt": "2027-02-10T14:00:00Z"})
print("Scheduled. Review it at", check["reviewUrl"])
```

`accounts` takes names or IDs. If two accounts share a name, the API asks you to choose instead of picking one. Remove `media` for a text-only post.

---

## Node.js

This needs Node.js 18 or later and no packages. Save it as `post.mjs`.

```javascript
const API = "https://app.xingyuzhitong.com/api/agent/v1";

async function call(method, path, body) {
  const res = await fetch(`${API}${path}?lang=en`, {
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
  console.error("Not ready:", check.status, notReady);
  process.exit(1);
}

await call("POST", `/posts/${check.postId}/publish`, {
  scheduledAt: "2027-02-10T14:00:00Z",
});
console.log("Scheduled:", check.reviewUrl);
```

---

## n8n

**Option 1: the community node.** On a self-hosted n8n that allows community packages, open **Settings → Community Nodes** and install:

```text
@xingyuzhitong/n8n-nodes-content-distributor
```

It can upload media, create a draft, check it, publish or schedule it, and read the result.

**Option 2: the HTTP Request node.** This works on any n8n. Import `https://app.xingyuzhitong.com/openapi.json` into your API client to browse every endpoint, then add an [HTTP Request node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/) with:

- Method `POST`, URL `https://app.xingyuzhitong.com/api/agent/v1/publish`
- A **Header Auth** credential with the name `Authorization` and the value `Bearer YOUR_KEY`
- The same JSON body as in the examples above

Either way, put an approval step between the check and the publish step, and turn off **Retry On Fail** on the publish node.

---

## Read the result

Publishing takes time, so don't treat the first response as the final one. Ask again:

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/posts/POST_ID?wait=25&summary=true&lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

`wait=25` holds the request for up to 25 seconds until something changes. Each account has its own status.

---

## Common mistakes

- **Resending after a timeout.** Read the post first. It may have gone out already.
- **Expecting TikTok and YouTube to work with text alone.** They need a video or, for TikTok, images, plus privacy and other settings for each account.
- **Sending a time without a zone.** Use `Z` or an offset such as `-05:00`.
- **Checking only the HTTP status.** A `200` can still list an account that isn't ready.

**Links:** [Developer docs](https://app.xingyuzhitong.com/developers) · [Test keys and dry runs](https://app.xingyuzhitong.com/guides/test-social-publishing-pipelines-with-test-api-keys-and-dryrun) · [Retry failed posts](https://app.xingyuzhitong.com/guides/retry-failed-social-posts-reschedule-webhooks-api) · [Pricing](https://app.xingyuzhitong.com/pricing)
