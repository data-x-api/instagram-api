# Instagram 数据 API · 不用 Meta 应用：账号、帖子和 Reels、评论、粉丝、话题

简体中文 | [English](README.md)

不用注册 Meta 应用，也不用 Instagram 账号。用代码或 AI 取任意公开账号的资料、帖子和 Reels，导出评论，按话题和地点取帖子。21 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-instagram-api) Key 都能调，按次付费，$0.0011 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 90 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-instagram-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-instagram-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 查一个账号的粉丝数和简介 | [`instagram.users.get`](https://dataxapi.com/zh/apis/instagram/users/get/?ref=gh-instagram-api) | $0.0011 一次 |  |
| 取一个账号的帖子和 Reels | [`instagram.users.posts.list`](https://dataxapi.com/zh/apis/instagram/users/posts/list/?ref=gh-instagram-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/export-instagram-posts-and-comments.md) |
| 导出一条帖子的评论 | [`instagram.posts.comments.list`](https://dataxapi.com/zh/apis/instagram/posts/comments/list/?ref=gh-instagram-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/export-instagram-posts-and-comments.md) |
| 按关键词搜 Reels | [`instagram.reels.search`](https://dataxapi.com/zh/apis/instagram/reels/search/?ref=gh-instagram-api) | $0.002 一次 |  |
| 取一个话题下的帖子 | [`instagram.hashtags.posts.list`](https://dataxapi.com/zh/apis/instagram/hashtags/posts/list/?ref=gh-instagram-api) | $0.002 一次 |  |
| 取视频的字幕 | [`instagram.posts.transcript.get`](https://dataxapi.com/zh/apis/instagram/posts/transcript/get/?ref=gh-instagram-api) | $0.002 一次 |  |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-instagram-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 取 @nasa 最近 24 条帖子，按点赞从多到少排，再读第一条的评论

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [Instagram 评论导出](https://dataxapi.com/zh/tools/instagram-comment-export/?ref=gh-instagram-api)：前 100 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-instagram-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-instagram-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# Instagram 用户帖子：$0.002 一次
curl -G "https://api.dataxapi.com/v1/instagram/users/posts/list" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'username=nasa'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.instagram.users.posts.list(username="nasa")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py nasa` |

## 真实返回长什么样

2026-12-25 真跑的一次 Instagram 用户帖子（`instagram.users.posts.list`，`username=nasa`），返回 12 条，花了 $0.002。其中几条：

| 内容 | 发布 | 点赞 | 评论 |
|---|---|---:|---:|
| The Nancy Grace Roman Space Telescope’s first images are here! Scroll th… | 2026-12-07 | 1,512,314 | 7103 |
| A holiday herald 🪽 This star-forming region is nicknamed the "Snow Angel… | 2026-12-24 | 30,579 | 163 |
| Teamwork on display between Earth and the crew 250 miles up. During toda… | 2026-12-24 | 5590 | 47 |
| Warning: Objects in the sky may appear closer tonight 🌕 The final full m… | 2026-12-24 | 94,740 | 506 |
| Need a little Moon Joy to light up your night? Look up tonight, Dec. 23,… | 2026-12-23 | 387,961 | 958 |

每条带的字段：`id`、`url`、`type`、`text`、`published_at`、`author.id`、`author.username`、`author.name`、`author.avatar_url`、`author.verified`、`metrics.likes`、`metrics.comments`、`images`、`metrics.views`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 21 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 账号 | [Instagram 用户资料](https://dataxapi.com/zh/apis/instagram/users/get/?ref=gh-instagram-api) | 按账号名取 Instagram 用户资料：显示名、简介、粉丝数、关注数、是否认证、是否私密，主页上的网站和链接。 | $0.0011 一次 | `instagram.users.get` |
| 账号 | [Instagram 用户帖子](https://dataxapi.com/zh/apis/instagram/users/posts/list/?ref=gh-instagram-api) | 按账号名取一页 Instagram 用户发布的帖子，每页 12 条，可只要 Reels：文案、点赞评论播放数、发布时间、图片和视频地址，联名帖的其他作者。 | $0.002 一次 | `instagram.users.posts.list` |
| 账号 | [Instagram 用户搜索](https://dataxapi.com/zh/apis/instagram/users/search/?ref=gh-instagram-api) | 按关键词搜索 Instagram 账号，一次约 50 个，不翻页：账号名、显示名、头像、是否认证、是否私密。 | $0.004 一次 | `instagram.users.search` |
| 账号 | [Instagram 用户被标记的帖子](https://dataxapi.com/zh/apis/instagram/users/tagged_posts/list/?ref=gh-instagram-api) | 按账号名取一页别人发的、标记（@ 圈出）了这个 Instagram 账号的帖子，即主页上“被标记”一栏：文案、发帖人、点赞评论数、Reels 的播放数和时长、发布时间、话题标签。一页约 20 条，可往后翻。 | $0.003 一次 | `instagram.users.tagged_posts.list` |
| 账号 | [Instagram 用户快拍](https://dataxapi.com/zh/apis/instagram/users/stories/list/?ref=gh-instagram-api) | 按账号名取一个 Instagram 账号现在挂着的全部快拍（Stories），一次给全：发布时间、图片、视频地址和时长。快拍 24 小时后消失，没有文案和互动数。 | $0.004 一次 | `instagram.users.stories.list` |
| 账号 | [Instagram 相似账号](https://dataxapi.com/zh/apis/instagram/users/related/?ref=gh-instagram-api) | 按账号名取 Instagram 推荐的相似账号，一次约 50 个，不翻页：账号名、显示名、头像、是否认证、是否私密。 | $0.003 一次 | `instagram.users.related` |
| 账号 | [Instagram 粉丝列表](https://dataxapi.com/zh/apis/instagram/users/followers/list/?ref=gh-instagram-api) | 按账号名取关注这个 Instagram 账号的一部分账号，一次约 50 个，不翻页，取不到全部粉丝：账号名、显示名、头像、是否认证、是否私密。给哪些粉丝由 Instagram 决定。 | $0.003 一次 | `instagram.users.followers.list` |
| 账号 | [Instagram 关注列表](https://dataxapi.com/zh/apis/instagram/users/following/list/?ref=gh-instagram-api) | 按账号名取这个 Instagram 账号关注的账号，一次给出，不翻页（实测关注 91 个的给全了 91 个，另一个给了 196 个）：账号名、显示名、头像、是否认证、是否私密。 | $0.003 一次 | `instagram.users.following.list` |
| 账号 | [Instagram 账号注册时间和改名次数](https://dataxapi.com/zh/apis/instagram/users/history/get/?ref=gh-instagram-api) | 用用户名查 Instagram 账号是哪年哪月注册的、所在国家，以及改过几次名。 | $0.0015 一次 | `instagram.users.history.get` |
| 账号 | [Instagram 批量账号资料](https://dataxapi.com/zh/apis/instagram/users/batch/get/?ref=gh-instagram-api) | 一次查最多 20 个账号，逐个标明结果。只按成功的不同账号收费，有单次最低价。部分资料可能沿用两小时内的记录。 | 每条 $0.00115，一次最多 $0.023 | `instagram.users.batch.get` |
| 内容 | [Instagram 帖子评论](https://dataxapi.com/zh/apis/instagram/posts/comments/list/?ref=gh-instagram-api) | 按帖子短码或链接取一页 Instagram 评论，每页约 15 条，最新在前：正文、评论者、点赞数、发布时间。 | $0.002 一次 | `instagram.posts.comments.list` |
| 内容 | [Instagram 视频字幕](https://dataxapi.com/zh/apis/instagram/posts/transcript/get/?ref=gh-instagram-api) | 按帖子短码或链接取 Instagram Reel 或视频帖里说的话，全文；只支持两分钟以内的视频。 | $0.002 一次 | `instagram.posts.transcript.get` |
| 内容 | [Instagram 帖子详情](https://dataxapi.com/zh/apis/instagram/posts/get/?ref=gh-instagram-api) | 按帖子短码或链接取一条 Instagram 帖子或 Reel：文案、作者、点赞评论播放数、图片和视频地址。 | $0.002 一次 | `instagram.posts.get` |
| 内容 | [Instagram 帖子点赞用户](https://dataxapi.com/zh/apis/instagram/posts/likers/list/?ref=gh-instagram-api) | 按帖子短码或链接取给一条 Instagram 帖子点过赞的账号，一次最多约 2000 个，不翻页：账号名、显示名、头像、是否认证、是否私密。 | $0.002 一次 | `instagram.posts.likers.list` |
| 内容 | [Instagram 视频和图片下载地址](https://dataxapi.com/zh/apis/instagram/posts/media/get/?ref=gh-instagram-api) | 给一条 Instagram 帖子或 Reel 的短码或链接，返回它的全部文件地址：视频和它的封面图，多图帖里的每张图片和每段视频（按顺序编号），带宽高和过期时间；过期了再调一次即可。 | $0.002 一次 | `instagram.posts.media.get` |
| Reels | [Instagram Reels 搜索](https://dataxapi.com/zh/apis/instagram/reels/search/?ref=gh-instagram-api) | 按关键词搜 Instagram Reels 短视频，一次约 10 条，不翻页：文案、点赞数、评论数、发布时间、时长、封面、话题标签和作者账号名。 | $0.002 一次 | `instagram.reels.search` |
| 话题标签 | [Instagram 话题帖子](https://dataxapi.com/zh/apis/instagram/hashtags/posts/list/?ref=gh-instagram-api) | 按话题名取一页带这个话题的 Instagram 帖子，每页约 15 条，新帖和较早的热帖都有：文案、作者编号、点赞评论数、发布时间、图片。 | $0.002 一次 | `instagram.hashtags.posts.list` |
| 话题标签 | [Instagram 话题帖子搜索（按时间）](https://dataxapi.com/zh/apis/instagram/hashtags/search/?ref=gh-instagram-api) | 按话题搜 Instagram 帖子和 Reels，可只看最近一天、一周、一月或一年：文案、作者、点赞和评论数。 | $0.0025 一次 | `instagram.hashtags.search` |
| 评论 | [Instagram 评论回复](https://dataxapi.com/zh/apis/instagram/comments/replies/list/?ref=gh-instagram-api) | 按评论编号和它所在的帖子短码取一页回复：正文、回复者、发布时间。 | $0.002 一次 | `instagram.comments.replies.list` |
| 地点 | [Instagram 地点详情](https://dataxapi.com/zh/apis/instagram/locations/get/?ref=gh-instagram-api) | 按地点编号或地点页链接取一个 Instagram 地点（地点页，汇集了标记在这里的帖子）：名称、类别、经纬度、标记在这里的帖子数。 | $0.002 一次 | `instagram.locations.get` |
| 地点 | [Instagram 地点下的帖子](https://dataxapi.com/zh/apis/instagram/locations/posts/list/?ref=gh-instagram-api) | 按地点编号或地点页链接取一页标记在这个 Instagram 地点的帖子，可按热门或最新排：文案、发帖人、点赞评论数、发布时间、图片、Reels 视频地址、话题标签、帖子标记的具体地点。最新排一页约 60 条，热门约 25 条，可往后翻。 | $0.002 一次 | `instagram.locations.posts.list` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：取 @nasa 最近 24 条帖子，按点赞从多到少排，再读第一条的评论。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### Instagram 数据怎么采集？官方 API、Meta 内容库、爬虫、数据接口怎么选

5 种办法，看你要谁的数据、要多少：自己的专业账号（商家或创作者）用 Instagram 官方 API；做学术研究可以申请 Meta 内容库；别人的公开帖子、评论、用户和 Reels，几十条以内手动看，量大、要定期取，就自己写爬虫或用数据接口。用 DataXAPI，一个账号的帖子一页 12 条 $0.002，一页约 15 条评论 $0.002，不用你的 Instagram 账号。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/how-to-collect-instagram-data/?ref=gh-instagram-api

### Instagram API 多少钱：官方接口收不收费，每 1,000 条帖子、评论、账号资料逐家对比

Meta 的文档没给 Instagram 官方接口标价，但读别人的账号每个应用用户每小时最多 200 次：Business Discovery 只查专业账号、只给数字，话题搜索 7 天内最多 30 个话题、要过审核。用 DataXAPI，一个账号的 1,000 条帖子约 $0.168，1,000 条评论约 $0.134，1,000 个账号资料 $1.1，不用 Meta 应用，也不用订阅。其他几家公开的价格，每 1,000 条帖子约 €0.60 到 $2.7，每 1,000 个账号资料 $1.3 到 $6.67，看套餐和额度用不用得满（2026-12-04 读取各家价格页）。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/instagram-api-pricing-per-1000-posts-comments-profiles/?ref=gh-instagram-api

### 怎么查一个 TikTok、Instagram 账号是哪国的、哪年注册的

用 DataXAPI 传用户名就能查：TikTok 返回账号登记的地区代码，每次 $0.0025；Instagram 返回注册年月、所在国家和改过几次名，每次 $0.0015。适合合作前核对达人、筛掉买来的号。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/tiktok-instagram-account-country-and-age/?ref=gh-instagram-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯 Instagram 账号和帖子，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 25282316053e765a、价格版本 196；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-instagram-api) 为准。</sub>
