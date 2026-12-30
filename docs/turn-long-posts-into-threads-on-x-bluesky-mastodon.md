# Turn a Long Post into a Thread on X, Bluesky and Mastodon

You wrote 1,200 characters. X stops at 280, Bluesky at 300 and Mastodon at 500. You can cut the text down, or post it as a thread. This guide shows how to get a thread that reads well, and how to control where it breaks.

---

## What happens to a long text

Turn on threads for a post, and each platform gets the number of parts it needs:

| | Limit per post | 1,200 characters becomes about |
|---|---|---|
| **X** | 280 | 5 posts |
| **Bluesky** | 300 | 5 posts |
| **Mastodon** | 500 | 3 posts |

The first part is the main post. Each of the others is a reply to the one before it. A thread can have up to 25 parts.

If the text already fits, it goes out as a single post.

---

## Where it breaks

Each part takes in as much text as fits. The break then goes at the last paragraph break if there is one, otherwise at a line break, the end of a sentence, or a space. Words stay whole. Only something longer than a full post, such as a huge link, is ever cut.

Every part ends with a number such as "2/5". The number counts toward the limit. You can turn it off.

---

## Write it so it splits well

- **Keep paragraphs under 250 characters.** Then every break falls between two paragraphs, on every platform. Short paragraphs may share a post.
- **Put the point in the first part.** Most people decide there whether to read on.
- **Give each part one idea.** People reply to single parts and repost them.
- **Put the link at the end,** once the reader knows why they'd want it.

Images and video go with the first part.

---

## Turn it on in a request

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/drafts?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contentText": "We moved our whole shop off spreadsheets last month.\n\nThe hard part was not the software. It was agreeing on what to call things.\n\nThree people had three names for the same product, and every report was wrong because of it.\n\nSo we spent the first week only on names. No imports, no settings.\n\nThe move itself then took two days.",
    "platformTargets": ["X_ACCOUNT_ID", "BLUESKY_ACCOUNT_ID", "MASTODON_ACCOUNT_ID"],
    "textOptions": { "thread": { "numbering": true } }
  }'
```

This text has 328 characters. It becomes two posts on X and two on Bluesky, and stays a single post on Mastodon.

Check the draft with `POST /posts/{postId}/publish` and `"dryRun": true`.

---

## Choose the breaks yourself

An AI assistant is good at this, because it understands where one thought ends:

```text
Turn this into a thread for X, Bluesky and Mastodon: [paste text]
Break it where the idea changes, not where the space runs out.
Don't change my words. Number the parts.
Show me every part before you schedule anything.
```

The parts together have to match your original text. If a word was changed or dropped along the way, our automatic split is used instead, so nothing goes missing.

---

## If you have X Premium

Premium accounts can publish up to 25,000 characters in one post. For those accounts we send the full text as one long post. If you'd still like a thread, ask for it to be split. Bluesky and Mastodon aren't affected.

---

## If something fails halfway

Parts go out one after another. If the platform refuses part four, parts one to three stay up and the rest wait. The post page shows how far it got, and **Retry** continues from the part that failed.

---

## Common mistakes

- **Making a thread of something that fits in one post.** Cut two sentences instead.
- **Forgetting Threads.** Meta's Threads isn't part of this feature. Write a version under 500 characters for it.
- **Ending on "5/5" with nothing to do.** Close with a question or a link.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Cross-post to Bluesky, Threads, Mastodon and X](https://app.xingyuzhitong.com/guides/cross-post-bluesky-threads-mastodon-x-mcp-api) · [Text limits for 15 platforms](https://app.xingyuzhitong.com/guides/social-media-text-limits-and-media-specs-cheat-sheet) · [Pricing](https://app.xingyuzhitong.com/pricing)
