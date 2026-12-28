# 用 Claude Code 把内容发到 YouTube、TikTok、Instagram 等海外平台

Claude Code 能写文案，但要真正发到 YouTube、TikTok，还得有一个能和平台打交道的工具。[Content Distributor by ZHITONG](https://app.xingyuzhitong.com) 就是干这个的：它是云端的 MCP 服务，通过官方接口发布到 15 个海外平台，你的电脑上除了 Claude Code，什么都不用装。

下面从零开始，一直做到排好第一条内容。

---

## 1. 连接社媒账号

在 [app.xingyuzhitong.com](https://app.xingyuzhitong.com) 注册，然后连上要用的账号。大多数平台会跳到它自己的登录页让你授权。少数平台方式不同：Telegram 是把机器人拉进频道，Discord 是填频道的 Webhook 地址。

免费版可以选两个平台、各接一个账号，每月 10 次投递，足够把流程走一遍。一条内容发到一个账号，算一次投递。

## 2. 在 Claude Code 里添加服务

```bash
claude mcp add --transport http content-distributor https://app.xingyuzhitong.com/api/agent/mcp
```

打开 Claude Code，输入 `/mcp`，选 `content-distributor` 并登录。不需要 API 密钥。

也可以装插件，里面带了使用说明。在 Claude Code 里输入：

```text
/plugin install content-distributor --marketplace HUHANWEN09/zhitong-agent-plugins
```

## 3. 看看连上了哪些账号

```text
列出我在 Content Distributor 里连接的账号，有没有需要处理的？
```

Claude 会调用 `list_accounts`，把能发的账号列出来。

## 4. 准备内容，先做预检

```text
用这个视频：https://example.com/demo.mp4
给 YouTube、TikTok、Instagram 和 X 准备一条内容。
- YouTube：标题写清楚，简介详细一点，公开，不是儿童内容
- TikTok 和 Instagram：短文案，配 3 个话题
- X：280 个字符以内
先做预检，把每个账号的结果告诉我，先不要发布。
```

这仍然是一条内容。每个账号自己的文案和设置写在 `accountOverrides` 里，视频只传一次。

预检会给每个账号一个状态：

| 状态 | 意思 |
|---|---|
| `ready` | 可以直接发 |
| `needs_settings` | 缺必填设置，比如 TikTok 的可见范围 |
| `needs_confirmation` | 有一件事要你先决定 |
| `blocked` | 现在发不了，会写明原因 |

## 5. 发布或排期

```text
可以，排到周四早上 9 点，纽约时间。
```

排好的内容由我们的服务器到点发布，关掉 Claude Code、关电脑都不影响。之后问一句「周四那条都发出去了吗」，就能看到每个平台的状态。

---

## 用之前要知道

- **你说「发布」，就等于同意了。**想先看一遍，要像第 4 步那样写明「先不要发布」。
- **TikTok 有两种发法。**可以直接公开，也可以先送到 TikTok 收件箱，由你在 App 里完成。
- **推广内容要声明。**视频是在推广自己的产品，或者收了赞助，告诉 Claude，它会填好 TikTok 或 YouTube 的声明。
- **X 用点数。**X 的接口本身收费，所以套餐里按月给点数。

**相关链接：**[支持的平台](https://app.xingyuzhitong.com/product) · [开发者文档](https://app.xingyuzhitong.com/developers) · [套餐价格](https://app.xingyuzhitong.com/pricing)
