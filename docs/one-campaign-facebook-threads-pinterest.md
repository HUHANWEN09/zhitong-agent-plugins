# One Campaign, Three Posts: Facebook, Threads and Pinterest

You have one thing to announce, such as a sale, a new product or an open day. Facebook, Threads and Pinterest can all carry it, but the same post won't work on all three. This guide takes one campaign and shows what to write for each.

---

## People read these three differently

- **Facebook Page:** your followers already know you. Give them the details: what, when, how much.
- **Threads:** people are scrolling through conversations. Say one thing, like a person would.
- **Pinterest:** people are searching, often weeks before they buy. Write what they would type.

---

## The limits

| | Text | Images or video | Link |
|---|---|---|---|
| **Facebook Page** | 63,206 characters | 1 image or 1 video | In the text |
| **Threads** | 500 characters | Up to 10, mixed | In the text |
| **Pinterest** | 800, plus a title of up to 100 | 1 image or 1 video, required | Its own field |

A Facebook Page post takes one image here. If the campaign has five photos, put the strongest one on Facebook and all five on Threads.

---

## The same sale, written three ways

A pottery studio is selling its seconds for one weekend.

**Facebook**

> Our seconds sale is this weekend. About 80 mugs, bowls and plates with small glaze marks, all food safe, from $8. Saturday and Sunday, 10 to 4, at the studio. Cash and card. Parking is behind the building.

**Threads**

> We have 80 mugs that are perfectly good and slightly ugly. They're $8 this weekend. The ugly ones always go first.

**Pinterest**

> **Title:** Handmade Stoneware Mugs with a Speckled Glaze
> **Description:** Handmade stoneware mugs in cream and blue speckled glaze, thrown in small batches. Dishwasher safe, holds 12 oz.
> **Link:** the mugs page in your shop

The Pin doesn't mention the weekend. People may find it months later, so describe the product and link to a page that will still be there.

---

## Pinterest boards are separate accounts here

When you connect Pinterest, you choose which boards to use. Each one then appears as its own account. To post to another board, connect that board too.

If your Pinterest account has no boards yet, create one on Pinterest first.

---

## Send all three in one request

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish?lang=en" \
  -H "Authorization: Bearer $ZHITONG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Our seconds sale is this weekend. About 80 mugs, bowls and plates with small glaze marks, all food safe, from $8. Saturday and Sunday, 10 to 4, at the studio.",
    "accounts": ["Studio Page", "Studio Threads", "Mugs board"],
    "media": { "url": "https://example.com/mugs.jpg" },
    "platformOverrides": {
      "threads": {
        "contentText": "We have 80 mugs that are perfectly good and slightly ugly. They are $8 this weekend. The ugly ones always go first."
      },
      "pinterest": {
        "title": "Handmade Stoneware Mugs with a Speckled Glaze",
        "description": "Handmade stoneware mugs in cream and blue speckled glaze, thrown in small batches. Dishwasher safe, holds 12 oz.",
        "link": "https://example.com/shop/mugs"
      }
    },
    "scheduleAt": "2027-03-04T12:00:00-05:00",
    "dryRun": true
  }'
```

All accounts in one post share the same media. If Threads should get five photos and Facebook one, make two posts.

---

## Or ask an AI assistant

```text
We're running a seconds sale on March 6 and 7. Photo: [link]. Shop page: [link].
Write three versions: Facebook with all the details,
Threads short and a little funny, Pinterest about the mugs, not the sale.
Check them and show me all three. Schedule for Thursday noon, New York time,
after I approve.
```

---

## Common mistakes

- **Using a wide banner on Pinterest.** Tall images take up more of the screen there. Pinterest recommends [a 2:3 ratio](https://help.pinterest.com/en/business/article/pinterest-product-specs).
- **Linking a Pin to a page you'll delete.** Pins keep getting found. Dead links waste them.
- **Posting a Facebook text on Threads.** Anything over 500 characters is stopped by the check.

**Links:** [Workbench](https://app.xingyuzhitong.com) · [Schedule Instagram, Facebook, Threads and Pinterest](https://app.xingyuzhitong.com/guides/schedule-instagram-facebook-threads-pinterest-official-api) · [Different text for each platform](https://app.xingyuzhitong.com/guides/customize-titles-captions-hashtags-per-platform-account-overrides) · [Pricing](https://app.xingyuzhitong.com/pricing)
