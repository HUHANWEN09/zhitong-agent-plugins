# Publish One Video to YouTube, TikTok and Instagram Reels Through Official APIs

One vertical video usually goes to three places: YouTube Shorts, TikTok and Instagram Reels. Each has its own upload process and its own required settings. This guide shows how to prepare all three in one post, and how to use TikTok's inbox when you want to finish the video in the app.

---

## What each platform asks for

| | You need to decide | Worth knowing |
|---|---|---|
| **YouTube** | Title, visibility, and whether the video is made for kids | Title up to 100 characters. Tags, category and a custom cover are optional |
| **TikTok** | Who can view it, whether to allow comments, duets and stitches, and any commercial disclosure | Publish directly, or send to your TikTok inbox |
| **Instagram Reels** | Caption and cover | Needs a professional account (business or creator) |

---

## TikTok: publish directly or finish in the app

**Direct post.** You set the caption, visibility and disclosure in Content Distributor, and TikTok publishes the video.

**Inbox upload.** The video goes to your TikTok inbox. You open the notification in the TikTok app, add music, text or effects, and post it yourself. This works for videos only. Write the caption and choose the settings in TikTok, because that is where the post is completed.

Choose the inbox when the video needs TikTok's own music or editing tools. Choose direct post when it is already finished.

---

## Prepare all three with an AI agent

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. There is no API key to copy, and MCP works on every plan, including Free.

Then ask:

```text
Use https://example.com/clip.mp4
Prepare one post for my YouTube, TikTok and Instagram accounts.
- YouTube: title "Fix a leaking tap in 40 seconds", public, not made for kids
- TikTok: send it to my inbox
- Instagram: short caption, 3 hashtags
Run a dry run and show me the results.
```

The video is uploaded once. The per-platform settings travel with the same post.

---

## With the CLI (paid plans)

```bash
node zhitong.mjs publish \
  --file ./clip.mp4 \
  --text "Fix a leaking tap in 40 seconds" \
  --accounts "My YouTube,My TikTok,My Instagram" \
  --overrides overrides.json \
  --dry-run
```

`overrides.json` holds the settings for each account, keyed by account ID:

```json
{
  "YOUTUBE_ACCOUNT_ID": {
    "title": "Fix a leaking tap in 40 seconds",
    "privacyLevel": "public",
    "madeForKids": false
  },
  "TIKTOK_ACCOUNT_ID": {
    "tiktokDelivery": "inbox"
  }
}
```

Run `node zhitong.mjs accounts` to see the IDs.

---

## After publishing

YouTube may still be processing when a post shows as published, so higher resolutions can appear a little later. TikTok reviews videos before they become visible to everyone. Open the post in the workbench, or ask your agent for its status, to see each platform separately.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
