# Schedule Instagram Reels, Carousels and Photos

You can plan a week of Instagram in one sitting: a Reel on Monday, a carousel on Wednesday, a photo on Friday. This guide covers what your account needs, the limits for each format, and the details that usually go wrong.

---

## Before you start

Your Instagram account has to be a **professional account**, either Business or Creator. Personal accounts can't publish through Instagram's API. Switching is free, and you do it in the Instagram app's settings.

You don't need to link a Facebook Page. You sign in with Instagram itself.

---

## The three formats

You don't choose a format. It follows from what you upload.

| You add | It becomes | Limits |
|---|---|---|
| **One video** | A Reel | 3 seconds to 15 minutes, up to 300 MB |
| **One image** | A feed photo | Up to 8 MB, ratio between 4:5 and 1.91:1 |
| **2 to 10 files** | A carousel | Images and videos can be mixed |

Every post needs an image or a video. Captions can be up to 2,200 characters.

Stories, and music from Instagram's own library, aren't available here. Add the sound to your video before you upload it.

---

## Reels: choose the cover

If you don't pick one, Instagram uses a frame from the video, and it's often a blurry one. You have two options:

- **Pick a frame** from the video.
- **Upload an image** as the cover.

Your profile grid shows only the middle of a tall cover, so keep any text away from the top and bottom edges.

---

## Carousels: the first image sets the shape

Instagram [crops the other images to match the first](https://developers.facebook.com/docs/instagram-platform/content-publishing/). If slide one is square and slide two is 4:5, slide two loses its top and bottom. Export the whole set in one size.

The order you see in the post is the order people swipe through.

---

## Schedule a Reel through the API

`coverFrameMs` picks the frame at 1.5 seconds:

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "The whole kitchen, before and after. Which tile would you pick?",
    "accounts": ["My Instagram"],
    "media": { "url": "https://example.com/kitchen.mp4" },
    "hashtags": ["kitchenrenovation", "beforeandafter"],
    "platformOverrides": { "instagram": { "coverFrameMs": 1500 } },
    "scheduleAt": "2027-02-08T18:00:00-05:00",
    "dryRun": true
  }'
```

The request saves a draft and checks it. Publish it with `POST /posts/{postId}/publish`, `scheduledAt` and `"confirm": true`. For a carousel, use `/drafts` with several `mediaIds`.

---

## Plan the week with an AI assistant

```text
I uploaded kitchen.mp4, tiles-1 to tiles-6, and finished.jpg.
Plan three Instagram posts for next week, New York time:
Monday 6 p.m. the video as a Reel, cover from around 1.5 seconds
Wednesday noon the six tile photos as a carousel, in order
Friday 9 a.m. the finished photo
Write a short caption and up to five hashtags for each.
Show me everything before you schedule it.
```

---

## Common mistakes

- **Uploading a phone screenshot.** It's usually taller than 4:5, so Instagram rejects it as a photo. Crop it first.
- **Putting a link in the caption.** Instagram doesn't make it clickable. Point people to the link in your bio.
- **Needing to take a post down from here.** Published Instagram posts have to be deleted in the Instagram app.
- **Posting dozens a day.** Instagram allows an account [50 API posts in 24 hours](https://developers.facebook.com/docs/instagram-platform/content-publishing/). Your plan's own daily number may be lower.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [One carousel on several platforms](https://app.xingyuzhitong.com/guides/publish-multi-image-carousels-instagram-tiktok-threads-x-bluesky) · [Shorts, TikTok and Reels without watermarks](https://app.xingyuzhitong.com/guides/schedule-youtube-shorts-tiktok-instagram-reels-without-watermarks) · [Pricing](https://app.xingyuzhitong.com/pricing)
