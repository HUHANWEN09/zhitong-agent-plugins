# How to Let AI Agents Publish Social Posts Safely with a Dry Run

Letting an AI agent write a post is low risk. Letting it press Publish is different: the wrong account, an unfinished caption or a missing disclosure becomes public right away. The fix is not to keep the agent out. It is to separate preparing, checking and publishing, and to decide where you want to be asked.

Here is how that works with [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) over MCP.

---

## Three separate steps

1. **Draft.** `create_draft` saves the text, media, target accounts and per-account settings. Nothing is public. You can open the draft in the web workbench and edit it.
2. **Check.** `publish_post` with `dryRun: true` looks at every target account and reports the result. The draft stays as it was.
3. **Publish or schedule.** The same call without `dryRun` sends it, or schedules it if you give a time.

## What the check tells you

| Status | What to do |
|---|---|
| `ready` | Nothing |
| `needs_settings` | Fill in what is missing, such as YouTube audience or TikTok visibility |
| `needs_confirmation` | Make the decision it asks for |
| `blocked` | Read the reason: an expired connection, an oversized file, a plan limit |

It also catches one easy mistake. If the text reads like a promotion but no commercial disclosure is set for TikTok, publishing stops and the agent asks you about it.

A dry run can't predict everything. A platform may still reject a post after submission, for example because of its content rules, so check the final status as well.

---

## Decide when the agent should ask

This part is easy to miss: **if you tell the agent to publish something, that counts as your approval.** It won't ask a second time. To review first, say so in the prompt:

```text
Prepare this post for LinkedIn and X.
Run a dry run and show me the account names, final text and scheduled time.
Wait for me to say "publish".
```

If you always want this, put it in the instructions your agent reads every time, such as `CLAUDE.md` or `AGENTS.md`:

```text
Never publish or schedule social posts without showing me the dry run first.
```

---

## More ways to limit mistakes

- **Use a test key while building.** With the REST API on paid plans, a key that starts with `cdk_test_` can create drafts, but its publish calls only run checks.
- **Reuse the same idempotency key on retries.** If a request times out, sending it again with the same key returns the same draft instead of a duplicate.
- **Look before you retry.** If a result is unclear, ask for the post's status first. The platform may have already accepted it.
- **Schedule a little ahead.** A post set for one hour from now can still be cancelled.

---

## Connect your agent

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. There is no API key to copy, and MCP works on every plan, including Free.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
