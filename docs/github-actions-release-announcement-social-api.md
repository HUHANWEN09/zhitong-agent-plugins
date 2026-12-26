# How to Auto-Announce GitHub Releases to X, LinkedIn, Bluesky, and Discord via Official APIs

Every time an open-source maintainer or indie developer tags a new release, the same tedious chore follows: copying release notes into **X**, **LinkedIn**, **Bluesky**, **Mastodon**, **Telegram**, and **Discord**—or maintaining half a dozen fragile OAuth apps and platform SDKs in GitHub Actions.

With **Content Distributor by ZHITONG** (`https://app.xingyuzhitong.com`), you connect your social accounts once via official OAuth in the web workspace, then trigger validated release announcements from **CI/CD scripts** using the zero-dependency single-file CLI (`zhitong.mjs`), the **OpenAPI REST API** (paid plan), or from **Claude Code / Cursor / Codex** over the hosted Streamable HTTP MCP server.

---

## Why Use a Unified Official-API Layer Instead of Per-Platform Secrets in CI?

| Challenge | Per-Platform DIY Scripts | Content Distributor by ZHITONG |
|---|---|---|
| OAuth & Token Refresh | Manage separate developer apps & refresh tokens per network | Connect once in `app.xingyuzhitong.com` via official OAuth |
| Platform Coverage | Build & maintain each API wrapper yourself | 15 official APIs in one schema (X, LinkedIn, Bluesky, Mastodon, Discord, Telegram, Telegraph, YouTube, TikTok drafts, Instagram, Facebook Pages, Threads, Pinterest, Tumblr, Vimeo) |
| Release Safety | One typo in CI posts broken text everywhere | Built-in `dryRun` preflight validation before live publish |
| Dependencies | Heavy npm/Python SDK trees | Zero-dependency single-file CLI (`zhitong.mjs`) + OpenAPI REST API |
| Pricing | Free APIs where available, high maintenance cost | Free tier available to start; REST API included on paid plans |

---

## Step 1: Fetch the Single-File CLI and Inspect OpenAPI Docs

Download the official single-file CLI directly from the developer portal or inspect the OpenAPI specification:

- **Developer Docs**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **Single-File CLI**: [https://app.xingyuzhitong.com/agent/zhitong.mjs](https://app.xingyuzhitong.com/agent/zhitong.mjs)
- **OpenAPI Spec (English)**: [https://app.xingyuzhitong.com/api/agent/v1/openapi.json?lang=en](https://app.xingyuzhitong.com/api/agent/v1/openapi.json?lang=en)

> **Important tip for custom scripts**: Always set a descriptive `User-Agent` header (for example `release-notifier/1.0`) when calling the REST API from custom HTTP clients.

---

## Step 2: Recommended Release Workflow Pattern (`dryRun` First)

Rather than firing live posts blindly on every tag push, structure your release automation in two clear stages:

1. **Preflight Check (`dryRun: true`)** on Pull Request / Release Candidate:
   - Verify target account IDs and platform field requirements (character limits on X/Bluesky, link previews on LinkedIn, formatting on Discord/Telegram).
   - Output the validated preview in the workflow log or PR summary.
2. **Confirmed Publish or Scheduled Slot (`queue: true`)** on Published Release:
   - Use `accountOverrides` to tailor copy per channel (short punchy copy for X/Bluesky, structured changelog bullet points for LinkedIn/Discord) while uploading release screenshots or demo clips once.
   - Reuse the same idempotency key on retries so network timeouts never create duplicate posts.

---

## Step 3: Prefer Interactive AI Release Drafting Instead of Static CI?

If you prefer reviewing and polishing release notes interactively inside **Claude Code**, **Codex**, or **Cursor**, connect the hosted Streamable HTTP MCP server:

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# Codex
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Then prompt your agent:

```text
Read our latest GitHub Release notes, adapt announcements for X, LinkedIn, Bluesky, and Discord, run dryRun validation first, and wait for my confirmation before publishing.
```

---

## Resources

- **Product & Free Plan**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **Pricing**: [https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- **Developer Documentation**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **Agent Plugins, Skills & Guides**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)

*Operated by Hanwen Hu (ZHITONG).*
