# ZHITONG Content Distributor

Connect Claude to **ZHITONG Content Distributor** (https://app.xingyuzhitong.com) to draft, publish, and schedule posts to your connected accounts on YouTube, TikTok, Instagram, Facebook, Threads, X, LinkedIn, LinkedIn Pages, Pinterest, Bluesky, Mastodon, Tumblr, Telegram, Telegraph, Vimeo, and Discord.

## What you get

- A remote MCP server (`https://app.xingyuzhitong.com/api/agent/mcp`) with tools for accounts, account groups, media upload, drafts, publishing and scheduling, publish status and alerts, analytics, and comment and DM replies.
- A self-contained `social-publishing` skill that enforces a safe workflow: draft first, show you the exact content, target accounts, and platform settings, and publish only after you explicitly confirm (or via the ZHITONG web review page when required).

## Setup

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add HUHANWEN09/zhitong-agent-plugins
/plugin install content-distributor@zhitong
```

1. Install the plugin. The first time a tool is used, your client opens a browser window to sign in with your ZHITONG account and approve the permissions you want to grant (publishing and comment/DM replies are optional).
2. Connect your social accounts in Content Distributor, or ask the agent for a connection link.

## Privacy and safety

Content Distributor never sees your social media passwords. Your agent receives a short-lived token scoped to the permissions you approved; you can revoke it at any time. Privacy policy: https://app.xingyuzhitong.com/privacy. Terms: https://app.xingyuzhitong.com/terms.

## Support

See https://app.xingyuzhitong.com/support or email huhuwen09@gmail.com.

Content Distributor is operated by Hanwen Hu, an individual developer (200 Spectrum Center Dr, Irvine, CA 92618, USA), under the ZHITONG brand.
