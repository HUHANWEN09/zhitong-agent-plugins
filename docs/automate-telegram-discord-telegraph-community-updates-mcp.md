# Send Product Updates to Telegram, Discord and Telegraph

People who follow your Telegram channel or Discord server have already chosen to hear from you. They are often the first to try a new version and the first to report a bug, yet they tend to get the update last, because posting there is one more manual step.

This guide shows how to send one update to Telegram, Discord and Telegraph, and to public networks such as X and YouTube at the same time.

---

## What each channel can take

| | Good for | Limits to know |
|---|---|---|
| **Telegram** | A quick notice that people read on their phone | 4,096 characters for text; a caption under a photo or video is limited to 1,024; files up to 50 MB |
| **Discord** | The detailed list, and a place to discuss it | 2,000 characters; files up to 10 MiB; Markdown works |
| **Telegraph** | A long article on a clean page with its own link | Text and links only, up to 64 KB; needs a title |

Telegraph is the simple article host made by Telegram. Through Content Distributor it receives plain paragraphs and links. Images, video and Markdown headings are not supported, so write the article with short paragraphs.

---

## Connect the channels once

1. Sign in at [app.xingyuzhitong.com](https://app.xingyuzhitong.com).
2. **Telegram:** add the bot to your channel as an administrator with permission to post.
3. **Discord:** create a webhook in the channel's settings and paste its address. One webhook posts to one channel.
4. **Telegraph:** connect an account and set the author name shown on your pages.
5. Save them as an account group, for example "Community".

The free plan lets you choose two platforms with one account each. Posting to all three needs a paid plan.

---

## Publish the long version first

The order matters if you want to link to the full article:

1. Publish the complete update to Telegraph.
2. Open the published post and copy the page link.
3. Put that link in the short Telegram and Discord versions.

Telegram usually opens Telegraph links in its built-in reader, so people can read without leaving the app.

Check the article carefully before step 1. A Telegraph page can't be deleted through Content Distributor.

---

## Let your AI agent do it

Connect once. Claude Code:

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

OpenAI Codex CLI:

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. Then ask for the article:

```text
Read RELEASE_NOTES.md and write the full update as a Telegraph article.
Use a clear title, short paragraphs, plain text and no Markdown.
Run a dry run and show me the text. Don't publish yet.
```

When it is live, ask for the short versions:

```text
Get the link of the Telegraph page we just published.
Prepare one post for my Telegram, Discord, X and Bluesky accounts:
- Telegram: three lines and the link
- Discord: a Markdown list of the changes and the link
- X and Bluesky: one sentence and the link
Run a dry run and show me each version.
```

---

## Keep the channel worth following

- **Say what changed for the reader** in the first line. The version number can come second.
- **Don't announce everything.** Collect small fixes into one post a week.
- **Stay for the answers.** Discord webhooks can post but can't reply, so someone still has to read the channel.
- **Look at replies, not only views.** Discord webhooks don't provide statistics.

Would you rather trigger this from GitHub? See [how to announce a release automatically](https://app.xingyuzhitong.com/guides/github-actions-release-announcement-social-api).

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
