# Connect Cursor and Windsurf to 15 Social Platforms with MCP

You finish a feature in your editor, and then the announcement takes another half hour in five browser tabs. If your editor supports MCP, its AI agent can prepare and schedule those posts from the changelog that is already open.

This guide connects Cursor and Windsurf (now called Devin Desktop) to [Content Distributor by ZHITONG](https://app.xingyuzhitong.com), a hosted MCP server for 15 social platforms.

---

## Cursor

Create or edit `~/.cursor/mcp.json`, or `.cursor/mcp.json` inside a single project:

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

Open Cursor's MCP settings, find `content-distributor`, and sign in.

## Windsurf / Devin Desktop

Windsurf has become Devin Desktop, and its documentation now lives on the Devin site. According to the [MCP configuration page](https://docs.devin.ai/cli/extensibility/mcp/configuration.md) (checked on 28 December 2026), you can add a remote server with one command:

```bash
devin mcp add content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

Or edit `~/.config/devin/mcp_config.json`:

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp",
      "transport": "http"
    }
  }
}
```

If you are on an older Windsurf version, check its own MCP settings, because the file location and field names were different.

## Claude Code and Codex

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. There is no API key to copy, and MCP works on every plan, including Free.

---

## Turn a changelog into posts

```text
Read the latest entry in CHANGELOG.md.
Write an announcement for each of my connected accounts:
- X: under 280 characters, one concrete benefit
- LinkedIn: 3 short paragraphs, what changed and why
- Discord: the full list of changes
Run a dry run and show me the text and result for each account.
Don't publish yet.
```

Read what comes back, ask for edits, then say "publish" or give a time.

Two habits help. Ask for the benefit rather than the commit message, because "Exports are now 3x faster" beats "Refactor export pipeline". And check any numbers, since an agent can misread a changelog.

---

## Keep project secrets out

- MCP signs in through your browser, so there is no key to store in the project.
- Anyone who opens a shared `.cursor/mcp.json` still has to sign in with their own account.
- The agent can read the files in your project. Look over the draft for internal names or unreleased features before you approve it.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
