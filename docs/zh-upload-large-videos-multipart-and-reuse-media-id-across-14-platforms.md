# 大视频只传一次，发到多个海外平台

2 GB 的视频传到九成，网断了，只好从头再来；换个平台，又得传一遍。其实都不必：分段上传可以接着传，传好的文件所有账号都能用。

---

## 选一种上传方式

| 你的文件 | 推荐做法 |
|---|---|
| 在电脑上，不想写代码 | 直接拖进[素材库](https://app.xingyuzhitong.com/media) |
| 已经在网上，有 HTTPS 直链 | 用链接导入 |
| 100 MB 以内，用脚本传 | 一次传完 |
| 超过 100 MB，用脚本传 | 分段上传 |

单个文件免费版最大 100 MB，付费版最大 4 GB。用 H.264 视频加 AAC 音频的 MP4，各平台最不容易出问题。

---

## 最省事：用命令行工具

付费版可以用[命令行工具](https://app.xingyuzhitong.com/guides/zh/single-file-cli-rest-api-social-scheduling)，它会自动切分大文件，某一段失败了就重传那一段：

```bash
node zhitong.mjs publish \
  --file ./launch-4k.mp4 \
  --text "The full walkthrough." \
  --accounts "My YouTube,My Vimeo" \
  --dry-run
```

---

## 用链接导入

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

curl -s "$API/media/import" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/launch.mp4"}'
```

如果状态是 `processing`，过一会儿用同样的请求再查一次。链接打开后必须就是文件本身，不能是带播放器的网页。只导入你有权使用的视频。

---

## 分段上传

下面这段 Python 能传任意大小的文件，断了会接着传：

```python
import os
import requests

API = "https://app.xingyuzhitong.com/api/agent/v1"
KEY = {"Authorization": f"Bearer {os.environ['ZHITONG_API_KEY']}"}
PATH = "launch-4k.mp4"

ticket = requests.post(f"{API}/media/upload-ticket", headers=KEY, timeout=60, json={
    "filename": os.path.basename(PATH),
    "mime": "video/mp4",
    "size": os.path.getsize(PATH),
    "multipart": True,
})
ticket.raise_for_status()
t = ticket.json()

def missing():
    r = requests.get(t["statusUrl"], timeout=60)
    r.raise_for_status()
    done = {p["partNumber"] for p in r.json()["receivedParts"]}
    return [n for n in range(1, t["parts"] + 1) if n not in done]

for attempt in range(5):
    todo = missing()
    if not todo:
        break
    with open(PATH, "rb") as f:
        for n in todo:
            f.seek((n - 1) * t["partBytes"])
            url = t["partUrlTemplate"].replace("{partNumber}", str(n))
            try:
                requests.put(url, data=f.read(t["partBytes"]), timeout=300).raise_for_status()
            except requests.RequestException as e:
                print("第", n, "段失败，稍后重传：", e)

done = requests.post(t["completeUrl"], timeout=300)
done.raise_for_status()
print("mediaId:", t["mediaId"])
```

- 除了最后一段，每段的大小必须正好等于 `partBytes`。
- 上传每一段不需要密钥，所以这些地址不要发给别人。
- 24 小时内要传完；一次传完的方式只有 15 分钟。
- 不想传了，向 `cancelUrl` 发一个 `DELETE`，占用的空间就会释放。

---

## 一个文件给所有账号用

传完会得到一个 `mediaId`。同一条内容可以选多个账号，也可以用在好几条内容里：

```json
{
  "contentText": "The full walkthrough.",
  "mediaIds": ["MEDIA_ID"],
  "platformTargets": ["YOUTUBE_ACCOUNT_ID", "VIMEO_ACCOUNT_ID"]
}
```

把它发到 `POST /drafts` 就行。以前传过的文件用 `GET /media` 查。草稿或排期还在用的文件不能删除。

---

## 一个文件不一定处处能用

能传 4 GB，不等于每个平台都收 4 GB。下面是我们能送到的几个常见上限：

| 平台 | 最大视频 |
|---|---|
| YouTube、Vimeo、TikTok | 4 GB，即我们的上传上限 |
| Facebook 主页 | 1.25 GB |
| Instagram | 300 MB |
| X、LinkedIn、Pinterest、Bluesky | 100 MB |
| Telegram | 50 MB |

所以要发最后三行的平台，最好另外准备一个小一点的版本。15 个平台的完整数字见[字数和文件大小速查表](https://app.xingyuzhitong.com/guides/zh/social-media-text-limits-and-media-specs-cheat-sheet)，预检也会告诉你哪些账号放不下这个文件。

**相关链接：** [素材库](https://app.xingyuzhitong.com/media) · [长视频和短视频分开发](https://app.xingyuzhitong.com/guides/zh/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
