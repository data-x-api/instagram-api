# Instagram 数据接口（Instagram API）：账号、帖子和 Reels、评论、话题

**Instagram API · Instagram profile · Instagram posts and reels · Instagram comments**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-instagram-api) 的Instagram接口说明和能直接跑的脚本：21 个接口，一把 Key，按次付费，$0.0011 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-instagram-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-instagram-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 21 个接口

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Instagram 评论回复](https://dataxapi.com/zh/apis/instagram/comments/replies/list/?ref=gh-instagram-api) | 按评论编号和它所在的帖子短码取一页回复：正文、回复者、发布时间。 | $0.002 一次 | `instagram.comments.replies.list` |

### 话题标签

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Instagram 话题帖子](https://dataxapi.com/zh/apis/instagram/hashtags/posts/list/?ref=gh-instagram-api) | 按话题名取一页带这个话题的 Instagram 帖子，每页约 15 条，新帖和较早的热帖都有：文案、作者编号、点赞评论数、发布时间、图片。 | $0.002 一次 | `instagram.hashtags.posts.list` |
| [Instagram 话题帖子搜索（按时间）](https://dataxapi.com/zh/apis/instagram/hashtags/search/?ref=gh-instagram-api) | 按话题搜 Instagram 帖子和 Reels，可只看最近一天、一周、一月或一年：文案、作者、点赞和评论数。 | $0.0025 一次 | `instagram.hashtags.search` |

### 内容

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Instagram 帖子评论](https://dataxapi.com/zh/apis/instagram/posts/comments/list/?ref=gh-instagram-api) | 按帖子短码或链接取一页 Instagram 评论，每页约 15 条，最新在前：正文、评论者、点赞数、发布时间。 | $0.002 一次 | `instagram.posts.comments.list` |
| [Instagram 帖子详情](https://dataxapi.com/zh/apis/instagram/posts/get/?ref=gh-instagram-api) | 按帖子短码或链接取一条 Instagram 帖子或 Reel：文案、作者、点赞评论播放数、图片和视频地址。 | $0.002 一次 | `instagram.posts.get` |
| [Instagram 视频字幕](https://dataxapi.com/zh/apis/instagram/posts/transcript/get/?ref=gh-instagram-api) | 按帖子短码或链接取 Instagram Reel 或视频帖里说的话，全文；只支持两分钟以内的视频。 | $0.002 一次 | `instagram.posts.transcript.get` |
| [Instagram 帖子点赞用户](https://dataxapi.com/zh/apis/instagram/posts/likers/list/?ref=gh-instagram-api) | 按帖子短码或链接取给一条 Instagram 帖子点过赞的账号，一次最多约 2000 个，不翻页：账号名、显示名、头像、是否认证、是否私密。 | $0.002 一次 | `instagram.posts.likers.list` |
| [Instagram 视频和图片下载地址](https://dataxapi.com/zh/apis/instagram/posts/media/get/?ref=gh-instagram-api) | 给一条 Instagram 帖子或 Reel 的短码或链接，返回它的全部文件地址：视频和它的封面图，多图帖里的每张图片和每段视频（按顺序编号），带宽高和过期时间；过期了再调一次即可。 | $0.002 一次 | `instagram.posts.media.get` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Instagram 用户资料](https://dataxapi.com/zh/apis/instagram/users/get/?ref=gh-instagram-api) | 按账号名取 Instagram 用户资料：显示名、简介、粉丝数、关注数、是否认证、是否私密，主页上的网站和链接。 | $0.0011 一次 | `instagram.users.get` |
| [Instagram 用户帖子](https://dataxapi.com/zh/apis/instagram/users/posts/list/?ref=gh-instagram-api) | 按账号名取一页 Instagram 用户发布的帖子，每页 12 条，可只要 Reels：文案、点赞评论播放数、发布时间、图片和视频地址，联名帖的其他作者。 | $0.002 一次 | `instagram.users.posts.list` |
| [Instagram 用户搜索](https://dataxapi.com/zh/apis/instagram/users/search/?ref=gh-instagram-api) | 按关键词搜索 Instagram 账号，一次约 50 个，不翻页：账号名、显示名、头像、是否认证、是否私密。 | $0.004 一次 | `instagram.users.search` |
| [Instagram 用户被标记的帖子](https://dataxapi.com/zh/apis/instagram/users/tagged_posts/list/?ref=gh-instagram-api) | 按账号名取一页别人发的、标记（@ 圈出）了这个 Instagram 账号的帖子，即主页上“被标记”一栏：文案、发帖人、点赞评论数、Reels 的播放数和时长、发布时间、话题标签。一页约 20 条，可往后翻。 | $0.003 一次 | `instagram.users.tagged_posts.list` |
| [Instagram 用户快拍](https://dataxapi.com/zh/apis/instagram/users/stories/list/?ref=gh-instagram-api) | 按账号名取一个 Instagram 账号现在挂着的全部快拍（Stories），一次给全：发布时间、图片、视频地址和时长。快拍 24 小时后消失，没有文案和互动数。 | $0.004 一次 | `instagram.users.stories.list` |
| [Instagram 相似账号](https://dataxapi.com/zh/apis/instagram/users/related/?ref=gh-instagram-api) | 按账号名取 Instagram 推荐的相似账号，一次约 50 个，不翻页：账号名、显示名、头像、是否认证、是否私密。 | $0.003 一次 | `instagram.users.related` |
| [Instagram 粉丝列表](https://dataxapi.com/zh/apis/instagram/users/followers/list/?ref=gh-instagram-api) | 按账号名取关注这个 Instagram 账号的一部分账号，一次约 50 个，不翻页，取不到全部粉丝：账号名、显示名、头像、是否认证、是否私密。给哪些粉丝由 Instagram 决定。 | $0.003 一次 | `instagram.users.followers.list` |
| [Instagram 关注列表](https://dataxapi.com/zh/apis/instagram/users/following/list/?ref=gh-instagram-api) | 按账号名取这个 Instagram 账号关注的账号，一次给出，不翻页（实测关注 91 个的给全了 91 个，另一个给了 196 个）：账号名、显示名、头像、是否认证、是否私密。 | $0.003 一次 | `instagram.users.following.list` |
| [Instagram 账号注册时间和改名次数](https://dataxapi.com/zh/apis/instagram/users/history/get/?ref=gh-instagram-api) | 用用户名查 Instagram 账号是哪年哪月注册的、所在国家，以及改过几次名。 | $0.0015 一次 | `instagram.users.history.get` |
| [Instagram 批量账号资料](https://dataxapi.com/zh/apis/instagram/users/batch/get/?ref=gh-instagram-api) | 一次查最多 20 个账号，逐个标明结果。只按成功的不同账号收费，有单次最低价。部分资料可能沿用两小时内的记录。 | 每条 $0.00115，一次最多 $0.023 | `instagram.users.batch.get` |

### reels

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Instagram Reels 搜索](https://dataxapi.com/zh/apis/instagram/reels/search/?ref=gh-instagram-api) | 按关键词搜 Instagram Reels 短视频，一次约 10 条，不翻页：文案、点赞数、评论数、发布时间、时长、封面、话题标签和作者账号名。 | $0.002 一次 | `instagram.reels.search` |

### locations

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Instagram 地点详情](https://dataxapi.com/zh/apis/instagram/locations/get/?ref=gh-instagram-api) | 按地点编号或地点页链接取一个 Instagram 地点（地点页，汇集了标记在这里的帖子）：名称、类别、经纬度、标记在这里的帖子数。 | $0.002 一次 | `instagram.locations.get` |
| [Instagram 地点下的帖子](https://dataxapi.com/zh/apis/instagram/locations/posts/list/?ref=gh-instagram-api) | 按地点编号或地点页链接取一页标记在这个 Instagram 地点的帖子，可按热门或最新排：文案、发帖人、点赞评论数、发布时间、图片、Reels 视频地址、话题标签、帖子标记的具体地点。最新排一页约 60 条，热门约 25 条，可往后翻。 | $0.002 一次 | `instagram.locations.posts.list` |

## 真实返回长什么样

**Instagram 用户帖子**（`instagram.users.posts.list`，参数 `{"username":"nasa"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "video",
        "text": "…",
        "published_at": "2026-10-24T04:02:49.000Z",
        "author": {
          "id": "…",
          "username": "…",
          "name": "…",
          "avatar_url": "https://example.com/…",
          "verified": true
        },
        "metrics": {
          "likes": 2630,
          "comments": 65,
          "views": 70166
        },
        "images": [
          "https://example.com/…"
        ]
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-11-01T09:42:13.000Z",
    "has_more": true,
    "returned": 12
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-instagram-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/instagram/users/posts/list" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'username=nasa'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py nasa` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯 Instagram 账号和帖子，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Instagram API from DataXAPI reads public Instagram profiles, their posts, reels and followers, the comments under a post, and posts by hashtag or location as JSON. There are 21 endpoints from $0.0011 a call, and you need no Instagram account or Meta app. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-instagram-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-instagram-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-instagram-api)

### All 21 endpoints

#### Posts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Instagram post comments](https://dataxapi.com/apis/instagram/posts/comments/list/?ref=gh-instagram-api) | Get a page of comments on an Instagram post or reel by shortcode or link, about 15 a page, newest first: text, commenter, likes, time posted. | $0.002 a call | `instagram.posts.comments.list` |
| [Instagram post detail](https://dataxapi.com/apis/instagram/posts/get/?ref=gh-instagram-api) | Get one Instagram post or reel by shortcode or link: caption, author, like, comment and play counts, and image and video addresses. | $0.002 a call | `instagram.posts.get` |
| [Instagram video transcript](https://dataxapi.com/apis/instagram/posts/transcript/get/?ref=gh-instagram-api) | Get what is said in an Instagram reel or video post by shortcode or link, as one text; videos up to two minutes long. | $0.002 a call | `instagram.posts.transcript.get` |
| [Instagram post likers](https://dataxapi.com/apis/instagram/posts/likers/list/?ref=gh-instagram-api) | Get the accounts that liked an Instagram post, by shortcode or link, up to about 2,000 in one answer and no further pages: handle, name, avatar, verification, whether it is private. | $0.002 a call | `instagram.posts.likers.list` |
| [Instagram video and photo downloader](https://dataxapi.com/apis/instagram/posts/media/get/?ref=gh-instagram-api) | Give an Instagram post or reel by shortcode or link and get the address of every file it has: the video and its still, or each picture and video of a carousel, numbered in order, with width, height and when each address expires; once they have, another call gives new ones. | $0.002 a call | `instagram.posts.media.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Instagram user profile](https://dataxapi.com/apis/instagram/users/get/?ref=gh-instagram-api) | Get an Instagram user's profile by handle: name, bio, follower and following counts, verification, whether it is private, and the website and links the profile gives. | $0.0011 a call | `instagram.users.get` |
| [Instagram user posts](https://dataxapi.com/apis/instagram/users/posts/list/?ref=gh-instagram-api) | Get a page of what an Instagram user posted, by handle, 12 a page, or its reels only: caption, like, comment and play counts, time posted, image and video addresses, and the other authors of a collab post. | $0.002 a call | `instagram.users.posts.list` |
| [Instagram user search](https://dataxapi.com/apis/instagram/users/search/?ref=gh-instagram-api) | Search Instagram accounts by keyword, about 50 in one answer and no further pages: handle, name, avatar, verification, whether it is private. | $0.004 a call | `instagram.users.search` |
| [Instagram tagged posts](https://dataxapi.com/apis/instagram/users/tagged_posts/list/?ref=gh-instagram-api) | Get a page of the posts others published that tag an Instagram account, its profile's Tagged tab, by handle: caption, poster, likes and comments, a reel's plays and length, time posted, hashtags. About 20 a page, with more pages behind a cursor. | $0.003 a call | `instagram.users.tagged_posts.list` |
| [Instagram user stories](https://dataxapi.com/apis/instagram/users/stories/list/?ref=gh-instagram-api) | Get every story an Instagram account has up now, by handle, in one answer: time posted, picture, video address and length. Stories go after 24 hours and carry no caption or counts. | $0.004 a call | `instagram.users.stories.list` |
| [Instagram similar accounts](https://dataxapi.com/apis/instagram/users/related/?ref=gh-instagram-api) | Get the accounts Instagram suggests as similar to one account, by handle, about 50 in one answer and no further pages: handle, name, avatar, verification, whether it is private. | $0.003 a call | `instagram.users.related` |
| [Instagram followers](https://dataxapi.com/apis/instagram/users/followers/list/?ref=gh-instagram-api) | Get some of the accounts that follow an Instagram account, by handle, about 50 in one answer and no further pages, never the whole list: handle, name, avatar, verification, whether it is private. Which followers come is Instagram's choice. | $0.003 a call | `instagram.users.followers.list` |
| [Instagram following](https://dataxapi.com/apis/instagram/users/following/list/?ref=gh-instagram-api) | Get the accounts an Instagram account follows, by handle, as many as one answer holds and no further pages (recorded: all 91 of an account following 91, and 196 for another): handle, name, avatar, verification, whether it is private. | $0.003 a call | `instagram.users.following.list` |
| [Instagram account history](https://dataxapi.com/apis/instagram/users/history/get/?ref=gh-instagram-api) | Check when an Instagram account was created, its country and how many times it changed its username. | $0.0015 a call | `instagram.users.history.get` |
| [Instagram profiles in bulk](https://dataxapi.com/apis/instagram/users/batch/get/?ref=gh-instagram-api) | Look up up to 20 profiles with an outcome per input. Pay per distinct profile delivered, subject to a minimum. Some profiles may be up to two hours old. | $0.00115 an item, at most $0.023 a call | `instagram.users.batch.get` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Instagram comment replies](https://dataxapi.com/apis/instagram/comments/replies/list/?ref=gh-instagram-api) | Get a page of the replies to an Instagram comment, by the comment's ID and its post's shortcode: text, replier, time posted. | $0.002 a call | `instagram.comments.replies.list` |

#### Reels

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Instagram reels search](https://dataxapi.com/apis/instagram/reels/search/?ref=gh-instagram-api) | Search Instagram reels by keyword, about ten in one answer and no further pages: caption, likes, comments, time posted, length, still, hashtags and the author's handle. | $0.002 a call | `instagram.reels.search` |

#### Hashtags

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Instagram hashtag posts](https://dataxapi.com/apis/instagram/hashtags/posts/list/?ref=gh-instagram-api) | Get a page of the Instagram posts under a hashtag, by its name, about 15 a page, new posts and earlier popular ones together: caption, author's ID, like and comment counts, time posted, image. | $0.002 a call | `instagram.hashtags.posts.list` |
| [Instagram hashtag posts by date](https://dataxapi.com/apis/instagram/hashtags/search/?ref=gh-instagram-api) | Search Instagram posts and Reels under a hashtag from the last day, week, month or year: caption, author, likes and comments. | $0.0025 a call | `instagram.hashtags.search` |

#### Locations

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Instagram location](https://dataxapi.com/apis/instagram/locations/get/?ref=gh-instagram-api) | Get an Instagram location, the page that gathers the posts tagged at a place, by its ID or the page's link: name, kind of place, latitude and longitude, number of posts tagged there. | $0.002 a call | `instagram.locations.get` |
| [Instagram location posts](https://dataxapi.com/apis/instagram/locations/posts/list/?ref=gh-instagram-api) | Get a page of the posts tagged at an Instagram location, by its ID or the page's link, top or newest first: caption, poster, likes and comments, time posted, picture, a reel's video address, hashtags, and the place each post is tagged at. About 60 a page newest first and about 25 top, with more pages behind a cursor. | $0.002 a call | `instagram.locations.posts.list` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-instagram-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/instagram/users/posts/list" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'username=nasa'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.instagram.users.posts.list(username="nasa")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch accounts and posts on Instagram every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "List the last 24 posts of @nasa on Instagram with likes and comments, most liked first." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need an Instagram account or a Meta app?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from the Instagram Graph API?**

Meta's API is for your own professional account. For others, [Business Discovery](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-facebook-login/business-discovery) looks up a professional account's counts but not the comments themselves, and [hashtag search](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-facebook-login/hashtag-search) takes App Review and allows 30 hashtags in 7 days. DataXAPI reads public personal accounts too.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 30b184ddb847bd12、价格版本 150；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-instagram-api) 为准。</sub>
