# GitHub 发版后自动同步到 X、LinkedIn、Bluesky 和 Discord

在 GitHub 上发新版，正好也是告诉用户的时候。加一个小工作流，每次发版就会自动生成一条社媒草稿并做好预检，之后可以等你来看，也可以直接发出去。

这里用的是 REST API，需要付费版。

---

## 准备工作

1. 在 [app.xingyuzhitong.com](https://app.xingyuzhitong.com) 连好 X、LinkedIn、Bluesky 或 Discord 账号。
2. 在[开发者接入页](https://app.xingyuzhitong.com/settings/developer)创建 API 密钥。建议先用测试密钥（`cdk_test_` 开头）：它会建真实草稿，但调用发布时只做检查。
3. 打开 GitHub 仓库的 **Settings → Secrets and variables → Actions**，添加：
   - 一个 secret，名称 `ZHITONG_API_KEY`
   - 一个 variable，名称 `SOCIAL_ACCOUNT_IDS`，内容例如 `["编号1","编号2"]`

账号编号这样查：

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/accounts" \
  -H "Authorization: Bearer $ZHITONG_API_KEY"
```

---

## 工作流

保存为 `.github/workflows/announce-release.yml`：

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
          jq -n --arg text "$TITLE 发布了：$LINK" \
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

版本标题是通过环境变量传进去的，没有直接拼在脚本里。这一点很重要：直接写进 `run` 的文字，有可能被当成命令执行。

幂等键里带了这次发版的编号，所以重跑任务拿到的还是同一条草稿，不会多建一条。

---

## 自己看过再发，还是全自动

**先看再发（推荐）。**到这里就可以了。草稿已经在工作台里，改好文案再发布。

**全自动。**换成正式密钥，再加一步：

```yaml
      - name: Publish
        run: |
          curl -sS --fail-with-body "$API/posts/$POST_ID/publish?lang=en" \
            -H "Authorization: Bearer $ZHITONG_API_KEY" \
            -H "Content-Type: application/json" \
            -d '{}'
```

---

## 几点经验

- X 上带链接的内容更耗点数。发版频繁的话，可以不把 X 放进自动名单。
- X 限 280 个字符，Bluesky 限 300 个，自动生成的文案要短，细节留给发版说明。
- 修小问题的版本通常不用公告。给任务加上 `if: ${{ !github.event.release.prerelease }}`，可以跳过预发布版本。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
