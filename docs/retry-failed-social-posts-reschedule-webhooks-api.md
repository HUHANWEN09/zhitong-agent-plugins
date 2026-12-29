# Retry a Failed Social Post Without Posting Twice

One account out of six failed. If you send the whole post again, five audiences see it twice. Retry only the failed account instead, and let a webhook tell you when something needs attention.

---

## Pick the right action

| Situation | Use | Works when |
|---|---|---|
| One account failed | **Retry** that account | Its status is `failed` |
| The time is wrong | **Reschedule** | Publishing hasn't started |
| It shouldn't go out | **Cancel** | Publishing hasn't started |
| You cancelled by mistake | **Reopen** as a draft | You cancelled the post yourself |
| Nobody knows if it went out | **Look on the platform first** | Always |

---

## Retry one account

First find the failed target. A target is one account within a post, and it has its own ID.

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

curl -s "$API/posts/POST_ID?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"

curl -s -X POST "$API/posts/POST_ID/targets/TARGET_ID/retry?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

Accounts that already published are left alone. Fix the cause first, such as an expired sign-in, or the retry fails the same way. A resend counts toward your plan's quota.

---

## When the result is unknown

If the connection dropped at the wrong moment, the post may already be public. The retry then returns `409` with this code:

```text
MAIN_WEB_DUPLICATE_RISK_CONFIRMATION_REQUIRED
```

Open the account on the platform and look. If the post isn't there, repeat the request with this body:

```json
{ "confirmDuplicateRisk": true }
```

This tells us you accept that it might appear twice. A script should never send it on its own.

---

## Reschedule or cancel

```bash
# Move it
curl -s "$API/posts/POST_ID/reschedule?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scheduledAt":"2027-02-11T14:00:00Z"}'

# Or cancel it
curl -s -X POST "$API/posts/POST_ID/cancel?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

Both return `409` once publishing has started. Reschedule only works on a post that is already scheduled. To give a draft its first time, use the publish endpoint. Cancelling doesn't give back the quota the post used this month, but submitting the same post again in that month doesn't count twice.

---

## Get told instead of asking

On the Max plan and above, workspace owners and admins can add up to three webhooks. Each needs a public HTTPS address.

```bash
curl -s "$API/webhooks?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/content-distributor"}'
```

Save the `secret` in the response. It is shown once.

| Event | Sent when |
|---|---|
| `post.target.published` | One account published successfully |
| `post.target.attention` | One account failed or needs you |
| `post.target.patrol_alert` | A published post was later removed or can't be seen |

Events usually arrive within about a minute. They carry IDs, a link and a result code, but not the text of your post.

---

## Verify the signature

Each request has a header like `X-Content-Distributor-Signature: t=1799676000,v1=...`. Check it against the raw body, before you parse the JSON:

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

- **Answer within five seconds** with any `2xx` status, and do slow work afterwards.
- **Expect repeats.** We retry up to five times over about 15 hours. Store the event `id` and skip the ones you have seen.
- **Keep the address alive.** After a full day of failures and at least 30 of them, the webhook is switched off.

---

## Posts that disappear later

Publishing successfully doesn't mean a post stays up. We look again afterwards, and list anything that was removed or hidden:

```bash
curl -s "$API/alerts?lang=en" -H "Authorization: Bearer $ZHITONG_API_KEY"
```

Marking an alert as handled only clears it from your list. It doesn't change anything on the platform.

---

## Or ask an AI agent

```text
Find posts from the last 3 days with a failed account.
Tell me the cause for each, and retry only those I approve.
If a result is unknown, give me the account link so I can check. Don't confirm duplicate risk for me.
```

**Links:** [What each error means](https://app.xingyuzhitong.com/guides/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok) · [Python and Node.js examples](https://app.xingyuzhitong.com/guides/call-social-publishing-rest-api-from-python-nodejs-n8n) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
