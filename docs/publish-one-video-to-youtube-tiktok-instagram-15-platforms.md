# How to Publish One Video to YouTube, TikTok, Instagram and Other Platforms

Uploading the same video by hand to eight places means eight uploads, eight forms and eight chances to miss a setting. You can upload it once and send it to every connected account. A little preparation still matters, because each platform accepts different files.

---

## Where a video can go

Content Distributor connects 15 platforms. Fourteen of them can receive a video: YouTube, TikTok, Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram and Discord. The fifteenth, Telegraph, publishes text articles only.

You don't need all of them. Three or four where your audience already spends time will do more than fourteen you never look at.

---

## Start with the right file

An MP4 with H.264 video and AAC audio is the safest choice. Then watch the size, because this is where most cross-posting fails:

| Largest file we send | Platforms |
|---|---|
| 1 GB or more | YouTube, TikTok, Vimeo, Facebook Pages, Threads |
| 300 MB | Instagram |
| 100 MB | X, LinkedIn, Pinterest, Bluesky, Tumblr |
| 50 MB | Telegram |
| 40 MB | Mastodon |
| 10 MB | Discord |

Your plan also has a limit: 100 MB per file on Free and 4 GB on paid plans. Platforms have rules for length and shape as well, and the dry run reports problems for each account.

If a video is too large for some channels, export a smaller copy and create a second post for those accounts.

---

## Step by step

1. **Upload once** in the [workbench](https://app.xingyuzhitong.com), or give your AI agent a direct link to the file.
2. **Choose the accounts,** or a saved group.
3. **Write the main caption,** then adjust it where needed: a searchable title for YouTube, a short hook for TikTok and Instagram, under 280 characters for X.
4. **Complete the required settings.** YouTube asks about visibility and whether the video is made for kids. TikTok asks who can view it and whether it promotes anything.
5. **Check, then publish or schedule.**
6. **Read the result for each platform.** If one fails, retry only that one.

---

## Do it from an AI agent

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
Use https://example.com/video.mp4
Prepare one post for my YouTube, TikTok, Instagram and X accounts, with a caption that suits each.
Run a dry run and tell me which accounts can't take this file, and why.
```

---

## Does cross-posting hurt reach?

Nobody outside the platforms can promise either way, so be careful with anyone who does. What you can control is quality: export without another app's watermark, write a caption that fits the place, and don't post the same thing repeatedly to one account.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
