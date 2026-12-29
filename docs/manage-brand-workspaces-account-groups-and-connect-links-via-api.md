# Organize Many Social Accounts: Groups, Connection Links and Saved Settings

With three accounts, you can pick them by hand. With fifteen, someone will eventually post the English video to the Spanish account. Three features keep that from happening: account groups, one-time connection links, and saved settings for each account.

---

## Which one solves what

| Problem | Use |
|---|---|
| Choosing the same accounts every time | **Account groups** |
| Connecting an account that someone else can sign in to | **One-time connection link** |
| Answering the same TikTok and YouTube questions on every post | **Saved settings** |
| Working together with colleagues | **Workspace roles** |

---

## Group accounts by how you post

Good groups match a decision you make often, such as a language, a product line or a format: "English shorts", "Spanish", "Company pages".

Create one on the Accounts page, or through the API:

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

curl -s "$API/groups?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"English shorts","connectedAccountIds":["ACCOUNT_ID_1","ACCOUNT_ID_2"]}'
```

Then post to the group by name:

```json
{ "text": "New episode is out.", "groups": ["English shorts"], "dryRun": true }
```

- An account can be in more than one group.
- When you update a group through the API, the list you send **replaces** the old one. Include everyone who should stay.
- Deleting a group doesn't touch its accounts or scheduled posts.

---

## Connect an account without sharing passwords

A colleague manages the company's Pinterest. You don't need their password, and they don't need access to your workspace. Ask your AI agent:

```text
Give me a link to connect a Pinterest account to Content Distributor.
```

The link works once and expires after 10 minutes. Whoever opens it sees which workspace the account will join, signs in on Pinterest, and approves. Afterwards, tell the agent it's done, and it confirms which account was added.

- Create the link when the other person is ready, because ten minutes pass quickly.
- For some platforms you may get a link to the Accounts page instead, which needs a Content Distributor sign-in.
- If your plan has no room left, you're told before anyone signs in.

---

## Save the settings you always choose

TikTok and YouTube ask the same questions for every video. Tell your agent once:

```text
Remember for my YouTube channel: public, not made for kids.
Remember for my TikTok account: visible to everyone, comments on, Duet and Stitch off.
```

| Platform | What can be saved |
|---|---|
| **YouTube** | Visibility, made for kids |
| **TikTok** | Visibility, comments, Duet, Stitch, music usage agreement |

Saved settings only fill in what a post leaves empty. Anything you set on the post itself wins. Whether a post is **commercial content** is never saved, because the honest answer changes from post to post.

---

## Workspaces and limits

Each person has one workspace of their own and can be invited to a team's workspace. An API key belongs to one workspace, so it can't post to another by accident.

| | Accounts in total | Per platform |
|---|---|---|
| **Free** | 1 account on each of 2 platforms | 1 |
| **Pro** | 10 | 10 |
| **Pro Plus** | 50 | 10 |
| **Max** | 200 | 10 |

You can add up to five new accounts per platform every 24 hours. If you need more than ten on one platform, Ultra Plus members can apply for a higher limit.

---

## Check before a group post

```text
I want to post this video to the group "English shorts".
First list the accounts in it, and tell me if any need to be reconnected.
Then run a dry run. Don't publish yet.
```

It takes a few seconds, and it's the easiest way to notice that someone added the wrong account last week.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Different text for each account](https://app.xingyuzhitong.com/guides/customize-titles-captions-hashtags-per-platform-account-overrides) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
