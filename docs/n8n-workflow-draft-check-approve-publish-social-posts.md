# An n8n Workflow That Asks Before It Posts

An n8n workflow can write and publish a social post without anyone looking at it. That works until the wrong image goes out to every account. This workflow adds two stops before publishing: an automatic check, and a person who says yes.

You'll use our community node for n8n. It needs a paid Content Distributor plan, because API keys aren't part of the Free plan.

---

## What the workflow does

| Step | Node operation | Result |
|---|---|---|
| 1 | **Post → Create Draft** | A real draft with your text, media and accounts |
| 2 | **Post → Check** | A dry run for every account. Nothing is published |
| 3 | An n8n form | Someone reads the draft and chooses Approve or Reject |
| 4 | **Post → Publish** | Publishes now, at a set time, or through the queue |
| 5 | **Post → Get** | The status of each account |

If the check finds a problem, the workflow stops at step 2 and nobody is asked to approve a post that can't go out.

---

## Set it up

1. On a self-hosted n8n, open **Settings → Community Nodes** and install `@xingyuzhitong/n8n-nodes-content-distributor`.
2. In [Content Distributor](https://app.xingyuzhitong.com), create an API key. Start with a test key, which begins with `cdk_test_`. It saves real drafts but can't publish.
3. In n8n, add a **ZHITONG Content Distributor API** credential and paste the key.
4. Import `review-and-publish.json` from the `examples` folder of [the npm package](https://www.npmjs.com/package/@xingyuzhitong/n8n-nodes-content-distributor) and select your credential in each node.
5. In **Create Draft**, replace the sample text and choose your accounts.
6. Protect the approval form with a password, then run the workflow by hand.

With a test key, the last step shows that the post is still a draft. That's what you want at this stage.

---

## Adding a video or images

Use **Media → Import From URL** when the file already has a public link. A large file can come back as `processing`. Wait a little and run the same URL again. It continues with the same import.

For a file inside n8n, use **Media → Upload**, up to 100 MB. Both return a media ID for **Create Draft**.

---

## Going live

Replace the test key with a live one in every node, then pick a mode in **Publish**:

- **Immediately**
- **At a Specified Time**, which uses the workflow's time zone unless the time has its own offset
- **Add to Queue**, which gives each account its next free weekly slot

Leave **Retry On Fail** off for this node. If the connection drops, you can't tell whether the post went out, and a second attempt may publish it twice. Run **Post → Get** with the same post ID instead.

---

## Letting an AI Agent use the node

You can connect the node to n8n's AI Agent as a tool. Reading and drafting are fine to leave open. Put **Publish** behind [n8n's human review](https://docs.n8n.io/build/integrate-ai/ai-examples/human-in-the-loop-for-tools), so a person approves the exact text, accounts and time.

---

## Common mistakes

- **Treating a passed check as a published post.** Check never publishes. The post is still a draft.
- **Editing the draft after approval.** Send it for approval again, or people have agreed to something else.
- **Leaving TikTok or YouTube settings empty.** Those accounts need choices such as visibility, and Check lists the ones that are missing.
- **Expecting the node to delete posts or answer comments.** It doesn't cover those yet. Use the workbench, or an AI assistant connected through MCP.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Plain HTTP requests from Python, Node.js or n8n](https://app.xingyuzhitong.com/guides/call-social-publishing-rest-api-from-python-nodejs-n8n) · [Testing without publishing](https://app.xingyuzhitong.com/guides/test-social-publishing-pipelines-with-test-api-keys-and-dryrun) · [Pricing](https://app.xingyuzhitong.com/pricing)
