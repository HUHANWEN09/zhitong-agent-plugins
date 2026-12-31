# Publer and Metricool Alternative: MCP, API and Free Plans Compared

Publer and Metricool both have official MCP servers, so all three tools on this page can work with Claude, ChatGPT or Cursor. What differs is which plan you need for that, which platforms you can publish to, and how much analytics comes with it.

We build [Content Distributor by ZHITONG](https://app.xingyuzhitong.com), one of the three. Facts about Publer and Metricool come from their own pages, checked on 28 December 2026. Confirm on the linked pages before you decide.

---

## At a glance

| | Content Distributor by ZHITONG | Publer | Metricool |
|---|---|---|---|
| **Official MCP server** | Every plan, including Free | [Business and Enterprise plans](https://publer.com/help/en/article/how-to-set-up-and-use-publers-mcp-server-14orlq0/) | [Every plan, including Free](https://metricool.com/metricool-mcp-claude/) |
| **REST API** | Paid plans, from $7/month | Business and Enterprise plans | Advanced plan and above |
| **Free plan** | 10 deliveries a month, 2 a day, 2 platforms with 1 account each | 3 accounts (not X), 10 scheduled posts per account | 1 brand, 20 scheduled posts a month, no LinkedIn or X |
| **Paid plans** | Flat price: Pro is $7/month for up to 10 accounts | Depends on the number of accounts and members | By number of brands: Starter from $20/month billed yearly, or $25 monthly |
| **Best known for** | Publishing to many platforms, from the web or an agent | Bulk scheduling, recycling posts, workspaces | Analytics, competitor tracking, ad campaigns |

A "delivery" is one post to one account. Sending the same video to three accounts uses three deliveries.

---

## Platforms

- **All three** publish to Facebook, Instagram, TikTok, YouTube, Threads, LinkedIn, X, Pinterest and Bluesky, though some need a paid plan.
- **Publer** also lists Google Business Profile, WordPress, Mastodon and Telegram.
- **Metricool** also lists Google Business Profile and Twitch.
- **Content Distributor** also covers Mastodon, Telegram, Discord, Tumblr, Vimeo and Telegraph. It does not support Google Business Profile, WordPress or Twitch.

---

## When Publer is the better choice

- You load many posts at once. Publer takes up to 500 from a CSV file.
- You want to recycle your best posts, or run separate workspaces for several brands or clients.
- You publish to WordPress or Google Business Profile.

## When Metricool is the better choice

- Reporting matters most. It covers competitors and ad campaigns, and its MCP server can read analytics too.
- You want MCP on a free plan and need more scheduled posts than our free plan allows.
- You need white label or a post approval system, which are on its higher plans.

## When Content Distributor is the better choice

- You want an agent and a REST API at a low fixed price. Pro is $7/month and includes both.
- You post to community channels such as Discord and Telegram next to YouTube and TikTok.
- You want your agent to run a preflight check first. `publish_post` with `dryRun: true` reports, per account, whether the post is ready, still needs settings, or is blocked. Nothing is published.
- You publish from scripts. There is a [command-line tool](https://app.xingyuzhitong.com/developers) in a single file. It works on every plan after you sign in.

---

## Try it with your own agent

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

In Claude Desktop, add the same address as a custom connector instead. Sign in when the browser opens, then ask:

```text
List my connected accounts in Content Distributor.
Draft a post for LinkedIn and Bluesky from the text below, with a shorter version for Bluesky.
Run a dry run and show me the result for each account. Don't publish yet.
```

---

## Before you switch

- Scheduled posts don't move between tools. Let the old queue finish, or recreate it, so nothing goes out twice.
- X posts use a monthly points allowance here, because X charges for API access.
- Our analytics are simpler than Metricool's. If you need competitor or ad reports, keep Metricool for that.

**Links:** [Pricing](https://app.xingyuzhitong.com/pricing) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Publer plans](https://publer.com/plans) · [Metricool pricing](https://metricool.com/pricing/)
