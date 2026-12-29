# One Post, Different Text for YouTube, TikTok, X and LinkedIn

The same caption rarely works everywhere. YouTube needs a title people search for, X has room for two sentences, and LinkedIn readers expect some context. You don't need four separate posts for that. Write the main text once, then change only what differs.

---

## Three levels, and the most specific one wins

1. **Main text:** used everywhere by default.
2. **Per platform:** replaces the main text on all your accounts there.
3. **Per account:** replaces everything else for that one account.

In the [workbench](https://app.xingyuzhitong.com), write the main text and then open the platform or account you want to change. Everything you leave alone keeps following the main text.

---

## What to change where

| Platform | Worth changing | Limit |
|---|---|---|
| **YouTube** | Title, description, tags | Title 100, description 5,000, all tags together 500 |
| **TikTok** | A short caption, a few hashtags | 2,200 for a video |
| **Instagram** | The first line, hashtags | 2,200 |
| **X** | One point, one link | 280 without X Premium |
| **LinkedIn** | Context and what you learned | 3,000 |
| **Pinterest** | A title that describes the image | Title 100, description 800 |

---

## Through the API

This draft has one main text, a YouTube title and description, a shorter version for X, and a Spanish text for a single account:

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/drafts?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contentText": "We rebuilt search from scratch. Here is what changed and why.",
    "mediaIds": ["MEDIA_ID"],
    "platformTargets": ["YOUTUBE_ID", "X_ID", "LINKEDIN_ID", "THREADS_ES_ID"],
    "platformOverrides": {
      "youtube": {
        "title": "How We Rebuilt Search in Six Weeks",
        "description": "What was slow, what we tried, and what worked.",
        "tags": ["search", "engineering"]
      },
      "x": { "contentText": "Search is 4x faster. Here is how we did it." }
    },
    "accountOverrides": {
      "THREADS_ES_ID": { "contentText": "Rehicimos la búsqueda desde cero." }
    }
  }'
```

`POST /publish` takes the same overrides, but calls the main text `text` instead of `contentText`.

---

## Or ask an AI agent

```text
Create one draft in Content Distributor for this video, for my YouTube, X and LinkedIn accounts.
YouTube: a searchable title under 70 characters and a description with three key points.
X: one sentence under 200 characters.
LinkedIn: a short paragraph on what we learned, no hashtags.
Show me all three versions before you save anything.
```

---

## Hashtags

Add up to 30 in the `hashtags` field, without the `#`. They become part of the text, so they count toward the limit. Three relevant ones usually read better than thirty.

YouTube **tags** are something else. They're hidden keywords in a separate field, and viewers don't see them in the description.

---

## First comment

Some people keep the post clean and put the link in the first comment. You can write that comment along with the post on three platforms:

| Platform | Longest first comment |
|---|---|
| **X** | 280 |
| **Bluesky** | 300 |
| **Mastodon** | 500 |

It's sent after the post is published. On other platforms, put the link in the text or add a comment yourself.

---

## Common mistakes

- **Putting a title on a TikTok video.** Only photo posts have one, with up to 90 characters. A video just has its caption.
- **Editing the main text and expecting a platform version to follow.** Once a platform has its own text, change it there.
- **Setting `queue` and a time together.** Choose one.
- **Forgetting links count.** On X, every link uses 23 characters.

Finish with a dry run. It checks each version against the limits of the account it's going to.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Text limits for 15 platforms](https://app.xingyuzhitong.com/guides/social-media-text-limits-and-media-specs-cheat-sheet) · [Groups and saved settings](https://app.xingyuzhitong.com/guides/manage-brand-workspaces-account-groups-and-connect-links-via-api) · [Pricing](https://app.xingyuzhitong.com/pricing)
