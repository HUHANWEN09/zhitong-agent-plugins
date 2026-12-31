# Schedule Social Media Posts from the Command Line or a REST API

If your videos come out of a script, the last step should be a command too. Content Distributor offers three ways to automate publishing. This page explains which one to use and shows a working example of each.

---

## Pick the right one

| | Best for | Plan |
|---|---|---|
| **CLI** (`zhitong.mjs`) | Publishing a video or image file from a shell script or scheduled job | All plans after sign-in |
| **REST API** | Text posts, custom apps, n8n and similar tools | Paid |
| **Hosted MCP** | Working with Claude Code, Codex, Cursor or another AI agent | All plans, including Free |

All three use the same accounts, drafts and schedule as the web workbench.

---

## CLI: one file, no packages to install

You need Node.js. Sign in from your browser on any plan. For servers and scheduled jobs, use an API key from the [developer settings page](https://app.xingyuzhitong.com/settings/developer) instead, which needs a paid plan.

```bash
curl -O https://app.xingyuzhitong.com/agent/zhitong.mjs
node zhitong.mjs login       # or: export ZHITONG_API_KEY="your key"

node zhitong.mjs doctor      # check access and connection
node zhitong.mjs accounts    # list connected accounts
```

Check first, then schedule:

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

- `--accounts` takes account names or IDs, separated by commas. `--group` targets a saved account group.
- `--url` replaces `--file` when the video is already online at a direct HTTPS link.
- `--overrides settings.json` sets different text or options for each account.
- `--json` prints output that a script can read.
- `node zhitong.mjs status POST_ID --wait` waits for the result on each platform.

The CLI always needs a file or a link to one. For a text-only post, use the REST API.

---

## REST API: create, check, publish

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

# 1. Create a draft
curl -s "$API/drafts?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: release-2-0-announcement" \
  -d '{"contentText":"Version 2 is out.","platformTargets":["ACCOUNT_ID"]}'

# 2. Check it, using the postId from step 1
curl -s "$API/posts/POST_ID/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dryRun":true}'

# 3. Publish at a set time
curl -s "$API/posts/POST_ID/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scheduledAt":"2027-01-15T15:00:00Z"}'
```

Get account IDs from `GET /accounts`. The full reference is the [OpenAPI file](https://app.xingyuzhitong.com/openapi.json).

---

## Before you automate

- Keep the key in a secret store or environment variable, never in the repository.
- Build with a test key (`cdk_test_`). Its publish calls only run checks.
- Requests are limited per day by plan and per minute. If you get a 429, wait for the time in `Retry-After`.
- Scheduled posts run on our servers, so the machine that created them can be off.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
