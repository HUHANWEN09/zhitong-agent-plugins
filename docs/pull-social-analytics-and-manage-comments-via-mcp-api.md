# Get Social Analytics and Answer Comments with an AI Agent or API

Checking numbers and comments on six platforms means six apps, every day. You can have an AI agent collect them in one go, draft the replies, and send only the ones you approve.

This guide covers what you can read, what you can reply to, and where the platforms draw the line.

---

## What you can read

| You want | Tool for AI agents | REST endpoint |
|---|---|---|
| All accounts at a glance | `get_analytics_summary` | `GET /analytics/summary` |
| One account in detail | `get_account_insights` | `GET /accounts/{accountId}/insights` |
| How each post is doing | `get_content_performance` | `GET /analytics/content` |
| One post, live | `get_post_metrics` | `GET /posts/{postId}/metrics` |
| How many posts went out or failed | `get_publishing_stats` | `GET /publishing-stats` |

You can ask for 1 to 90 days. Through an AI agent or the API, more than 7 days needs Pro Plus or above.

---

## Read the numbers correctly

- **Missing isn't zero.** If a platform doesn't share a number, the answer says so. Ask your agent to write "not available" instead of 0.
- **Views aren't the same everywhere.** Each platform decides what counts as a view. Compare a post with others on the same platform.
- **X works differently.** Account analytics don't cover it, but you can read the numbers for a single post.
- **Telegram** doesn't offer post metrics.
- **Facebook Page earnings are estimates.** Your payout can differ.

---

## Ask for a weekly report

```text
Give me a report on my accounts in Content Distributor for the last 7 days.
For each account: posts published, views and engagement, and the best post with its link.
Compare posts only within the same platform.
Where a number is missing, write "not available". Finish with three things to try next week.
```

---

## What you can do with comments

Comments need a paid plan.

| Platform | Read | Reply | Hide |
|---|---|---|---|
| **Facebook Pages** | Yes | Yes | When Facebook allows it |
| **Instagram** | Yes | Yes | Yes |
| **Threads** | Yes | Yes | Yes |
| **TikTok** | Yes, one video at a time | Yes | Yes |
| **Bluesky, Mastodon** | Yes | Under your own posts | No |
| **Tumblr** | Yes | No | No |
| **YouTube** | No, use YouTube Studio | No | No |

- **TikTok comments need their own approval.** Connect them once in the workbench before you use them. You can also like comments there, and delete ones you wrote.
- **You can't delete other people's comments.** Hide them where the platform supports it.
- **You can add a comment of your own** under your posts on X, Bluesky, Mastodon and TikTok, for example to add a link or a correction.

---

## Reply safely

```text
Show me new comments from the last two days in Content Distributor.
Skip spam and plain emoji. Draft a reply to every real question, in the commenter's language.
List them as: comment, my reply, link.
Send only the ones I approve, exactly as written.
```

Replies are public the moment they are sent. If you gave the exact words, the agent sends them unchanged. If the agent wrote them, read them first.

---

## Direct messages

You can read and answer messages sent to a Facebook Page. Mastodon messages are read-only. Threads doesn't offer messages to other apps. For Instagram, we are waiting for Meta to approve message access, so use the Instagram app for now.

Messages and comments are read live from the platform. We don't keep a copy.

---

## Common mistakes

- **Judging a post after an hour.** Some platforms take a day or more to report.
- **Asking for 90 days on Pro.** The agent will get an upgrade notice. Ask for 7 days, or open the analytics page in the workbench.
- **Letting an agent reply on its own.** One wrong public answer costs more than the minute it saves.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Connect Claude Code](https://app.xingyuzhitong.com/guides/claude-code-mcp-social-publishing) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
