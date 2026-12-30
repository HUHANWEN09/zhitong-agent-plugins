# Share a Product Update on LinkedIn, YouTube, Pinterest, Telegram and Discord

A product update has several audiences. Customers may see it on LinkedIn, people researching a problem find the video on YouTube, and your community reads it in Telegram or Discord. One announcement can serve all of them, as long as each version answers what that audience wants to know.

---

## One update, five versions

| Channel | What people want | What to prepare |
|---|---|---|
| **LinkedIn** | Why it matters for their work | 2–3 short paragraphs and an image or video |
| **YouTube** | To see it working | A demo with a searchable title and a full description |
| **Pinterest** | An idea to save for later | A vertical image or video, a descriptive title and a destination link |
| **Telegram** | The news, quickly | A few lines and a link |
| **Discord** | Details, and a place to ask | The complete list of changes |

---

## Know the differences before you schedule

- **LinkedIn:** posting to a personal profile works. Company pages are still waiting for LinkedIn's review and aren't generally available yet.
- **YouTube:** you choose the visibility and whether the video is made for kids.
- **Pinterest:** the destination link is a separate field. Don't bury it in the description.
- **Telegram:** add the bot to your channel as an administrator. Files can be up to 50 MB.
- **Discord:** posting goes through a channel webhook. Text can be up to 2,000 characters and each file up to 10 MiB. For a longer demo, post the YouTube link instead.

---

## Set it up once

Connect the accounts in [Content Distributor](https://app.xingyuzhitong.com), then save them as a group named "Product updates". Next time you choose the group instead of five accounts.

To let an AI agent do the preparation, connect it over MCP:

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. There is no API key to copy, and MCP works on every plan, including Free.

```text
Read this changelog: [paste or link]
Prepare one post for the account group "Product updates".
- LinkedIn: explain the customer problem this solves
- YouTube: use https://example.com/demo.mp4, with a searchable title and full description
- Pinterest: use a title people would search for, and link to https://example.com/new
- Telegram: 3 lines and the link
- Discord: every change as a list, plus the YouTube link if the video is over 10 MiB
Run a dry run first and list anything that is missing.
```

---

## A schedule that works

You don't have to publish everywhere in the same minute. One option is to put the video on YouTube first, then share its link with Telegram and Discord once it is live, and post on LinkedIn during your audience's working hours. Create separate posts when channels need different times.

A few days later, open the analytics page to compare results. Discord has no statistics through its webhook, so judge that channel by the replies.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
