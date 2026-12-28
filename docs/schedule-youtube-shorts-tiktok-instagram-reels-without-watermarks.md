# Post to YouTube Shorts, TikTok and Instagram Reels Without Watermarks

If you download your own video from TikTok and upload it to Reels or Shorts, it carries TikTok's watermark, and the quality drops with every re-encode. The fix is simple: keep the original export and send that same file to all three.

---

## Work from the original

1. **Edit outside the apps,** or export before you post. Tools such as CapCut or DaVinci Resolve let you save a clean file. Check the export settings, since some free versions add their own logo.
2. **Export vertical 9:16,** 1080 × 1920, as MP4 with H.264 video and AAC audio.
3. **Keep text away from the edges.** All three apps cover the bottom and the right side with buttons and captions.
4. **Save the master file.** You will want it again for a new caption or another platform.

---

## Settings that differ

| | YouTube Shorts | TikTok | Instagram Reels |
|---|---|---|---|
| **Text** | Title up to 100 characters, plus a description | One caption | One caption |
| **You must choose** | Visibility, and whether it is made for kids | Who can view it, plus commercial disclosure if it promotes something | Nothing extra |
| **Cover** | Custom image, if your channel is allowed to use one | A frame from the video | An image or a frame |
| **Account** | Any channel | Any account you authorize | Professional account |

---

## About music

Music you add inside TikTok or Instagram is licensed for use in that app. It isn't part of your exported file, and it doesn't carry over to other platforms. You have two clean options:

- Put music you have the rights to in the original file.
- Leave the TikTok version without music, send it to your TikTok inbox, and add a sound in the app before posting.

---

## Schedule all three together

In [Content Distributor](https://app.xingyuzhitong.com), upload the file once, choose the three accounts, adjust each caption and set the time. Posts go out through the platforms' official interfaces, and we don't add a watermark.

Or ask an AI agent:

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
Use my clean export: https://example.com/master.mp4
Schedule it for Friday 6:00 PM London time.
- YouTube: title "3 knots every beginner needs", public, not made for kids
- TikTok: send it to my inbox so I can add a sound
- Instagram: short caption, 3 hashtags
Run a dry run first and show me the results.
```

---

## Before you press schedule

- Is this the original export, not a download from another app?
- Do you have the rights to the music and footage?
- If it promotes your product or a sponsor, is the disclosure turned on?
- Does each caption make sense without "link in bio" where there is no bio link?

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
