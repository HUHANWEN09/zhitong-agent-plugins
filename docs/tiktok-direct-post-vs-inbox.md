# TikTok: Publish Directly or Send to Your Inbox?

When you send a video to TikTok from another tool, there are two ways it can arrive. It can be published for you, or it can land in your TikTok inbox for you to finish. The difference decides who writes the caption, who picks the music, and whether scheduling makes sense.

---

## The short answer

- **The video is finished** and you want it out at a set time: publish directly.
- **You want a TikTok sound, effect or sticker:** send it to your inbox.
- **It's a set of photos:** publish directly. The inbox only takes video.

---

## Side by side

| | Direct post | Inbox |
|---|---|---|
| **Who publishes it** | We do, at the time you set | You do, in the TikTok app |
| **Caption and hashtags** | Written here, up to 2,200 characters | Written in TikTok |
| **Visibility, comments, Duet, Stitch** | Chosen here | Chosen in TikTok |
| **TikTok's own sounds and effects** | Not available | Available |
| **Photos** | Up to 35 | Not supported |
| **What "done" means** | The post is on your profile | The video is waiting in your inbox |

Both take MP4 files up to 4 GB. Direct posts can be up to 10 minutes long, or less if TikTok sets a lower limit for your account.

---

## Direct post: what you have to answer

TikTok wants these to be your decision, so we never fill them in for you:

- **Who can view it.** The choices come from your account. A private TikTok account won't offer "Everyone".
- **Comments, Duet and Stitch,** each on or off.
- **Commercial content.** Say whether the video promotes your own brand or someone else's.
- **Music usage confirmation.** TikTok asks for this even if the video has no music.

If your choices rarely change, you can save them for the account. Commercial content is the exception. You answer it for every post.

---

## Inbox: what happens next

1. We hand the video to TikTok.
2. You get a notification in the TikTok app.
3. You open it, add a sound, write the caption, choose who can see it, and post.

The status here says the video was sent to your inbox. It doesn't say published, because we can't see what you do next in the app.

TikTok also allows [five unposted uploads in any 24 hours](https://developers.tiktok.com/docs/en/content-posting-api-reference-upload-video). If you hit that, post or discard the ones that are waiting.

---

## In a request

Choose with `tiktokDelivery`. This one goes to the inbox:

```json
{
  "text": "Behind the scenes",
  "accounts": ["My TikTok"],
  "media": { "url": "https://example.com/clip.mp4" },
  "platformOverrides": { "tiktok": { "tiktokDelivery": "inbox" } },
  "dryRun": true
}
```

And this publishes directly:

```json
{
  "text": "Three ways to fold a fitted sheet",
  "accounts": ["My TikTok"],
  "media": { "url": "https://example.com/clip.mp4" },
  "platformOverrides": {
    "tiktok": {
      "tiktokDelivery": "direct",
      "privacyLevel": "PUBLIC_TO_EVERYONE",
      "allowComment": true,
      "allowDuet": false,
      "allowStitch": false,
      "commercialContent": false,
      "musicUsageConfirmed": true
    }
  },
  "dryRun": true
}
```

---

## Using both

Many people schedule their regular videos directly and send only the trend-based ones to the inbox. With an AI assistant, that's one instruction:

```text
Here are four videos. Schedule 1, 2 and 3 on my TikTok,
one a day at 6 p.m. New York time, visible to everyone, comments on,
Duet and Stitch off, not promotional.
Send video 4 to my TikTok inbox. I'll add a sound myself.
Show me the plan before you do anything.
```

---

## Common mistakes

- **Writing a careful caption for an inbox video.** It isn't passed to TikTok. Keep it in your notes and paste it in the app.
- **Scheduling an inbox video for 6 p.m. and expecting it to be live at 6:01.** It only arrives then. You still have to post it.
- **Leaving a sponsor out of the commercial content setting.** Declare paid partnerships. They can't be set to private.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [YouTube, TikTok and Reels in one post](https://app.xingyuzhitong.com/guides/official-api-youtube-tiktok-drafts-instagram-reels) · [Fixing publishing errors](https://app.xingyuzhitong.com/guides/troubleshoot-social-api-publishing-errors-oauth-youtube-tiktok) · [Pricing](https://app.xingyuzhitong.com/pricing)
