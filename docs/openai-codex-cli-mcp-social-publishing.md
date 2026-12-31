# How to Publish Social Media Posts from OpenAI Codex CLI

OpenAI's Codex CLI supports remote MCP servers, so it can do more than write your launch post. With [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) connected, it can list your social accounts, prepare a version for each platform, run a check and schedule the result.

---

## 1. Add the server

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. If it doesn't open, run:

```bash
codex mcp login content-distributor
```

You can also add our plugin marketplace and install `content-distributor` from it. The plugin includes usage instructions for the agent:

```bash
codex plugin marketplace add HUHANWEN09/zhitong-agent-plugins
```

## 2. Connect at least one account

Accounts are connected in the [web workbench](https://app.xingyuzhitong.com), because each platform needs your permission on its own page. If you ask Codex to post somewhere that isn't connected yet, it can give you the link.

The Free plan is enough for a trial: two platforms with one account each, 10 deliveries a month and 2 a day.

## 3. Try a small task

```text
List my connected accounts in Content Distributor.
For each one, tell me what it can publish and whether anything needs fixing.
```

## 4. Write the post from your project

Codex can already read your repository, so point it at the source:

```text
Read README.md and the last 10 commits.
Draft a short update about what changed for users this week.
- LinkedIn: a short story, no hashtags in the text
- X: one sentence plus the link
- Bluesky: the same point in a more casual tone
Create it as one draft with separate text for each account.
Run a dry run and show me everything before publishing.
```

## 5. Approve it

Reply with "publish it" or "schedule it for tomorrow at 9:00 AM Berlin time". Always name the time zone. The post runs on our servers, so Codex doesn't have to stay open.

---

## Which tools it uses

| Tool | What it does |
|---|---|
| `list_accounts` | Shows connected accounts and their state |
| `import_media_from_url` | Adds an image or video from a direct HTTPS link |
| `create_draft` | Saves one post for several accounts |
| `publish_post` | Checks (`dryRun`), publishes or schedules |
| `get_post` | Reports the status on each platform |
| `cancel_post` | Cancels a scheduled post |

---

## If something doesn't work

- **The tools don't appear.** Run `codex mcp list` and check that `content-distributor` is there, then restart Codex.
- **An account shows as expired.** Reconnect it in the workbench. Scheduled posts for other accounts are not affected.
- **You want to run this without an agent.** Use the [CLI or REST API](https://app.xingyuzhitong.com/developers). The CLI works on every plan after you sign in. The REST API needs a paid plan.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
