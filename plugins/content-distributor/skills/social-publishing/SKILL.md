---
name: social-publishing
description: Publish, schedule, and manage posts on the user's own connected social accounts (TikTok, Instagram, Facebook, Threads, X, LinkedIn, Pinterest, Bluesky, Mastodon, Tumblr, Telegram) through Content Distributor. Use when the user wants to post or cross-post content, schedule posts, check whether a post went out, see analytics, or reply to comments and direct messages.
---

# Social publishing with Content Distributor

Content Distributor publishes to accounts the user has connected themselves, through each platform's official API. Use the `content-distributor` MCP tools.

## Ground rules

- **Confirm before anything public.** Before `publish_post`, `reschedule_post`, `retry_publish_target`, `reply_comment`, `send_message`, `hide_comment`, or `delete_published_target`, show the user exactly what will happen (text, media, which accounts, when) and wait for an explicit yes for that specific item.
- **Deleting is permanent.** `delete_draft`, `delete_media`, and `delete_published_target` cannot be undone; ask first.
- **The server enforces this.** `publish_post`, `retry_publish_target`, `delete_published_target`, `reply_comment`, `hide_comment`, `send_message`, `delete_draft`, and `delete_media` are rejected with `AGENT_USER_CONFIRMATION_REQUIRED` unless you pass `confirm: true`. Only pass it after the user has approved that specific item. `publish_post` with `dryRun: true` does not need it.
- **Never invent account ids.** Get them from `list_accounts` or `list_groups`.
- If the user only says "prepare" or "draft", create a draft and stop.

## Publishing flow

1. `list_accounts` (and `list_groups` if the user names a group) to find target account ids. Use `recommend_platforms` if the user is unsure where the content fits.
2. Media: `create_media_upload`, upload the file as instructed, then pass the returned `media.id` in `mediaIds`. Files over 100MB need `multipart: true`.
3. `create_draft` with the text, `mediaIds`, and `platformTargets`. Pass an `idempotencyKey` and reuse it if you retry.
4. Show the draft to the user and get confirmation.
5. `publish_post` with `confirm: true` (optionally with `scheduledAt`, an ISO time in the future). Use `dryRun: true` first if you want to check permissions, plan limits, and platform requirements without publishing.
6. `get_post` to report the result per platform.

If `publish_post` returns `AGENT_PUBLISH_NEEDS_USER_CONFIRMATION` or `AGENT_PUBLISH_NOT_ENABLED`, give the user the `reviewUrl` so they can confirm and publish in the web app themselves.

## Platform notes

- **TikTok** always needs the user's own confirmation: visibility, music, and commercial-content settings cannot be preset by the agent. Create the draft and hand the user the `reviewUrl`.
- **YouTube** is not open for connection yet.
- **X** is available on paid plans and uses points.
- **Instagram** comments and DMs for newly connected accounts are still waiting on Meta's review and may return a permission error.

## Connecting accounts

New accounts are connected by the user in a browser with the platform's own sign-in. Call `get_connect_link` for the platform and give the user the link. You never handle social media passwords.

## Permissions

If a tool returns `insufficient_scope`, the user did not grant that permission when authorizing. Tell them which permission is missing (for example publishing, or replying to comments); their client can ask them to authorize again.

## Checking results

- `get_dashboard`: what needs attention today.
- `list_alerts`: published posts later removed or hidden by the platform.
- `get_publishing_stats`, `get_analytics_overview`, `get_post_metrics`, `get_account_insights`: performance. Missing metrics mean the platform did not provide them, not zero.
