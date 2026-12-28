# Cross-Post to Bluesky, Threads, Mastodon and X Without Copy and Paste

Bluesky, Threads, Mastodon and X look alike, but the same text rarely works on all four. The limits differ, and so do the habits of the people reading. Here is a simple way to write once, adapt quickly, and send everything together.

---

## The limits that matter

| | Characters | Good to know |
|---|---|---|
| **X** | 280 | A post with a link uses more points than one without |
| **Bluesky** | 300 | A short, plain sentence plus a link works well |
| **Threads** | 500 | Conversational posts fit better than announcements |
| **Mastodon** | 500 | Many servers care about image descriptions and content warnings |

The Mastodon limit is the common default. Some servers allow more.

---

## Write the shortest version first

Start with 280 characters for X. If the idea doesn't fit, it probably contains two ideas. Then expand it:

- **Bluesky:** keep the sentence and drop anything that sounds like an ad.
- **Threads:** add the story behind it, or a question you really want answered.
- **Mastodon:** add context for people who don't know the project, and use a few specific hashtags, because many people find posts through them.

## When the text is long

Content Distributor can split a long text into a connected thread on X, Bluesky and Mastodon, with up to 25 posts and optional numbering. Threads isn't part of that feature, so write a shorter version for it.

You can also attach a first comment on X, Bluesky and Mastodon. It is posted as a reply after the main post succeeds, which is a handy place for a link.

---

## Send all four from an AI agent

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
Here is my update: [paste text]
Prepare one post for my X, Bluesky, Threads and Mastodon accounts.
Write a separate version for each, within its character limit.
On X, put the link in the first comment instead of the post.
Run a dry run and show me the four versions side by side.
```

Each version is stored with its account in the same post, so you schedule and track them together.

---

## Then stay for the replies

Cross-posting saves the copying, not the conversation. On these four networks, replies are where most of the value is. Pick the one or two where people really answer you, and spend the time you saved there.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
