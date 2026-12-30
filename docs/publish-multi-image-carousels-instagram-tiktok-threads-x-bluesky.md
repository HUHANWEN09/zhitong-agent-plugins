# How to Post One Carousel to Instagram, TikTok, Threads, X and Bluesky

You've designed a ten-slide carousel for Instagram and want it everywhere. X and Bluesky stop at four images. Facebook, LinkedIn and Pinterest take one per post here. So the work is mostly deciding which slides go where.

---

## How many images each platform takes

These are the numbers for a single post in Content Distributor:

| Platform | Images per post | Largest image | Can mix images and video |
|---|---|---|---|
| **TikTok** (photo post) | 35 | 20 MB | No |
| **Instagram** | 10 | 8 MB | Yes |
| **Threads** | 10 | 8 MB | Yes |
| **Telegram** | 10 | See the check | Yes |
| **Discord** | 10 | 10 MB per file | Yes |
| **Tumblr** | 10 | See the check | Yes |
| **X** | 4 | 5 MB | No |
| **Bluesky** | 4 | 2 MB | No |
| **Mastodon** | 4 | Set by your server | No |
| **Facebook Pages, LinkedIn, Pinterest** | 1 | See the check | No |

YouTube, Vimeo and Dailymotion only take video, and Telegraph posts here are text only.

---

## Plan it as three posts

A post has one set of media for all its accounts, so split by how many slides you need:

1. **The full set:** Instagram, TikTok, Threads, Telegram, Discord, Tumblr.
2. **The best four:** X, Bluesky, Mastodon.
3. **The cover alone:** Facebook, LinkedIn, Pinterest.

You upload each image once and reuse it in all three. If you send ten images to X anyway, the check says X accepts at most four. It doesn't quietly drop the other six.

---

## Get the slides right

- **Start with the strongest slide.** It's the one people see in the feed.
- **Use one shape for the whole set.** Instagram [crops every slide to match the first one](https://developers.facebook.com/docs/instagram-platform/content-publishing/). Single images need a ratio between 4:5 and 1.91:1.
- **Export JPEG.** It works on every platform in the table, and it keeps you under Bluesky's 2 MB more easily than PNG.
- **Make the four-image version stand alone.** "Swipe for step 7" makes no sense on X.

On TikTok, you can choose which image is the cover, add a title of up to 90 characters, and write up to 4,000 characters of text. TikTok also adds recommended music to photo posts unless you turn that off.

---

## Through the API

Order matters. The images appear in the order of `mediaIds`:

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/drafts?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contentText": "Seven mistakes we made in our first year of exporting.",
    "mediaIds": ["SLIDE_1", "SLIDE_2", "SLIDE_3", "SLIDE_4", "SLIDE_5"],
    "platformTargets": ["INSTAGRAM_ID", "THREADS_ID", "TIKTOK_ID"],
    "platformOverrides": {
      "tiktok": {
        "title": "7 exporting mistakes",
        "photoCoverIndex": 0,
        "autoAddMusic": false
      }
    }
  }'
```

`photoCoverIndex` starts at 0, so 0 is the first image. For several images, use `/drafts`. The shorter `/publish` request takes one file.

---

## Or ask an AI agent

```text
I uploaded slide-1 to slide-8 to Content Distributor.
Make three drafts:
- all eight, in order, for Instagram, TikTok and Threads
- slides 1, 3, 5 and 8 for X and Bluesky
- slide 1 only for LinkedIn and Pinterest
Write a caption that fits each version. Check all three and don't publish.
```

---

## Common mistakes

- **Mixing a video into a TikTok photo post.** TikTok takes either one video or a set of photos.
- **Filling 35 slides because you can.** Instagram and Threads posts here take ten, so a longer set has to be cut down for them.
- **Forgetting that Instagram always needs media.** A text-only post can't go there.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Text limits for 15 platforms](https://app.xingyuzhitong.com/guides/social-media-text-limits-and-media-specs-cheat-sheet) · [Different text for each platform](https://app.xingyuzhitong.com/guides/customize-titles-captions-hashtags-per-platform-account-overrides) · [Pricing](https://app.xingyuzhitong.com/pricing)
