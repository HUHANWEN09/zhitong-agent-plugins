# How to Publish Social Posts from n8n Using the HTTP Request Node and ZHITONG Content Distributor REST API

> **Note**: This tutorial uses n8n's built-in **HTTP Request** node to call the ZHITONG Content Distributor REST API. **There is currently no official n8n node for ZHITONG Content Distributor.**  
> **Reference Docs**:
> - Developer access page: `https://app.xingyuzhitong.com/developers`
> - OpenAPI 3.1 specification: `https://app.xingyuzhitong.com/api/agent/v1/openapi.json`

---

## Prerequisites and Limits

Tested with n8n 3.7.6 on December 27, 2026, using a test key. No live post was published in this test.

Before building the workflow, note the following requirements and limits:

1. **Paid plan required for REST API**: The REST API is included at no extra charge on **Pro, Pro Plus, Max, Ultra, and Ultra Plus** plans. It is **not available on the free plan**.
2. **Per-platform account limit**: Across all paid plans, each platform supports **up to 10 connected accounts** (higher limits require an Ultra Plus review).
3. **Rate limits**: Daily API limits per UTC day are **Pro: 1,000**, **Pro Plus: 5,000**, **Max: 20,000**, **Ultra: 50,000**, and **Ultra Plus: 100,000** (counted together for the workspace owner, halved during the first 7 days after sign-up), with at most **60 writes per minute**. Responses include `X-RateLimit-Limit-Day`, `X-RateLimit-Remaining-Day`, and `X-Request-Id` headers. Plan limits on posts, storage, and accounts also apply to API requests.
4. **English response notes**: Add `lang=en` to every request URL to get notes and next steps in English.
5. **TikTok publishing settings must be chosen by the user**: The API never guesses TikTok publishing settings. If the user has saved preferences for an account (`rememberedSettings` in Step 1), missing fields are filled from them when you publish; otherwise you must supply them. Also, **TikTok does not support text-only posts** (you must attach a video or images via `mediaIds`). When posting to TikTok, populate the user's explicit choices in the draft (under `accountOverrides` or `platformOverrides.tiktok`):
   - `privacyLevel` — must use one of the options returned by that account's `creator_info` (possible values: `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR`, `SELF_ONLY`)
   - Interaction flags — `allowComment`, `allowDuet`, `allowStitch` (`true` or `false`, chosen by the user; `allowDuet` and `allowStitch` are not needed for photo posts)
   - Commercial content disclosure — `commercialContent` (`true` or `false`); when `true`, at least one of `brandOrganic` or `brandContent` must be `true`, and `brandContent` cannot be set to `SELF_ONLY`
   - `musicUsageConfirmed` — set to `true` only after the user explicitly agrees to TikTok's music usage confirmation (and branded content policy if `brandContent` is `true`)
   - `tiktokDelivery` — `direct` (direct publishing with full settings) or `inbox` (sends the video to the creator's TikTok inbox to finish in TikTok)
6. **Test keys vs. live keys**:
   - Create an API key under **Settings → Developer access** in `https://app.xingyuzhitong.com`. The key is shown only once and is bound to one workspace with the scopes you select.
   - Tick **"Test key"** while building and testing your n8n workflow. Test keys start with `cdk_test_`.
   - A test key can read real workspace data, upload media, and create real drafts. Calls to the publish endpoint **only run validation checks and never publish** to social platforms. Other mutating endpoints (such as editing or deleting a draft) return `403 API_TEST_KEY_NOT_ALLOWED`. Calls count toward your daily rate limit as usual.

---

## Required API Key Scopes

For this 6-step workflow, select these scopes when creating your key:

- `cd.accounts.read` — List connected social accounts (`GET /api/agent/v1/accounts?lang=en`)
- `cd.posts.draft` — Create a draft (`POST /api/agent/v1/drafts?lang=en`, and `PATCH /api/agent/v1/posts/{postId}?lang=en` with a live key)
- `cd.posts.publish` — Run preflight checks and publish (`POST /api/agent/v1/posts/{postId}/publish?lang=en`)
- `cd.posts.read` — Read post and per-target delivery status (`GET /api/agent/v1/posts/{postId}?wait=25&summary=true&lang=en`)
- *(Optional, if uploading media first)* `cd.media.write` — Get upload URL (`POST /api/agent/v1/media/upload-ticket?lang=en`)

Store your key in n8n Credentials (**Header Auth** or **Bearer Auth**) rather than hardcoding it in nodes. All examples below use a placeholder test key:

```text
Authorization: Bearer cdk_test_REPLACE_WITH_YOUR_TEST_KEY
```

**Base URL**: `https://app.xingyuzhitong.com`

---

## Workflow Overview (6 Steps)

```text
1. List Accounts (GET /api/agent/v1/accounts?lang=en)
   ↓
2. Create Draft (POST /api/agent/v1/drafts?lang=en)  ← Name this node "Create Draft"
   ↓
3. Preflight Check (POST /api/agent/v1/posts/{{ $('Create Draft').item.json.postId }}/publish?lang=en, dryRun: true)
   ↓
   [Optional IF node: {{ $json.preflight.every(p => p.status === 'ready') }}]
   ↓
4. User Confirmation (n8n Approval / Wait step)
   ├─ Reject branch → End workflow
   └─ Approve branch ↓
5. Publish (POST /api/agent/v1/posts/{{ $('Create Draft').item.json.postId }}/publish?lang=en, without dryRun)
   ↓
6. Check Result (GET /api/agent/v1/posts/{{ $('Create Draft').item.json.postId }}?wait=25&summary=true&lang=en)
```

---

## Step 1: List Connected Accounts

Add an **HTTP Request** node to retrieve the connected social accounts (no platform tokens are returned). For TikTok and YouTube accounts, the response also includes `rememberedSettings` if the user has saved publishing preferences.

- **Method**: `GET`
- **URL**: `https://app.xingyuzhitong.com/api/agent/v1/accounts?lang=en`
- **Headers**:
  - `Authorization`: `Bearer cdk_test_REPLACE_WITH_YOUR_TEST_KEY`
  - *(Optional)* `X-Workspace-Id`: Workspace UUID (omit to use the key's bound workspace; specifying a different workspace returns `403 API_KEY_WORKSPACE_MISMATCH`)

**Response structure and filtering**:
- Connected accounts are returned in the `accounts` array.
- Use `accounts[].id` as the values for `platformTargets` in Step 2.
- Only select accounts where **`isEnabled` is `true`**, **`isTokenValid` is `true`**, and **`needsReauthorization` is `false`**.

---

## Step 2: Create a Draft

Add an **HTTP Request** node and **name this node `Create Draft`** (Steps 3, 5, and 6 reference `$('Create Draft').item.json.postId` directly so `postId` remains accessible after the confirmation node). This endpoint only creates a draft and does not publish or schedule it.

- **Method**: `POST`
- **URL**: `https://app.xingyuzhitong.com/api/agent/v1/drafts?lang=en`
- **Headers**:
  - `Authorization`: `Bearer cdk_test_REPLACE_WITH_YOUR_TEST_KEY`
  - `Content-Type`: `application/json`
  - `Idempotency-Key`: A unique string of **16–128 characters** matching `^[A-Za-z0-9_-]{16,128}$` (generate a new key per draft and reuse the same value on network retries to avoid duplicate drafts; an invalid format returns `428 MAIN_DRAFT_IDEMPOTENCY_REQUIRED`).

### Option A: Text-only draft (for platforms that support text-only posts)

Do **not** include `mediaIds` with a placeholder string, or validation will fail.

```json
{
  "contentText": "Hello from n8n",
  "platformTargets": ["<accountId from Step 1>"]
}
```

### Option B: Media draft (images or video — required for TikTok)

1. Request an upload URL via `POST https://app.xingyuzhitong.com/api/agent/v1/media/upload-ticket?lang=en` (with `Authorization: Bearer ...`, `Content-Type: application/json`, and body `{"filename":"video.mp4","mime":"video/mp4","size":348211}`; up to 100 MB per file, or pass `"multipart": true` for larger files).
2. Upload the binary file with `PUT` to the returned `uploadUrl`. **Do not send the `Authorization` header on the `PUT` request to `uploadUrl`.**
3. Pass the returned `mediaId` in `mediaIds` when creating the draft:

```json
{
  "contentText": "Hello from n8n",
  "platformTargets": ["<accountId from Step 1>"],
  "mediaIds": ["<mediaId from upload-ticket>"]
}
```

### Adding TikTok settings (media required; never hardcode user choices)

TikTok does not accept text-only posts—always attach a video or 1–35 JPG/PNG images via `mediaIds`. Populate `accountOverrides` (recommended per account) or `platformOverrides.tiktok` using only the user's explicit choices—do not copy default values blindly:

```json
{
  "contentText": "Caption for TikTok",
  "platformTargets": ["<tiktok accountId from Step 1>"],
  "mediaIds": ["<video or image mediaId>"],
  "platformOverrides": {
    "tiktok": {
      "privacyLevel": "<user's choice>",
      "allowComment": "<true or false, chosen by user>",
      "allowDuet": "<true or false, chosen by user; omit for photo posts>",
      "allowStitch": "<true or false, chosen by user; omit for photo posts>",
      "commercialContent": "<true or false, chosen by user>",
      "musicUsageConfirmed": "<true only after user confirms>",
      "tiktokDelivery": "<user's choice>"
    }
  }
}
```

Replace each placeholder with the user's actual choice. Enter `true` and `false` as JSON booleans without quotes; a quoted value such as `"true"` returns `400 POST_VALIDATION_FAILED`. Remove any field that does not apply.

- Valid `privacyLevel` values (must also be allowed by the account's `creator_info`): `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `FOLLOWER_OF_CREATOR`, `SELF_ONLY`.
- Valid `tiktokDelivery` values: `direct` or `inbox`.
- If `commercialContent` is `true`, also include `brandOrganic` (`true`/`false`) and/or `brandContent` (`true`/`false`), with at least one set to `true` (`brandContent: true` cannot use `SELF_ONLY`).

**Response fields returned by `Create Draft`**:
- `postId` — Draft ID used in Steps 3, 5, and 6
- `status` — Current post status
- `updatedAt` — Latest timestamp (required if you later update the draft via `PATCH` with a live key)
- `reviewUrl` — Web review link for the draft
- `checklist` — Per-platform checklist showing which settings are still missing

---

## Step 3: Run Preflight Check (`dryRun: true`)

Add an **HTTP Request** node to run a preflight check on the draft. With `dryRun: true`, the server validates platform rules and required settings without publishing and leaves the draft unchanged. (With a `cdk_test_` key, the server always treats publish calls as `dryRun: true`.)

- **Method**: `POST`
- **URL** *(switch the URL field to **Expression** mode)*:
  ```text
  https://app.xingyuzhitong.com/api/agent/v1/posts/{{ $('Create Draft').item.json.postId }}/publish?lang=en
  ```
- **Headers**:
  - `Authorization`: `Bearer cdk_test_REPLACE_WITH_YOUR_TEST_KEY`
  - `Content-Type`: `application/json`
- **Body (JSON)**:

```json
{
  "dryRun": true
}
```

**Checking the preflight response**:
- An HTTP 200 response does not mean every target can be published. Continue only if every `preflight[].status` is `ready`. For `needs_settings`, `needs_confirmation` or `blocked`, stop and read `reason` and `hint`.
- **Recommended IF node before the Wait / Approval step** *(suggested guard; not included in the n8n 3.7.6 test run above)*: add an **IF** node right after Step 3 with the boolean expression:
  ```text
  {{ $json.preflight.every(p => p.status === 'ready') }}
  ```
  Route only the `true` branch to Step 4, and stop on the `false` branch to inspect `reason` and `hint`.

**Handling missing settings or errors**:
- Error responses follow the standard `Error` schema containing `error.code`, `error.message`, `error.statusCode`, and optional `error.hint`, `error.docs`, `error.fixUrl`, `error.fallbackUrl`, and `error.userMessage` (`zh` / `en`).
- For YouTube or TikTok, if required publishing settings are missing, the API returns `AGENT_PUBLISH_SETTINGS_REQUIRED` listing the missing fields:
  - **When using a test key (`cdk_test_`)**: Calling `PATCH` or `DELETE` on a draft is rejected with `403 API_TEST_KEY_NOT_ALLOWED`. Instead, fix the missing settings and **create a new draft in Step 2** with a new `Idempotency-Key`, then run Step 3 again.
  - **When using a live key (`cdk_live_`) with `cd.posts.draft` scope**: You can update the existing draft via `PATCH /api/agent/v1/posts/{postId}?lang=en`, passing the `updatedAt` returned by Step 2, and then re-run Step 3.
- Only when `fixUrl` is returned should you share `fixUrl` and relay `userMessage` verbatim to the user.

---

## Step 4: User Confirmation (Human-in-the-Loop Gate)

Do not automatically publish without human review—especially when TikTok visibility, commercial content disclosure, or promotional copy is involved.

Add a confirmation step in n8n after Step 3 (or after the optional IF node) — for example, an n8n **Wait** node with a form/webhook approval, or an approval step via Slack/Email — that displays:
- Target account(s) from Step 1
- Draft text, media, `reviewUrl`, `checklist`, and any platform-specific settings (such as TikTok `privacyLevel` and `commercialContent`)
- The preflight check outcome from Step 3

Route the **Reject** branch to end the workflow immediately. Connect Step 5 **only** to the **Approve** branch.

---

## Step 5: Publish (or Schedule) the Draft

Place this **HTTP Request** node strictly after the **Approve** branch of Step 4.

- **Important safety settings**:
  - **Do NOT enable `Retry on Fail`** on the publish node. If the request times out, proceed to Step 6 to check the post status first—do not send a second publish request blindly.
  - Calling this endpoint with a **live key** and **without `dryRun: true`** will publish publicly to the connected social platforms. Keep the **Reject** branch ending the workflow so unapproved drafts never reach this node.
- **Method**: `POST`
- **URL** *(switch the URL field to **Expression** mode)*:
  ```text
  https://app.xingyuzhitong.com/api/agent/v1/posts/{{ $('Create Draft').item.json.postId }}/publish?lang=en
  ```
- **Headers**:
  - **Testing**: Keep `Authorization: Bearer cdk_test_REPLACE_WITH_YOUR_TEST_KEY` — the server still runs validation checks only and will not post externally.
  - **Live publishing**: Switch to your live credential `Authorization: Bearer cdk_live_REPLACE_WITH_YOUR_LIVE_KEY` (created with `cd.posts.publish`).
  - `Content-Type`: `application/json`
- **Body (JSON)** — immediate publish:

```json
{}
```

- **Optional body fields** (per OpenAPI `POST /api/agent/v1/posts/{postId}/publish`):
  - `scheduledAt`: ISO 8601 timestamp with timezone, strictly in the future (omit to publish immediately).
  - `queue`: `true` to place into each account's configured posting schedule queue (cannot be combined with `scheduledAt`; returns `409 MAIN_QUEUE_NOT_CONFIGURED` or `409 MAIN_QUEUE_FULL` if unconfigured/full).
  - `rememberSettings`: `true` to save the TikTok/YouTube settings to account memory only if the user explicitly asked to reuse them.
  - `notCommercial`: `true` only when the user has confirmed the post is not promotional after a commercial-content warning.

---

## Step 6: Check Publishing Results

Add an **HTTP Request** node to inspect the overall post status and each target's delivery result. (On **Max and above**, you can also receive signed `post.target.published` and `post.target.attention` delivery webhooks.)

- **Method**: `GET`
- **URL** *(switch the URL field to **Expression** mode)*:
  ```text
  https://app.xingyuzhitong.com/api/agent/v1/posts/{{ $('Create Draft').item.json.postId }}?wait=25&summary=true&lang=en
  ```
  *(Passing `?wait=25&summary=true&lang=en` lets the server wait up to 25 seconds for publishing progress and return notes in English.)*
- **Headers**:
  - `Authorization`: `Bearer cdk_test_REPLACE_WITH_YOUR_TEST_KEY` *(or your `cdk_live_...` credential when reading a live publish)*

**Interpreting the response**:
- Note that the post ID field returned by this `GET` endpoint is named **`id`** (not `postId`).
- Check overall status in `status` (e.g., `published`, `partial`, `failed`) and per-account status in `targets[].status`.
- **When using a test key (`cdk_test_`)**: After Step 5 completes, the post remains a draft and no platform post IDs appear—this is expected.
- **Retries and unknown outcomes**:
  - Only retry targets that are explicitly `failed` via `POST /api/agent/v1/posts/{postId}/targets/{targetId}/retry?lang=en`. **Do not build an automatic retry loop.**
  - If `errorMessage` is **`EXECUTION_OUTCOME_UNKNOWN`**, the platform outcome is uncertain. **You must manually check the target social platform first to confirm the post was not already published**; retrying without checking may create duplicate posts.

---

## Common Error Codes to Handle in n8n

- `400 POST_VALIDATION_FAILED` — Invalid request parameters. Inspect `error.details.issues[]`, where each item provides `path` (which field failed) and `message`.
- `401` — `API_KEY_INVALID`, `API_KEY_REVOKED`, `API_KEY_EXPIRED`, `API_KEYS_DISABLED`.
- `403` — `insufficient_scope` (check `requiredScope`), `API_KEY_WORKSPACE_MISMATCH`, `API_KEY_WORKSPACE_ACCESS_LOST`, or `API_TEST_KEY_NOT_ALLOWED` (returned when a `cdk_test_` key attempts to edit or delete a draft; create a new draft instead of calling `PATCH` during testing).
- `428 MAIN_DRAFT_IDEMPOTENCY_REQUIRED` — Invalid `Idempotency-Key` format.
- `AGENT_PUBLISH_SETTINGS_REQUIRED` — Missing required TikTok or YouTube publishing settings.
