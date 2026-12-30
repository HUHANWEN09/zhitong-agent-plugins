# Schedule YouTube Videos and Shorts Without Opening Studio

If you upload several videos a week, the slow part is filling in the same form each time. This guide shows how to schedule YouTube videos from Content Distributor, which settings you have to choose, and what happens at the scheduled time.

---

## Two choices you have to make

| Setting | Options | Why it's asked |
|---|---|---|
| **Visibility** | Public, unlisted or private | A video meant for everyone shouldn't go out as private, or the other way round |
| **Made for kids** | Yes or no | YouTube requires an answer, and it depends on your video |

If the answer is always the same for your channel, save it once. New videos then start with those choices, and you can still change them on any video.

---

## Everything else is optional

- **Title:** up to 100 characters.
- **Description:** up to 5,000 characters. Chapter times and links go here.
- **Tags:** up to 500 characters for all of them together.
- **Custom cover:** YouTube only accepts one from a [verified channel](https://support.google.com/youtube/answer/72431?hl=en).
- **Category, video language and translated titles.**
- **Notify subscribers:** turn it off when you upload a batch of older videos.
- **Paid promotion:** declare it when someone paid to be in the video.

---

## Is it a Short or a regular video?

YouTube decides, not you. A square or vertical video of [up to three minutes](https://support.google.com/youtube/answer/15424877?hl=en) is treated as a Short. A horizontal one stays a regular video, even if it lasts 20 seconds.

So for a Short, export it vertically and keep it under three minutes. The upload steps are the same.

---

## What happens at the scheduled time

Your file is stored with us when you schedule. At the time you chose, we upload it to YouTube, and YouTube processes it. Two things follow from that:

- **You won't see it in YouTube Studio beforehand.** Check the calendar in Content Distributor instead.
- **It isn't live to the second.** A Short takes little time. A long 4K video can take much longer, so schedule it earlier than you need it.

Your computer doesn't have to be on.

---

## Schedule one through the API

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "How we test a new recipe before it goes on the menu.",
    "accounts": ["My YouTube"],
    "media": { "url": "https://example.com/recipe-test.mp4" },
    "platformOverrides": {
      "youtube": {
        "title": "How a Restaurant Tests a New Recipe",
        "privacyLevel": "public",
        "madeForKids": false,
        "tags": ["restaurant", "recipe testing"]
      }
    },
    "scheduleAt": "2027-02-11T17:00:00-05:00",
    "dryRun": true
  }'
```

This saves a draft and checks it. When everything looks right, call `POST /posts/{postId}/publish` with `scheduledAt` and `"confirm": true`.

---

## Or tell an AI assistant

```text
Here are five videos: [links]
Prepare them for my YouTube channel, one a day from Monday,
at 5 p.m. New York time. Public, not made for kids.
Write a title under 70 characters and a two-sentence description for each.
Show me the list first. Schedule them after I say yes.
```

---

## How many per day

YouTube limits how much any app can upload, so each plan has a daily number for YouTube:

| Free | Pro | Pro Plus | Max | Ultra | Ultra Plus |
|---|---|---|---|---|---|
| 1 | 5 | 15 | 30 | 60 | 100 |

---

## Common mistakes

- **Uploading a video over 15 minutes to an unverified channel.** YouTube [won't take it](https://support.google.com/youtube/answer/71673?hl=en) until you verify.
- **Scheduling for the minute of a live event.** Leave time for processing.
- **Looking for the comments here.** YouTube comments aren't available yet. Read and answer them in Studio.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [One recording, a long video and a short cut](https://app.xingyuzhitong.com/guides/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [Uploading large files](https://app.xingyuzhitong.com/guides/upload-large-videos-multipart-and-reuse-media-id-across-14-platforms) · [Pricing](https://app.xingyuzhitong.com/pricing)
