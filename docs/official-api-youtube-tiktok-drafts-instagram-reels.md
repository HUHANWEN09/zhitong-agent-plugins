# Official API Workflow: Uploading TikTok Drafts, YouTube Videos, and Instagram Reels Together via Hosted MCP & REST API

Publishing the same short-form vertical video across **YouTube Shorts**, **TikTok**, and **Instagram Reels** (plus **Facebook Pages**, **Threads**, **Bluesky**, **Mastodon**, and **X**) is one of the highest-leverage distribution loops for creators and indie developers — and one of the easiest places to break your accounts if you rely on unofficial browser scripts.

Building and maintaining three separate official video pipelines yourself means dealing with:
- **YouTube Data API v3**: Resumable binary chunk uploads, OAuth 2.0 refresh tokens, `Made for Kids` flags, visibility controls, and strict Google Cloud API audits.
- **TikTok Content Posting API**: Creator info queries, privacy/comment/Duet/Stitch toggles, commercial/music disclosures, and asynchronous upload status polling — with uploads delivered cleanly into **TikTok drafts** for final in-app review.
- **Instagram / Meta Graph API**: Two-step media container creation and publishing, strict aspect ratios, and Business/Creator account OAuth scopes.

**[Content Distributor by ZHITONG](https://app.xingyuzhitong.com)** consolidates all of these official APIs into a single **hosted creator publishing workbench**, **OpenAPI REST API**, **single-file CLI (`zhitong.mjs`)**, and **hosted Streamable HTTP MCP server** (`https://app.xingyuzhitong.com/api/agent/mcp`).

---

## Why Official APIs + TikTok Drafts Beat Browser Automation

Unofficial Playwright/Selenium uploaders and cookie scrapers routinely trigger security checkpoints, shadowbans, or permanent suspensions on TikTok, Instagram, and YouTube.

Using an official API workbench gives you:
1. **Standard OAuth authorization** per channel — no password sharing and no headless browser fingerprints.
2. **TikTok draft delivery**: Video uploads land safely in your TikTok drafts with pre-configured captions and disclosures so you can attach trending audio or do a final check before posting live.
3. **Single upload, per-platform adaptation**: Upload one 9:16 H.264/AAC MP4 file once, then customize titles, tags, covers, and captions per channel (`accountOverrides`).

---

## Quick Setup for AI Coding Agents (Claude Code, Codex, Claude Desktop, Cursor)

1. Sign in at **[app.xingyuzhitong.com](https://app.xingyuzhitong.com)** (a free tier is available; REST API access is included on paid plans — see [Pricing](https://app.xingyuzhitong.com/pricing)) and connect your YouTube, TikTok, Instagram, and text-network accounts via official OAuth.
2. Connect the hosted Streamable HTTP MCP server (`https://app.xingyuzhitong.com/api/agent/mcp`, OAuth 2.1):

```bash
# Claude Code
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp

# Codex
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

---

## End-to-End Multi-Platform Video Release Prompt (with `dryRun` Safety Gate)

```text
1. Call list_accounts to check my connected YouTube, TikTok, Instagram, Threads, and Bluesky accounts.
2. Upload ./clip-vertical-9x16.mp4 once and prepare per-platform overrides:
   - YouTube: Shorts title (<= 70 chars), description with link, tags, visibility=public, madeForKids=false
   - TikTok: deliver as draft with comments enabled and accurate commercial disclosure
   - Instagram: Reels caption + concise hashtags
   - Threads & Bluesky: short companion post (<= 300 graphemes for Bluesky)
3. Run dryRun=true first and display the full validation checklist and scheduled time (tomorrow 14:00 UTC).
4. Wait for my explicit confirmation before scheduling or uploading.
```

---

## Video Format Checklist for Clean Cross-Posting

To avoid platform rejections across YouTube Shorts, TikTok drafts, and Instagram Reels from a single master file:
- **Container & Codecs**: MP4 (`H.264` video + `AAC` audio, `faststart` moov atom).
- **Aspect Ratio**: `9:16` vertical (`1080×1920`).
- **Frame Rate & Audio**: 30 fps or 60 fps, stereo 48 kHz AAC.

---

## Resources

- Workbench: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- Full 15-Platform Capability Matrix: [https://app.xingyuzhitong.com/product](https://app.xingyuzhitong.com/product)
- Pricing: [https://app.xingyuzhitong.com/pricing](https://app.xingyuzhitong.com/pricing)
- Developers, MCP & OpenAPI Docs: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- Plugin & Guides Repo: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
