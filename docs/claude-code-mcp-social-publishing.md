# How to Publish to YouTube, TikTok, Instagram and X from Claude Code

Claude Code can publish a video or a post for you if it has a tool that talks to the social platforms. [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) gives it one: a hosted MCP server that posts to 15 platforms through their official interfaces. Nothing runs on your computer besides Claude Code itself.

This guide goes from an empty setup to a first scheduled post.

---

## 1. Connect your social accounts

Create an account at [app.xingyuzhitong.com](https://app.xingyuzhitong.com) and connect the channels you want to use. Most platforms open their own sign-in page. A few work differently: Telegram uses a bot you add to your channel, and Discord uses a channel webhook.

The Free plan lets you try this with two platforms, one account each, and 10 deliveries a month. One post sent to one account counts as one delivery.

## 2. Add the server to Claude Code

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

Start Claude Code, run `/mcp`, choose `content-distributor`, and sign in. You don't need an API key.

If you prefer the plugin, which also bundles usage instructions, type this inside Claude Code:

```text
/plugin install content-distributor --marketplace HUHANWEN09/zhitong-agent-plugins
```

## 3. Check what is connected

```text
List my connected accounts in Content Distributor and tell me if any of them need attention.
```

Claude calls `list_accounts` and shows the accounts it can post to.

## 4. Prepare the post and run a check

```text
Use this video: https://example.com/demo.mp4
Prepare one post for YouTube, TikTok, Instagram and X.
- YouTube: a clear title, a longer description, public, not made for kids
- TikTok and Instagram: a short caption with 3 hashtags
- X: under 280 characters
Run a dry run and show me the result for each account. Don't publish yet.
```

It is still one post. Each account gets its own caption and settings through `accountOverrides`, so the video is only uploaded once.

The dry run gives every account a status:

| Status | Meaning |
|---|---|
| `ready` | It can be published as it is |
| `needs_settings` | A required setting is missing, such as TikTok visibility |
| `needs_confirmation` | Something needs your decision first |
| `blocked` | It can't be published yet, with the reason |

## 5. Publish or schedule

```text
Looks good. Schedule it for Thursday 9:00 AM New York time.
```

Scheduled posts run on our servers, so you can close Claude Code and turn off your computer. Later, ask "Did Thursday's post go out everywhere?" to see the status for each platform.

---

## Good to know

- **Telling Claude to publish counts as approval.** If you want to review first, say "don't publish yet", as in step 4.
- **TikTok has two routes.** A video can be published directly, or sent to your TikTok inbox so you finish it in the app.
- **Promotional content needs a disclosure.** If the video promotes your own product or a sponsor, say so, and Claude will fill in the TikTok or YouTube setting.
- **X uses points.** X charges for API access, so plans include a monthly points allowance.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
