# Announce GitHub Releases on X, LinkedIn, Bluesky and Discord Automatically

Publishing a GitHub release is a natural moment to tell people about it. With a small workflow, each release can create a social draft from the release notes, check it, and either wait for you or go out on its own.

You need a paid Content Distributor plan, because this uses the REST API.

---

## Before you start

1. Connect your X, LinkedIn, Bluesky or Discord accounts at [app.xingyuzhitong.com](https://app.xingyuzhitong.com).
2. Create an API key on the [developer settings page](https://app.xingyuzhitong.com/settings/developer). Start with a test key (`cdk_test_`): it creates real drafts, but its publish calls only run checks.
3. In your GitHub repository, open **Settings → Secrets and variables → Actions** and add:
   - a secret named `ZHITONG_API_KEY`
   - a variable named `SOCIAL_ACCOUNT_IDS`, for example `["id-1","id-2"]`

To find the account IDs:

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/accounts?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

---

## The workflow

Save this as `.github/workflows/announce-release.yml`:

```yaml
name: Announce release
on:
  release:
    types: [published]

jobs:
  announce:
    runs-on: ubuntu-latest
    env:
      API: https://app.xingyuzhitong.com/api/agent/v1
      ZHITONG_API_KEY: ${{ secrets.ZHITONG_API_KEY }}
      ACCOUNT_IDS: ${{ vars.SOCIAL_ACCOUNT_IDS }}
      TITLE: ${{ github.event.release.name || github.event.release.tag_name }}
      LINK: ${{ github.event.release.html_url }}
      RELEASE_ID: ${{ github.event.release.id }}
    steps:
      - name: Create draft
        run: |
          jq -n --arg text "$TITLE is out. $LINK" \
                --argjson ids "$ACCOUNT_IDS" \
                '{contentText: $text, platformTargets: $ids}' > draft.json
          curl -sS --fail-with-body "$API/drafts?lang=en" \
            -H "Authorization: Bearer $ZHITONG_API_KEY" \
            -H "Content-Type: application/json" \
            -H "Idempotency-Key: github-release-$RELEASE_ID" \
            -d @draft.json > result.json
          echo "POST_ID=$(jq -r .postId result.json)" >> "$GITHUB_ENV"

      - name: Check draft
        run: |
          curl -sS --fail-with-body "$API/posts/$POST_ID/publish?lang=en" \
            -H "Authorization: Bearer $ZHITONG_API_KEY" \
            -H "Content-Type: application/json" \
            -d '{"dryRun": true}' > check.json
          jq -r '.preflight[] | "\(.platform): \(.status) \(.reason // "")"' check.json
          jq -e 'all(.preflight[]; .status == "ready")' check.json
```

Release titles are passed as environment variables instead of being placed inside the script. That matters, because text inserted straight into a `run` block can be executed as code.

The idempotency key contains the release ID, so running the job again returns the same draft instead of making a second one.

---

## Review it, or let it go out

**Review first (recommended).** Stop here. The draft is waiting in your workbench, where you can improve the text and publish it.

**Fully automatic.** Switch to a live key and add one step:

```yaml
      - name: Publish
        run: |
          curl -sS --fail-with-body "$API/posts/$POST_ID/publish?lang=en" \
            -H "Authorization: Bearer $ZHITONG_API_KEY" \
            -H "Content-Type: application/json" \
            -d '{}'
```

---

## Practical notes

- A post with a link uses more X points than one without. If you release often, consider leaving X out of the automatic list.
- X allows 280 characters and Bluesky 300, so keep the automatic text short and put details in the release notes.
- Patch releases rarely need an announcement. Add `if: ${{ !github.event.release.prerelease }}` to the job to skip pre-releases.

**Links:** [Supported platforms](https://app.xingyuzhitong.com/product) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
