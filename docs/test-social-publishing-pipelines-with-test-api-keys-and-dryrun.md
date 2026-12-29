# Test a Social Publishing Script Without Posting Anything

The worst way to find a bug in a publishing script is to see "test 123" on your company page. Use a test key while you build, a dry run before every real post, and handle a few errors properly. Nothing goes public until you decide it should.

---

## Test key or dry run?

| | Test key | Dry run with a live key |
|---|---|---|
| **Key starts with** | `cdk_test_` | `cdk_live_` |
| **Can it publish?** | Never | Only if you remove `dryRun` |
| **Best for** | Development and automated tests | The last check before a real post |

Create both in [developer settings](https://app.xingyuzhitong.com/settings/developer). The REST API needs a paid plan.

---

## What a test key can do

- Read your real accounts and posts
- Upload media and create drafts
- Run every publishing check, even if the request asks to publish

It can't change existing drafts, reply to comments or cancel posts. Those requests return `403`. Drafts and files it creates are real, so you'll see them in your workspace. Name them clearly and delete them when you're finished.

---

## Run a check

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "[TEST] Nightly build check",
    "accounts": ["My LinkedIn", "My TikTok"],
    "media": {"url": "https://example.com/sample.mp4"},
    "dryRun": true
  }'
```

Then look at the status of each account in `targets`:

| Status | Meaning | Who acts |
|---|---|---|
| `validated` | Passed every check | Nobody |
| `needs_settings` | TikTok or YouTube choices are missing | Your script, using answers from the user |
| `needs_confirmation` | The user has to approve this on the web | The user, through the link provided |
| `blocked` | It can't be published like this | See `reason` and `handledBy` |

When one account isn't ready, the ones that passed show as `ready`. Your script should continue only when all of them are `validated`.

---

## Use it in an automated test

```bash
#!/usr/bin/env bash
set -euo pipefail

RESULT=$(curl -sS --fail-with-body \
  "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_TEST_KEY" \
  -H "Content-Type: application/json" \
  -d @post.json)

echo "$RESULT" | jq -e '.targets | length > 0 and all(.status == "validated")' > /dev/null \
  || { echo "$RESULT" | jq '.targets'; exit 1; }
```

Store the test key as a secret in your build system. Even if someone removes `dryRun` from `post.json`, a test key still can't publish.

---

## Limits to plan for

Requests per day are counted for each account owner, and reset at midnight UTC. AI agents and the REST API share them.

| Plan | Requests per day |
|---|---|
| **Pro** | 1,000 |
| **Pro Plus** | 5,000 |
| **Max** | 20,000 |
| **Ultra** | 50,000 |
| **Ultra Plus** | 100,000 |

During your first seven days after signing up, you get half of that. Changes, such as creating drafts, are limited to 60 per minute.

Useful response headers:

- `X-RateLimit-Remaining-Day` shows how many requests are left today.
- `Retry-After` comes with a `429` and says how many seconds to wait.
- `X-Request-Id` identifies the request. Include it when you contact support.

---

## Retry only what is safe

| Response | What to do |
|---|---|
| `429` | Wait for `Retry-After`, then try again |
| `400`, `402`, `403` | Fix the request, the plan or the key. Retrying won't help |
| `409` | Read the code. Something has changed, or needs a decision |
| `5xx` or a timeout | Read the post first, then decide |

Send an `Idempotency-Key` header of 16 to 128 letters, digits, hyphens or underscores when you create a draft. If the network fails and you send the same request with the same key, you get the same draft back instead of a second one.

---

## Going live

1. Replace the test key with a live key, and keep the dry run.
2. Make the first real post to one account you can clean up easily.
3. Read the result, and open the post on the platform.
4. Then add the other accounts.

A passed check means the post is ready to send. The platform still has the final say, so always read the result afterwards.

**Links:** [Developer docs](https://app.xingyuzhitong.com/developers) · [Python and Node.js examples](https://app.xingyuzhitong.com/guides/call-social-publishing-rest-api-from-python-nodejs-n8n) · [What each error means](https://app.xingyuzhitong.com/guides/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok) · [Pricing](https://app.xingyuzhitong.com/pricing)
