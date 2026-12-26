# How to Publish to 15 Social Platforms from OpenAI Codex CLI Using Official APIs and MCP

If you already ship code, changelogs, and product demos from **OpenAI Codex CLI**, switching to five different browser dashboards just to announce a release breaks your flow. Worse, many ad-hoc automation scripts rely on brittle browser cookies or unofficial wrappers that fail silently or trigger platform locks.

This guide shows how to connect **OpenAI Codex CLI** to the hosted **Content Distributor by ZHITONG** remote MCP server (`https://app.xingyuzhitong.com/api/agent/mcp`), preview every post with `dryRun` before anything goes live, and distribute text, images, or video across **15 social platforms** through official APIs.

---

## Why Use MCP Instead of Browser Automation in Codex CLI?

| Approach | Official Platform APIs | Built-in `dryRun` Validation | Token & Media Lifecycle | Setup Effort |
| --- | --- | --- | --- | --- |
| Headless browser scripts | No | Manual | Fragile cookies | High |
| Platform-by-platform SDKs | Yes | Manual | 15 separate OAuth apps | Very High |
| **Content Distributor by ZHITONG (MCP)** | **Yes (15 platforms)** | **Yes** | **Managed in one workspace** | **One command** |

Supported platforms include **YouTube, TikTok (official drafts inbox), Instagram, Facebook Pages, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Tumblr, Vimeo, Telegram, Telegraph, and Discord** (feature availability depends on plan, connected account permissions, and platform limits). There is a free plan to get started; the standalone REST API requires a paid plan.

---

## Step 1: Connect the Remote MCP Server to Codex CLI

Register the hosted MCP endpoint once in Codex CLI:

```bash
codex mcp add zhitong-content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Verify that Codex recognizes the server:

```bash
codex mcp list
```

When you first call a tool, complete OAuth sign-in in your browser using your [Content Distributor by ZHITONG](https://app.xingyuzhitong.com) account. All social account tokens stay inside the hosted workspace—you do not need to paste platform client secrets into your local repository.

*(Optional)* If you also want reusable prompt instructions and safety checklists for multi-platform publishing inside Codex, Claude Code, or Cursor, install the open-source companion skill:

```bash
npx skills add HUHANWEN09/zhitong-agent-plugins
```

---

## Step 2: Inspect Connected Accounts Before Drafting

Never hardcode account IDs in prompts. Start every publishing session by asking Codex to inspect live connected channels:

```text
List my connected social accounts in ZHITONG Content Distributor and show which ones support video vs. short text posts.
```

Codex queries the live workspace and returns exact `accountId` values and platform capabilities so it only targets valid destinations.

---

## Step 3: Draft Once, Adapt Per Platform, and Run a `dryRun` Preflight

Different networks enforce different length limits, aspect ratios, and draft behaviors:

- **LinkedIn & Facebook Pages**: Longer technical context and changelog links work well.
- **X, Threads, and Bluesky**: Keep copy concise, punchy, and within character caps.
- **YouTube & Vimeo**: Require a clear title, description, tags, and privacy status (`unlisted` or `public`).
- **TikTok**: Uploads go safely to the **official TikTok drafts inbox**, letting you add native audio or final adjustments in the TikTok app before publishing.

Ask Codex to run a **preflight check first**:

```text
Read CHANGELOG.md for v1.4.0. Draft tailored launch posts for LinkedIn, Bluesky, and YouTube (unlisted demo video).
Run every publish call with dryRun: true first, show me the exact payloads and platform validation results, and wait for my approval before publishing.
```

Because `dryRun: true` validates payload formatting, media references, and target account permissions without posting anything publicly, you catch missing titles, oversized text, or wrong accounts before a single post goes live.

---

## Step 4: Schedule or Publish with Explicit Confirmation

Once the `dryRun` output looks right, give Codex a clear go-ahead:

```text
Approved. Schedule the LinkedIn and Bluesky posts for tomorrow at 09:00 UTC, and create the YouTube upload as unlisted now. Return the job IDs and final status links.
```

You can also ask Codex later to check publishing results or read account and post metrics where supported by the connected platform and credential.

---

## Best Practices for Safe Agentic Publishing in Codex CLI

1. **Enforce a two-step gate**: Always run `dryRun: true` and review the rendered platform-specific copy before live execution.
2. **Use official drafts for short-form video**: Keep TikTok uploads in the official drafts inbox and YouTube launches as `unlisted` until you verify thumbnails and captions.
3. **Never commit credentials**: OAuth login via `codex mcp add` keeps API keys out of `.env` files and Git history.
4. **Separate code repos from marketing copy**: Keep a lightweight `release-notes/` folder or read directly from `git tag` / `CHANGELOG.md` so Codex generates accurate technical updates without inventing features.

---

## Resources

- **Product & Workspace**: [https://app.xingyuzhitong.com](https://app.xingyuzhitong.com)
- **Developer & MCP Documentation**: [https://app.xingyuzhitong.com/developers](https://app.xingyuzhitong.com/developers)
- **LLM Index (`llms.txt`)**: [https://app.xingyuzhitong.com/llms.txt](https://app.xingyuzhitong.com/llms.txt)
- **Open-Source Agent Skills & Guides**: [https://github.com/HUHANWEN09/zhitong-agent-plugins](https://github.com/HUHANWEN09/zhitong-agent-plugins)
- **Official MCP Registry ID**: `com.xingyuzhitong/content-distributor`
