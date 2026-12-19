---
name: social-publishing
description: "Publish, schedule, and manage posts on the user's own connected social accounts (YouTube, TikTok, Instagram, Facebook, Threads, X, LinkedIn, LinkedIn Pages, Pinterest, Bluesky, Mastodon, Tumblr, Telegram, Telegraph, Vimeo, and Discord) through Content Distributor. Use when the user wants to post or cross-post content, schedule posts, check whether a post went out, see analytics, or reply to comments and direct messages."
---

# Social publishing with ZHITONG Content Distributor

Content Distributor publishes to social accounts the user has connected themselves through each platform's official API using the `content-distributor` MCP server (https://app.xingyuzhitong.com/api/agent/mcp).

## Ground rules

- **Confirm before anything public.** Before calling `publish_post`, `reschedule_post`, `retry_publish_target`, `reply_comment`, `send_message`, `hide_comment`, or `delete_published_target`, show the user the exact text, media, target accounts, platform settings, and schedule, and wait for explicit approval for that specific item.
- **Deleting is permanent.** `delete_draft`, `delete_media`, and `delete_published_target` cannot be undone; always ask for explicit confirmation first.
- **The server enforces confirmation.** Write actions (`publish_post`, `retry_publish_target`, `delete_published_target`, `reply_comment`, `hide_comment`, `send_message`, `delete_draft`, and `delete_media`) require `confirm: true` and are rejected with `AGENT_USER_CONFIRMATION_REQUIRED` without it. Pass `confirm: true` only after the user explicitly approves that specific item. `publish_post` with `dryRun: true` validates without publishing.
- **Never invent account ids.** Always retrieve connected accounts and groups via `list_accounts` or `list_groups`.
- **Respect draft-only requests.** If the user only asks to prepare or draft a post, call `create_draft` and stop.

## Publishing flow

1. Call `list_accounts` (and `list_groups` if the user names a group) to resolve target account ids. Use `recommend_platforms` when the user wants platform suggestions.
2. For media, call `create_media_upload`, upload the file once as instructed, and pass the returned `media.id` in `mediaIds`. Use `multipart: true` for files over 100 MB.
3. Call `create_draft` with body text, separate hashtags/tags where supported, `mediaIds`, and `platformTargets`. Pass an `idempotencyKey` and reuse it when retrying.
4. Show the draft, target accounts, schedule, and any platform-specific settings (such as TikTok visibility, interaction, commercial and music disclosures, or YouTube visibility and Made for Kids settings) to the user and obtain explicit approval.
5. Call `publish_post` with `dryRun: true` first to check permissions, plan limits, and required fields; once approved, call `publish_post` with `confirm: true` (and optional future ISO `scheduledAt`).
6. Call `get_post` to report per-platform results. If `publish_post` returns `AGENT_PUBLISH_NEEDS_USER_CONFIRMATION` or `AGENT_PUBLISH_NOT_ENABLED`, give the user the returned `reviewUrl` so they can review and publish in the ZHITONG web app.

## Platform notes

- **TikTok and YouTube** require explicit visibility and disclosure choices (for example, TikTok privacy, comment/Duet/Stitch, commercial and music disclosures; YouTube privacy and Made for Kids). Confirm these choices with the user before publishing, or direct the user to the `reviewUrl` when web review is required.
- **X** and select channels (such as Vimeo and Discord) require eligible paid plans.

## Connecting accounts

New social accounts are connected by the user directly in a browser via each platform's official sign-in. Call `get_connect_link` and share the returned link; the agent never handles social media passwords.

## Permissions

If a tool returns `insufficient_scope`, tell the user which permission is missing (such as publishing or comment/DM replies) so they can re-authorize if they choose.

## Checking results and analytics

- `get_dashboard`: items that need attention today.
- `list_alerts`: published posts later removed or hidden by a platform.
- `get_publishing_stats`, `get_analytics_overview`, `get_post_metrics`, `get_account_insights`: performance metrics. Missing metrics mean the platform did not provide them, not zero.
