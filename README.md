# ZHITONG agent plugins

Plugins that connect AI agents to ZHITONG services.

| Plugin | What it does |
|---|---|
| [content-distributor](plugins/content-distributor) | Draft, schedule, and publish posts to your own connected social accounts (Instagram, Facebook, Threads, X, LinkedIn, Pinterest, Bluesky, Mastodon, Tumblr, Telegram, Telegraph, and TikTok drafts) through each platform's official API. Nothing is published without your confirmation. |

## Claude Code

```
/plugin install content-distributor --marketplace HUHANWEN09/zhitong-agent-plugins
```

Or, on older versions:

```
/plugin marketplace add HUHANWEN09/zhitong-agent-plugins
/plugin install content-distributor@zhitong
```

Claude (web, desktop, and mobile) users can also add **Content Distributor** from the Claude connectors directory.

## Codex

```
codex plugin marketplace add HUHANWEN09/zhitong-agent-plugins
```

Then restart the app, open the Plugins directory, choose the **ZHITONG** marketplace, and install Content Distributor.

## Other MCP clients

Add the remote MCP server `https://app.xingyuzhitong.com/api/agent/mcp` (Streamable HTTP, OAuth). The first time it is used, you sign in with a ZHITONG account and choose which permissions to grant.

## Support

https://app.xingyuzhitong.com/support · Privacy: https://app.xingyuzhitong.com/privacy · Terms: https://app.xingyuzhitong.com/terms

Operated by Hanwen Hu, an individual developer, under the ZHITONG brand.

## License

The plugin package (manifests, skill text, and icon) is MIT licensed. The hosted Content Distributor service is not part of this repository; its use is governed by its [Terms of Service](https://app.xingyuzhitong.com/terms).
