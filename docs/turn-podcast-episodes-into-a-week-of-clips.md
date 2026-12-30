# Turn One Podcast Episode into a Week of Clips

A one-hour episode usually has five or six moments that work on their own. Cutting them is half the job. The other half is getting each clip onto several platforms, on different days, with the right text. This guide covers that second half.

---

## What you need first

- The full episode as a **video file**, if you also publish it on YouTube.
- **Five vertical clips**, 30 to 60 seconds each, with captions burned in.

Content Distributor doesn't cut clips or write subtitles into the video. Use your editor for that, then come back here. If your show is audio only, make each clip a video first, for example with a waveform or a still image.

---

## Where each piece goes

| Piece | Platforms | What the text should do |
|---|---|---|
| **Full episode** | YouTube | A searchable title, a summary and chapter times |
| **Clips** | YouTube Shorts, TikTok, Instagram Reels | One line that makes sense without the episode |
| **The best quote** | X, Threads, Bluesky, LinkedIn | The quote, who said it, and the link |

Publish the full episode first, so the clips have something to point to.

---

## Set your times once: the publishing queue

Choosing a date and time for 15 posts is tedious. Give each account fixed weekly times instead, for example:

- **TikTok:** Monday to Friday, 6 p.m.
- **Instagram:** Monday, Wednesday and Friday, noon
- **YouTube:** Tuesday and Thursday, 5 p.m.

After that, you add a clip to the queue, and each account puts it in its own next free slot. The same clip can go out on Monday on TikTok and on Tuesday on YouTube.

An account can have up to 42 slots a week. On the Free plan, five posts can be waiting at any time. Paid plans have no such limit.

---

## Add a clip to the queue

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "She turned down the biggest order of her career. Here is why.",
    "accounts": ["Show YouTube", "Show Instagram"],
    "media": { "url": "https://example.com/clips/ep42-clip1.mp4" },
    "platformOverrides": {
      "youtube": {
        "title": "Why She Turned Down Her Biggest Order",
        "privacyLevel": "public",
        "madeForKids": false
      }
    },
    "queue": true,
    "dryRun": true
  }'
```

Use either `queue` or a scheduled time, not both. When the draft looks right, publish it with `POST /posts/{postId}/publish` and `"confirm": true`. That puts it in the queue.

---

## Do the whole week in one conversation

```text
Episode 42 is out: [YouTube link]
Here are five clips: [links]
Here is the transcript: [paste]

For each clip, write a one-line hook taken from what is said in it.
Don't invent quotes. Give YouTube its own title.
Pick a clear cover frame with a face in it.
Add all five to the queue for YouTube, TikTok and Instagram.
Show me the plan with dates first.
```

Paste the transcript. Without it, the assistant can only guess what was said.

---

## After the week

Look at which clip held up best and on which platform. If the same kind of moment wins twice, look for more of those in the next episode.

---

## Common mistakes

- **Starting a clip with "So, as I was saying".** Start at the sentence people would repeat.
- **Posting all five on release day.** They compete with each other. Spread them out.
- **Putting the episode link in an Instagram or TikTok caption.** It isn't clickable there. Say the show's name and use the link in your profile.
- **Forgetting the guest.** Send them the clips. They may want to share them.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [A long video and a short cut](https://app.xingyuzhitong.com/guides/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [Schedule YouTube videos and Shorts](https://app.xingyuzhitong.com/guides/schedule-youtube-videos-and-shorts) · [Pricing](https://app.xingyuzhitong.com/pricing)
