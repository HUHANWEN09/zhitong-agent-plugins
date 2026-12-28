# Schedule Instagram, Facebook, Threads and Pinterest Posts Together

Instagram, Facebook Pages, Threads and Pinterest can share the same photos and videos, but they use them differently. Instagram and Threads are about what is new. A Pin can be found through search long after you post it. That changes the text, the link and sometimes the image shape.

---

## Plan the four versions

| | What to post | Text | Link |
|---|---|---|---|
| **Instagram** | Photo, carousel or Reel | A strong first line, a few specific hashtags | Links in captions aren't clickable, so point to your profile |
| **Facebook Page** | Photo or video | A bit more context | A link in the text works |
| **Threads** | Photo, video or text | Conversational, up to 500 characters | A link in the text works |
| **Pinterest** | Vertical image or video | A title and description using words people search for | Has its own destination link field |

---

## Check your accounts first

- **Instagram** needs a professional account (business or creator). Personal accounts can't publish through the official interface.
- **Facebook** posting is for Pages you manage, not personal profiles.
- **Pinterest** posts go to a board, so create one before you schedule.
- Videos for Instagram can be up to 300 MB, and for Pinterest up to 100 MB.

---

## Schedule them together

1. Connect the four accounts in [Content Distributor](https://app.xingyuzhitong.com). Each platform asks for your permission on its own page, and you never give us those passwords.
2. Upload the image or video once.
3. Write the caption, then open each account's version to adjust it. Add the Pinterest title and destination link.
4. Check the preview, then publish or pick a time.

## Or let an AI agent prepare it

**Claude Code**

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

**OpenAI Codex CLI**

```bash
codex mcp add content-distributor --url https://app.xingyuzhitong.com/api/agent/mcp
```

Sign in when the browser opens. There is no API key to copy, and MCP works on every plan, including Free.

```text
Use https://example.com/spring-collection.jpg
Prepare one post for my Instagram, Facebook Page, Threads and Pinterest accounts.
- Instagram: opening line about the color, 4 specific hashtags
- Facebook: 2 sentences and https://example.com/spring
- Threads: a casual note that ends with a real question
- Pinterest: a title people would search for, a description, and the link https://example.com/spring
Run a dry run for Thursday 3:00 PM UTC and show me the results. Don't schedule yet.
```

---

## Make the image work in all four

If you only make one image, use a vertical 4:5 crop. It suits the Instagram and Facebook feeds and still looks fine on Pinterest, where 2:3 is the usual shape. If Pinterest is important to you, make a separate 2:3 version and schedule it as its own post.

Put the important part in the middle, and keep any text on the image large enough to read on a phone.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
