# Schedule LinkedIn Posts to Your Personal Profile

Posting on LinkedIn regularly is easier when you write three posts on Sunday and forget about them. This guide covers how to schedule them to your personal profile, what a post can contain, and how to have an AI assistant prepare the drafts.

**Company Pages:** we're still waiting for LinkedIn's review, so Page posting isn't generally available yet. Everything below is about personal profiles.

---

## What a post can contain

| | Limit |
|---|---|
| **Text** | 3,000 characters |
| **Image** | One per post |
| **Video** | One MP4, 3 seconds to 30 minutes, up to 100 MB |
| **Image and video together** | Not supported |

Text-only posts work too. PDF carousels, polls and multi-image posts aren't available here, so make those on LinkedIn.

A 200 MB video that's fine for YouTube is too large for this. Export a smaller version for LinkedIn.

---

## Schedule one in the workbench

1. Open [Accounts](https://app.xingyuzhitong.com/accounts), choose LinkedIn, and sign in on LinkedIn's own page. We never see your password.
2. Create a post and select your profile.
3. Write the text and add an image or a video if you have one.
4. Pick a time. The time zone is shown next to the picker.
5. Read the preview, then schedule.

After that, your computer can be off. If you need to change something, cancel the schedule before publishing starts. The text stays as a draft.

---

## Write for how it's read

LinkedIn cuts long posts off after the first few lines, and readers have to click to see the rest. A few habits help:

- **Put the point first.** "We lost our biggest customer in March" gets read. "I've been reflecting on resilience" often doesn't.
- **Leave a blank line between short paragraphs.** Most people read on a phone.
- **Two or three hashtags are plenty.** They count toward the 3,000 characters.
- **Links go in the post.** We can't add a first comment on LinkedIn for you.

---

## Have an AI assistant prepare the week

If you use Claude, Codex or another assistant that supports MCP, connect it to `https://app.xingyuzhitong.com/api/agent/mcp` and sign in. This works on every plan. Then:

```text
Here are my notes from this week: [paste notes]
Turn them into three LinkedIn posts for my personal profile.
Each one: under 1,200 characters, one idea, first person, no buzzwords.
Show me all three. After I approve, schedule them for
Tuesday, Wednesday and Thursday at 8:30 a.m. New York time.
```

Read each draft before approving it. A post in your name should sound like you, and an assistant can get a number or a customer's name wrong.

---

## Through the API

On a paid plan, one request saves the draft and checks it:

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "We cut onboarding from nine steps to four. Here is what we removed.",
    "accounts": ["My LinkedIn"],
    "scheduleAt": "2027-02-09T08:30:00-05:00",
    "dryRun": true
  }'
```

The answer includes a `postId`. To schedule it, call `POST /posts/{postId}/publish` with `scheduledAt` and `"confirm": true`.

---

## Common mistakes

- **Posting the X version.** LinkedIn gives you room for context, so use it.
- **Letting the authorization lapse.** LinkedIn access expires after a while. When an account shows that it needs attention, reconnect it, and scheduled posts can go out again.
- **Scheduling and disappearing.** Pick a time when you're around to answer comments, not just the time a chart says is best.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [One launch on LinkedIn, X, Threads and Bluesky](https://app.xingyuzhitong.com/guides/build-indie-founder-distribution-linkedin-x-threads-bluesky) · [Scheduling across time zones](https://app.xingyuzhitong.com/guides/schedule-social-posts-across-timezones-without-mistakes) · [Pricing](https://app.xingyuzhitong.com/pricing)
