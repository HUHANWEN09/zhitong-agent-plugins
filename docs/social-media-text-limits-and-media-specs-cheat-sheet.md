# Social Media Text Limits and File Sizes: A Cheat Sheet for 15 Platforms

You wrote one caption and exported one video. Which platforms will take them as they are? This page lists the limits that matter when you publish through each platform's official API, which can be lower than what you see in the app.

---

## Text limits

| Platform | Main text | Title |
|---|---|---|
| **YouTube** | 5,000 (description) | 100 |
| **TikTok** | 2,200 for a video, 4,000 for a photo post | 90, photo posts only |
| **Instagram** | 2,200 | None |
| **Facebook Pages** | 63,206 | None |
| **Threads** | 500 | None |
| **X** | 280, or up to 25,000 with X Premium | None |
| **LinkedIn** (personal profile) | 3,000 | None |
| **Pinterest** | 800 (description) | 100 |
| **Bluesky** | 300 | None |
| **Mastodon** | 500 | None |
| **Telegram** | 4,096, or 1,024 with a photo or video | None |
| **Discord** | 2,000 | None |
| **Tumblr** | 4,096 | None |
| **Vimeo** | 5,000 (description) | 128 |
| **Telegraph** | 30,000 | 256 |

---

## Not every character counts as one

- **X** [counts every link as 23 characters](https://docs.x.com/fundamentals/counting-characters), however long it is. Emoji and Chinese, Japanese or Korean characters count as two.
- **Bluesky** counts what a reader sees as one character, so an emoji is one.
- **Hashtags are part of the text.** Ten of them can use up a third of a post on X.

---

## Images and videos

| Platform | Items per post | Largest video we send | Video length |
|---|---|---|---|
| **YouTube** | 1 video | 256 GB | 15 minutes, or 12 hours once [verified](https://support.google.com/youtube/answer/71673?hl=en) |
| **Vimeo** | 1 video | 500 GB | Depends on your Vimeo plan |
| **TikTok** | 1 video or 35 images | 4 GB | Up to 10 minutes |
| **Facebook Pages** | 1 | 1.25 GB | Checked when you publish |
| **Threads** | 10 | 1 GB | Up to 5 minutes |
| **Instagram** | 10, at least 1 required | 300 MB | 3 seconds to 15 minutes |
| **X** | 4 | 100 MB | Depends on your X account |
| **LinkedIn** | 1 | 100 MB | 3 seconds to 30 minutes |
| **Pinterest** | 1, required | 100 MB | 4 seconds to 15 minutes |
| **Bluesky** | 4 | 100 MB | Checked when you publish |
| **Tumblr** | 10 | 100 MB | Checked when you publish |
| **Telegram** | 10 | 50 MB | No separate limit |
| **Mastodon** | 4 | 40 MB, or less if your server says so | Set by your server |
| **Discord** | 10 | 10 MB per file | No separate limit |
| **Telegraph** | Text only | None | None |

Some platforms allow larger files in their own app. The figures above are what we can deliver. Your plan also sets a limit per file: 100 MB on Free, 4 GB on paid plans.

---

## Images have their own limits

- **Instagram:** up to 8 MB, shaped between 4:5 (portrait) and 1.91:1 (landscape).
- **Threads:** up to 8 MB.
- **X:** up to 5 MB.
- **Bluesky:** up to 2 MB.
- **TikTok and Pinterest:** up to 20 MB.

---

## Three ways to handle a caption that is too long

1. **Write a shorter version for that platform.** Everything else keeps the original text. See [how to customize text per platform](https://app.xingyuzhitong.com/guides/customize-titles-captions-hashtags-per-platform-account-overrides).
2. **Split it into a thread.** This works on X, Bluesky and Mastodon.
3. **Put the full text on Telegraph** and link to it from the short post.

---

## Check before you publish

Ask your AI agent, or send `"dryRun": true` through the API:

```text
Check this post against all my connected accounts in Content Distributor.
List every account where the text is too long or the file won't fit, with the limit and how far over I am.
Suggest a shorter version for those accounts only. Don't publish anything.
```

Platforms change these numbers. The dry run uses the limits in force today, so trust it over any table, including this one. We last checked this page in December 2026.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Long and short video versions](https://app.xingyuzhitong.com/guides/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [Upload large videos](https://app.xingyuzhitong.com/guides/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms) · [Pricing](https://app.xingyuzhitong.com/pricing)
