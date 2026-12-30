# 一个活动发 Facebook、Threads 和 Pinterest，三条分别怎么写

要宣传一件事，比如打折、上新或者开放日，Facebook、Threads 和 Pinterest 都能发。但同一段文字放到三个地方，效果都不好。这篇用一个例子，讲三条分别怎么写。

---

## 三个地方的人，看东西的方式不一样

- **Facebook 主页：** 粉丝已经认识你，把细节给全：什么事、哪天、多少钱。
- **Threads：** 大家在刷聊天，只说一件事，说得像个人。
- **Pinterest：** 大家在搜东西，常常是买之前好几周。写他们会搜的词。

---

## 各自的限制

| | 文字 | 图片或视频 | 链接 |
|---|---|---|---|
| **Facebook 主页** | 63,206 字符 | 1 张图或 1 个视频 | 写在正文里 |
| **Threads** | 500 字符 | 最多 10 个，可以混放 | 写在正文里 |
| **Pinterest** | 描述 800，标题 100 | 1 张图或 1 个视频，必须有 | 单独一栏 |

Facebook 主页的帖子在这里只能带一张图。活动有五张照片，就挑最好的一张给 Facebook，五张都放到 Threads。

---

## 同一场特卖，写成三条

一家陶艺工作室，周末低价卖有小瑕疵的杯碗。

**Facebook**

> Our seconds sale is this weekend. About 80 mugs, bowls and plates with small glaze marks, all food safe, from $8. Saturday and Sunday, 10 to 4, at the studio. Cash and card. Parking is behind the building.

时间、价格、付款方式、停车位置都写上，看完就能出门。

**Threads**

> We have 80 mugs that are perfectly good and slightly ugly. They're $8 this weekend. The ugly ones always go first.

只说一件事：有 80 个能用但有点丑的杯子，8 美元一个。

**Pinterest**

> **标题：** Handmade Stoneware Mugs with a Speckled Glaze
> **描述：** Handmade stoneware mugs in cream and blue speckled glaze, thrown in small batches. Dishwasher safe, holds 12 oz.
> **链接：** 商店里的杯子页面

这条没提周末特卖。别人可能几个月后才搜到它，所以要写产品本身，链接也要指向一直都在的页面。

---

## 在这里，每个 Pinterest 画板算一个账号

连接 Pinterest 时，要选用哪些画板，选中的每个画板都会显示成一个账号。想发到另一个画板，就把那个画板也连上。

如果 Pinterest 账号里还没有画板，先去 Pinterest 建一个。

---

## 一次请求发三条

```bash
curl -s "https://app.xingyuzhitong.com/api/agent/v1/publish" \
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

一条内容里的所有账号共用同一组素材。想让 Threads 带五张、Facebook 带一张，就建两条。

---

## 或者交给 AI

```text
我们 3 月 6 日、7 日有一场瑕疵品特卖。照片：[链接]，商店页面：[链接]。
写三个英文版本：Facebook 把细节写全，
Threads 短一点、俏皮一点，Pinterest 只写杯子，不写特卖。
预检后把三条都给我看，我同意了再排到周四中午 12 点，纽约时间。
```

---

## 常见错误

- **Pinterest 用横幅图。** 那里竖图占的屏幕更大，官方建议[2:3 的比例](https://help.pinterest.com/en/business/article/pinterest-product-specs)。
- **链接指向活动结束就删的页面。** Pin 会一直被搜到，链接失效就白费了。
- **把 Facebook 的长文原样发到 Threads。** 超过 500 字符，预检就会拦下。

**相关链接：** [网页工作台](https://app.xingyuzhitong.com) · [Instagram、Facebook、Threads 和 Pinterest 一起排期](https://app.xingyuzhitong.com/guides/zh/schedule-instagram-facebook-threads-pinterest-official-api) · [给每个平台写不同的文案](https://app.xingyuzhitong.com/guides/zh/customize-titles-captions-hashtags-per-platform-account-overrides) · [套餐价格](https://app.xingyuzhitong.com/pricing)
