# Cursor 和 Windsurf 接 MCP，直接发布到 15 个海外平台

功能在编辑器里写完了，发公告却要再开五个网页，又花半小时。如果你的编辑器支持 MCP，里面的 AI 就能照着手边的更新日志，把这些内容准备好、排好期。

这篇讲怎么把 Cursor 和 Windsurf（现在叫 Devin Desktop）接到 [Content Distributor by ZHITONG](https://app.xingyuzhitong.com)，它是云端的 MCP 服务，支持 15 个海外平台。

---

## Cursor

新建或编辑 `~/.cursor/mcp.json`；只给一个项目用，就放在项目里的 `.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "content-distributor": {
      "url": "https://app.xingyuzhitong.com/api/agent/mcp"
    }
  }
}
```

打开 Cursor 的 MCP 设置，找到 `content-distributor` 并登录。

## Windsurf / Devin Desktop

Windsurf 已经改名为 Devin Desktop，文档也搬到了 Devin 网站。按照它的 [MCP 配置说明](https://docs.devin.ai/cli/extensibility/mcp/configuration.md)（2026 年 12 月 28 日查证），一条命令就能添加云端服务：

```bash
devin mcp add content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

也可以编辑 `~/.config/devin/mcp_config.json`：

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

还在用旧版 Windsurf 的话，请以它自己的 MCP 设置页为准，旧版的文件位置和字段名不一样。

## Claude Code 和 Codex

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

浏览器弹出后登录就行，不用复制密钥。所有套餐都能用 MCP，包括免费版。

---

## 把更新日志变成社媒内容

```text
读 CHANGELOG.md 里最新的一条。
给我连接的每个账号各写一份公告：
- X：280 个字符以内，只讲一个具体好处
- LinkedIn：三小段，改了什么、为什么改
- Discord：完整的更新列表
做一次预检，把每个账号的文案和结果给我看。
先不要发布。
```

看完让它改，满意了再说「发布」，或者给一个时间。

有两点很管用。一是让它写用户得到的好处，而不是照抄提交说明：「导出快了 3 倍」比「重构导出流程」好懂。二是核对数字，AI 读更新日志也会读错。

---

## 别把项目里的秘密带出去

- MCP 是在浏览器里登录的，项目里不用存密钥。
- 别人拿到你共享的 `.cursor/mcp.json`，也要用自己的账号登录。
- AI 能读项目里的文件。同意发布之前，看一眼草稿里有没有内部代号或者还没公开的功能。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
