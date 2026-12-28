# How to Publish a Long Video and a Short Cut to YouTube, Vimeo, TikTok and Instagram

One recording often gives you two videos: the full horizontal version and a short vertical cut. They belong on different platforms, need different titles, and usually go out on different days. The simplest way to handle that is two posts, one per video.

This guide shows where each version fits, which limits to check before you export, and how to have an AI agent prepare both.

---

## Which version goes where

| Version | Good places for it | Check first |
|---|---|---|
| **Long, horizontal (16:9)** | YouTube, Vimeo, Facebook Pages, LinkedIn | Length and file size |
| **Short, vertical (9:16)** | YouTube Shorts, TikTok, Instagram, Threads, Facebook Pages, Pinterest | The first seconds, and the caption |

A few rules decide more than the shape does:

- **YouTube picks Shorts for you.** A square or vertical video of [up to three minutes](https://support.google.com/youtube/answer/15424877?hl=en) becomes a Short. A 16:9 video stays a regular one, however brief. There is no separate "Shorts" setting to choose.
- **YouTube channels need verification for long videos.** Without it, uploads stop at [15 minutes](https://support.google.com/youtube/answer/71673?hl=en).
- **Facebook shows Page videos as Reels,** including horizontal ones. The picture keeps its shape and full length.
- **Instagram publishes a single video as a Reel,** so the vertical cut is the natural choice there.

---

## Limits that affect the export

| Platform | Largest file we send | Longest video |
|---|---|---|
| YouTube | 256 GB | 15 minutes, or 12 hours once verified |
| Vimeo | 500 GB | Depends on your Vimeo plan |
| Facebook Pages | 1.25 GB | Checked when you publish |
| TikTok | 4 GB | 10 minutes, or less if your account's own limit is lower |
| Instagram | 300 MB | 15 minutes |
| Threads | 1 GB | 5 minutes |
| Pinterest | 100 MB | 15 minutes, and at least 4 seconds |
| LinkedIn | 100 MB | 30 minutes |

Your plan sets a limit too: 100 MB per file on Free, 4 GB on paid plans. In practice, a long video for LinkedIn needs a smaller export, while the same file goes to YouTube and Vimeo untouched.

---

## Step by step

1. **Export both versions** as MP4 with H.264 video and AAC audio.
2. **Upload each one once** in the [workbench](https://app.xingyuzhitong.com).
3. **Create a post for the long version.** Give YouTube a searchable title, and put a summary and chapter times in the description.
4. **Create a second post for the short cut.** Open the caption with the point of the clip, and keep it brief.
5. **Fill in the settings per account.** YouTube asks about visibility and whether the video is made for kids. TikTok asks who can view it and whether it promotes anything.
6. **Run the check, then schedule.** Many people publish the long version first, so the short one can point to something that is already live.

---

## Let an AI agent prepare both

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

In Claude Desktop, add the same address as a custom connector. Sign in when the browser opens, then ask:

```text
I have two videos:
Long: https://example.com/demo-16x9.mp4
Short: https://example.com/demo-9x16.mp4

Create two drafts in Content Distributor.
Draft 1: the long one for YouTube and Vimeo, with a full description.
Draft 2: the short one for YouTube, TikTok and Instagram, with a short caption for each.
Run a dry run on both and list anything missing. Ask me about privacy, "made for kids" and commercial content instead of guessing.
Don't schedule or publish until I say so.
```

The dry run doesn't publish anything. It tells you, account by account, whether the post is ready, needs a setting, or can't go out with that file.

If your videos come out of a script, the [command-line tool](https://app.xingyuzhitong.com/guides/single-file-cli-rest-api-social-scheduling) can do the same on paid plans.

---

## Common mistakes

- **Sending the vertical cut to YouTube and expecting a regular video.** At three minutes or less, it will be a Short.
- **Putting the long file on every platform.** Threads stops at five minutes and TikTok at ten.
- **Using one title for both.** The long version is found through search, the short one is met in a feed.

**Links:** [Publish one video everywhere](https://app.xingyuzhitong.com/guides/publish-one-video-to-youtube-tiktok-instagram-15-platforms) · [Supported platforms](https://app.xingyuzhitong.com/product) · [Pricing](https://app.xingyuzhitong.com/pricing)
