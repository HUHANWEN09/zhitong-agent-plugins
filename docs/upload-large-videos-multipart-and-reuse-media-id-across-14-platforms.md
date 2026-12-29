# Upload a Large Video Once and Post It to Many Platforms

A 2 GB video on hotel Wi-Fi: at 90 percent the connection drops, and you start over. Then you do it again for the next platform. Neither is necessary. Upload the file once, in pieces that can resume, and use it for every account.

---

## Pick a way to upload

| Your file | Best way |
|---|---|
| On your computer, and you'd rather not write code | Drag it into the [media library](https://app.xingyuzhitong.com/media) |
| Already online at a direct HTTPS link | Import it by link |
| Up to 100 MB, from a script | One upload request |
| Over 100 MB, from a script | Upload in parts |

Files can be up to 100 MB on Free and 4 GB on paid plans. MP4 with H.264 video and AAC audio is the safest choice across platforms.

---

## The short way: let the command-line tool do it

On paid plans, the [CLI](https://app.xingyuzhitong.com/guides/single-file-cli-rest-api-social-scheduling) splits large files for you and sends a part again if it fails:

```bash
node zhitong.mjs publish \
  --file ./launch-4k.mp4 \
  --text "The full walkthrough." \
  --accounts "My YouTube,My Vimeo" \
  --dry-run
```

---

## Import from a link

```bash
API=https://app.xingyuzhitong.com/api/agent/v1

curl -s "$API/media/import?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/launch.mp4"}'
```

If the status is `processing`, send the same request again a little later. The link has to open the file itself, not a page with a player on it. Only import videos you have the right to use.

---

## Upload in parts

This Python script uploads a file of any size and picks up where it stopped:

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
                print("Part", n, "failed, will try again:", e)

done = requests.post(t["completeUrl"], timeout=300)
done.raise_for_status()
print("mediaId:", t["mediaId"])
```

- Every part must be exactly `partBytes` long, except the last one.
- The part addresses don't need your API key, so don't share them.
- You have 24 hours to finish. A single-request upload has 15 minutes.
- Changed your mind? Send `DELETE` to `cancelUrl` to free the space.

---

## Use one file for every account

The upload gives you a `mediaId`. Use it in one post with several accounts, or in several posts:

```json
{
  "contentText": "The full walkthrough.",
  "mediaIds": ["MEDIA_ID"],
  "platformTargets": ["YOUTUBE_ACCOUNT_ID", "VIMEO_ACCOUNT_ID"]
}
```

Send that to `POST /drafts`. You can find older files again with `GET /media`. A file that a draft or scheduled post still needs can't be deleted.

---

## One file doesn't fit everywhere

Uploading 4 GB doesn't mean every platform accepts it. Some common limits for what we can deliver:

| Platform | Largest video |
|---|---|
| YouTube, Vimeo, TikTok | 4 GB, our upload limit |
| Facebook Pages | 1.25 GB |
| Instagram | 300 MB |
| X, LinkedIn, Pinterest, Bluesky | 100 MB |
| Telegram | 50 MB |

So prepare a smaller copy for the last three rows. The [limits cheat sheet](https://app.xingyuzhitong.com/guides/social-media-text-limits-and-media-specs-cheat-sheet) covers all 15 platforms, and a dry run tells you which accounts won't take the file.

**Links:** [Media library](https://app.xingyuzhitong.com/media) · [Long and short video versions](https://app.xingyuzhitong.com/guides/distribute-long-and-short-videos-youtube-vimeo-tiktok-instagram) · [Developer docs](https://app.xingyuzhitong.com/developers) · [Pricing](https://app.xingyuzhitong.com/pricing)
