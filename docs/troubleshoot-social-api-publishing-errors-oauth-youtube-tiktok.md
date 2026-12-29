# A Post Failed on One Platform: How to Find the Cause and Fix It

Your post went out on four platforms and failed on the fifth. The text and video were the same, so what happened? In most cases it's one of five things, and the error code tells you which.

---

## Start with the code

Open the post in the [workbench](https://app.xingyuzhitong.com) or ask your AI agent for its status. Each account has its own result, so look at the one that failed.

| Code | What it means | What to do |
|---|---|---|
| `PLATFORM_AUTH_EXPIRED` | The platform no longer accepts the sign-in | Reconnect the account, then retry |
| `PLATFORM_PERMISSION_DENIED` | A permission was left out or removed | Reconnect and approve every permission shown |
| `AGENT_PUBLISH_SETTINGS_REQUIRED` | TikTok or YouTube settings are missing | Fill in the fields listed in the response |
| `PLATFORM_UNSUPPORTED_CONTENT` | Wrong format, size or number of files | Change the file, or remove that account |
| `PLATFORM_DUPLICATE_CONTENT` | The platform has seen this text already | Rewrite the text |
| `PLATFORM_RATE_LIMITED` | Too many requests to the platform | Wait, then try again |
| `MAIN_WEB_WAITING_QUOTA` | The account reached the platform's own posting limit | Nothing. It goes out when the limit resets |
| `MAIN_WEB_PLATFORM_PROCESSING_TIMEOUT` | The platform took the post but never confirmed it | Look on the platform before you resend |

---

## The sign-in stopped working

A connection can end when you change your password, remove the app in the platform's settings, or lose your admin role on a Page. Some platforms also expire connections after a while.

Open **Accounts**, reconnect the same account, and retry the failed target. You don't need to rebuild the post.

These problems show up while you connect:

- **No Facebook Page appears.** Sign in with the personal account that manages the Page, and select the Page on the approval screen.
- **Pinterest refuses the connection.** It needs a business account with at least one board. Switching to a business account is free.
- **A Telegram channel can't be added.** Make the bot an admin of the channel and allow it to post.

---

## TikTok or YouTube wants an answer

These two platforms need choices that nobody should guess for you.

- **YouTube:** who can see the video, and whether it is made for kids.
- **TikTok:** who can see the post, whether people can comment, Duet or Stitch, and your agreement to its music usage terms. If the post promotes a brand, you have to say so.

Two combinations are always refused on TikTok: a public post from a private account, and branded content that only you can see.

---

## The file doesn't fit

- Telegraph takes text only, and Instagram and Pinterest need an image or video.
- A YouTube channel that isn't verified stops at [15 minutes](https://support.google.com/youtube/answer/71673?hl=en).
- A caption that works on Facebook can be far too long for X or Bluesky.

The [limits cheat sheet](https://app.xingyuzhitong.com/guides/social-media-text-limits-and-media-specs-cheat-sheet) has the numbers for each platform.

---

## Nobody knows whether it went out

Sometimes the connection drops after the platform receives the post. We can't tell if it was published, and sending it again might create a duplicate. Check the account on the platform first. Resend only if the post isn't there.

---

## Let an AI agent sort it out

```text
Look at my failed posts from the last 7 days in Content Distributor.
For each one, tell me the account, the reason, and whether you can fix it or I have to.
Give me the link for anything I need to do myself.
Don't resend anything yet.
```

Errors come with a `handledBy` field. `agent` means the AI can correct the post itself. `user` means it needs you, for example to sign in again.

---

## Catch it earlier next time

Run a dry run when you schedule. It checks the text, the file, the settings and the account without publishing. It can't predict a password change next week, so look at your accounts again before an important launch.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Retry only the failed accounts](https://app.xingyuzhitong.com/guides/retry-failed-social-posts-reschedule-webhooks-api) · [Test safely before publishing](https://app.xingyuzhitong.com/guides/test-social-publishing-pipelines-with-test-api-keys-and-dryrun) · [Pricing](https://app.xingyuzhitong.com/pricing)
