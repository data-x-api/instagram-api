# Instagram API for public data, no Meta app: profiles, posts, reels, comments, followers and hashtags

English | [简体中文](README.zh-CN.md)

The Instagram API from DataXAPI reads public Instagram profiles, their posts, reels and followers, the comments under a post, and posts by hashtag or location as JSON. There are 21 endpoints from $0.0011 a call, and you need no Instagram account or Meta app. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-instagram-api) ($0.10 of free trial credit, up to 90 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-instagram-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-instagram-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Followers and bio of an account | [`instagram.users.get`](https://dataxapi.com/apis/instagram/users/get/?ref=gh-instagram-api) | $0.0011 a call |  |
| Posts and reels of an account | [`instagram.users.posts.list`](https://dataxapi.com/apis/instagram/users/posts/list/?ref=gh-instagram-api) | $0.002 a call |  |
| Export the comments under a post | [`instagram.posts.comments.list`](https://dataxapi.com/apis/instagram/posts/comments/list/?ref=gh-instagram-api) | $0.002 a call |  |
| Search reels by keyword | [`instagram.reels.search`](https://dataxapi.com/apis/instagram/reels/search/?ref=gh-instagram-api) | $0.002 a call |  |
| Posts of a hashtag | [`instagram.hashtags.posts.list`](https://dataxapi.com/apis/instagram/hashtags/posts/list/?ref=gh-instagram-api) | $0.002 a call |  |
| What is said in a reel | [`instagram.posts.transcript.get`](https://dataxapi.com/apis/instagram/posts/transcript/get/?ref=gh-instagram-api) | $0.002 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-instagram-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> List the last 24 posts of @nasa on Instagram with likes and comments, most liked first.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [Instagram comment export](https://dataxapi.com/tools/instagram-comment-export/?ref=gh-instagram-api): the first 100
- [Instagram profile viewer](https://dataxapi.com/tools/instagram-profile-viewer/?ref=gh-instagram-api): the latest 36

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-instagram-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-instagram-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Instagram user posts: $0.002 a call
curl -G "https://api.dataxapi.com/v1/instagram/users/posts/list" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'username=nasa'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.instagram.users.posts.list(username="nasa")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

Or run the script in `examples/`: Python 3.9 or later and nothing else. It tells you the cost first and makes the calls only when you add `--yes`.

| Script | What it does | Command |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | Takes a few pages and saves them as CSV | `cd examples && python3 quickstart.py nasa --english` |

To watch accounts and posts on Instagram every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `instagram.users.posts.list` with `username=nasa`: 12 items for $0.002. Some of them:

| Content | Published | Likes | Comments |
|---|---|---:|---:|
| The Nancy Grace Roman Space Telescope’s first images are here! Scroll th… | 2026-12-07 | 1,512,314 | 7103 |
| A holiday herald 🪽 This star-forming region is nicknamed the "Snow Angel… | 2026-12-24 | 30,579 | 163 |
| Teamwork on display between Earth and the crew 250 miles up. During toda… | 2026-12-24 | 5590 | 47 |
| Warning: Objects in the sky may appear closer tonight 🌕 The final full m… | 2026-12-24 | 94,740 | 506 |
| Need a little Moon Joy to light up your night? Look up tonight, Dec. 23,… | 2026-12-23 | 387,961 | 958 |

Fields of each item: `id`, `url`, `type`, `text`, `published_at`, `author.id`, `author.username`, `author.name`, `author.avatar_url`, `author.verified`, `metrics.likes`, `metrics.comments`, `images`, `metrics.views`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 21 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Posts | [Instagram post comments](https://dataxapi.com/apis/instagram/posts/comments/list/?ref=gh-instagram-api) | Get a page of comments on an Instagram post or reel by shortcode or link, about 15 a page, newest first: text, commenter, likes, time posted. | $0.002 a call | `instagram.posts.comments.list` |
| Posts | [Instagram video transcript](https://dataxapi.com/apis/instagram/posts/transcript/get/?ref=gh-instagram-api) | Get what is said in an Instagram reel or video post by shortcode or link, as one text; videos up to two minutes long. | $0.002 a call | `instagram.posts.transcript.get` |
| Posts | [Instagram post detail](https://dataxapi.com/apis/instagram/posts/get/?ref=gh-instagram-api) | Get one Instagram post or reel by shortcode or link: caption, author, like, comment and play counts, and image and video addresses. | $0.002 a call | `instagram.posts.get` |
| Posts | [Instagram post likers](https://dataxapi.com/apis/instagram/posts/likers/list/?ref=gh-instagram-api) | Get the accounts that liked an Instagram post, by shortcode or link, up to about 2,000 in one answer and no further pages: handle, name, avatar, verification, whether it is private. | $0.002 a call | `instagram.posts.likers.list` |
| Posts | [Instagram video and photo downloader](https://dataxapi.com/apis/instagram/posts/media/get/?ref=gh-instagram-api) | Give an Instagram post or reel by shortcode or link and get the address of every file it has: the video and its still, or each picture and video of a carousel, numbered in order, with width, height and when each address expires; once they have, another call gives new ones. | $0.002 a call | `instagram.posts.media.get` |
| Accounts | [Instagram user profile](https://dataxapi.com/apis/instagram/users/get/?ref=gh-instagram-api) | Get an Instagram user's profile by handle: name, bio, follower and following counts, verification, whether it is private, and the website and links the profile gives. | $0.0011 a call | `instagram.users.get` |
| Accounts | [Instagram user posts](https://dataxapi.com/apis/instagram/users/posts/list/?ref=gh-instagram-api) | Get a page of what an Instagram user posted, by handle, 12 a page, or its reels only: caption, like, comment and play counts, time posted, image and video addresses, and the other authors of a collab post. | $0.002 a call | `instagram.users.posts.list` |
| Accounts | [Instagram user search](https://dataxapi.com/apis/instagram/users/search/?ref=gh-instagram-api) | Search Instagram accounts by keyword, about 50 in one answer and no further pages: handle, name, avatar, verification, whether it is private. | $0.004 a call | `instagram.users.search` |
| Accounts | [Instagram tagged posts](https://dataxapi.com/apis/instagram/users/tagged_posts/list/?ref=gh-instagram-api) | Get a page of the posts others published that tag an Instagram account, its profile's Tagged tab, by handle: caption, poster, likes and comments, a reel's plays and length, time posted, hashtags. About 20 a page, with more pages behind a cursor. | $0.003 a call | `instagram.users.tagged_posts.list` |
| Accounts | [Instagram user stories](https://dataxapi.com/apis/instagram/users/stories/list/?ref=gh-instagram-api) | Get every story an Instagram account has up now, by handle, in one answer: time posted, picture, video address and length. Stories go after 24 hours and carry no caption or counts. | $0.004 a call | `instagram.users.stories.list` |
| Accounts | [Instagram similar accounts](https://dataxapi.com/apis/instagram/users/related/?ref=gh-instagram-api) | Get the accounts Instagram suggests as similar to one account, by handle, about 50 in one answer and no further pages: handle, name, avatar, verification, whether it is private. | $0.003 a call | `instagram.users.related` |
| Accounts | [Instagram followers](https://dataxapi.com/apis/instagram/users/followers/list/?ref=gh-instagram-api) | Get some of the accounts that follow an Instagram account, by handle, about 50 in one answer and no further pages, never the whole list: handle, name, avatar, verification, whether it is private. Which followers come is Instagram's choice. | $0.003 a call | `instagram.users.followers.list` |
| Accounts | [Instagram following](https://dataxapi.com/apis/instagram/users/following/list/?ref=gh-instagram-api) | Get the accounts an Instagram account follows, by handle, as many as one answer holds and no further pages (recorded: all 91 of an account following 91, and 196 for another): handle, name, avatar, verification, whether it is private. | $0.003 a call | `instagram.users.following.list` |
| Accounts | [Instagram account history](https://dataxapi.com/apis/instagram/users/history/get/?ref=gh-instagram-api) | Check when an Instagram account was created, its country and how many times it changed its username. | $0.0015 a call | `instagram.users.history.get` |
| Accounts | [Instagram profiles in bulk](https://dataxapi.com/apis/instagram/users/batch/get/?ref=gh-instagram-api) | Look up up to 20 profiles with an outcome per input. Pay per distinct profile delivered, subject to a minimum. Some profiles may be up to two hours old. | $0.00115 an item, at most $0.023 a call | `instagram.users.batch.get` |
| Comments | [Instagram comment replies](https://dataxapi.com/apis/instagram/comments/replies/list/?ref=gh-instagram-api) | Get a page of the replies to an Instagram comment, by the comment's ID and its post's shortcode: text, replier, time posted. | $0.002 a call | `instagram.comments.replies.list` |
| Reels | [Instagram reels search](https://dataxapi.com/apis/instagram/reels/search/?ref=gh-instagram-api) | Search Instagram reels by keyword, about ten in one answer and no further pages: caption, likes, comments, time posted, length, still, hashtags and the author's handle. | $0.002 a call | `instagram.reels.search` |
| Hashtags | [Instagram hashtag posts](https://dataxapi.com/apis/instagram/hashtags/posts/list/?ref=gh-instagram-api) | Get a page of the Instagram posts under a hashtag, by its name, about 15 a page, new posts and earlier popular ones together: caption, author's ID, like and comment counts, time posted, image. | $0.002 a call | `instagram.hashtags.posts.list` |
| Hashtags | [Instagram hashtag posts by date](https://dataxapi.com/apis/instagram/hashtags/search/?ref=gh-instagram-api) | Search Instagram posts and Reels under a hashtag from the last day, week, month or year: caption, author, likes and comments. | $0.0025 a call | `instagram.hashtags.search` |
| Locations | [Instagram location](https://dataxapi.com/apis/instagram/locations/get/?ref=gh-instagram-api) | Get an Instagram location, the page that gathers the posts tagged at a place, by its ID or the page's link: name, kind of place, latitude and longitude, number of posts tagged there. | $0.002 a call | `instagram.locations.get` |
| Locations | [Instagram location posts](https://dataxapi.com/apis/instagram/locations/posts/list/?ref=gh-instagram-api) | Get a page of the posts tagged at an Instagram location, by its ID or the page's link, top or newest first: caption, poster, likes and comments, time posted, picture, a reel's video address, hashtags, and the place each post is tagged at. About 60 a page newest first and about 25 top, with more pages behind a cursor. | $0.002 a call | `instagram.locations.posts.list` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need an Instagram account or a Meta app?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from the Instagram Graph API?

Meta's API is for your own professional account. For others, [Business Discovery](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-facebook-login/business-discovery) looks up a professional account's counts but not the comments themselves, and [hashtag search](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-facebook-login/hashtag-search) takes App Review and allows 30 hashtags in 7 days. DataXAPI reads public personal accounts too.

### How do I collect Instagram data? The official API, the Meta Content Library, scrapers and data APIs

5 ways, depending on whose data you want and how much: your own professional account (business or creator) through Instagram's own API; academic research through the Meta Content Library, on application; for other people's public posts, comments, profiles and reels, look at a few dozen by hand, and for many, or on a schedule, write a scraper or use a data API. With DataXAPI a page of 12 of an account's posts is $0.002 and a page of about 15 comments $0.002, with no Instagram account of yours. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/how-to-collect-instagram-data/?ref=gh-instagram-api

### Instagram API pricing in 2026: is Meta's own API free, and what 1,000 posts, comments and profiles cost elsewhere

Meta gives no price for Instagram's own API, but it reads other accounts within 200 calls an hour per user of the app: Business Discovery for professional accounts, counts only, and hashtag search for 30 hashtags in 7 days, after App Review. With DataXAPI 1,000 of an account's posts come to about $0.168, 1,000 comments about $0.134 and 1,000 profiles $1.1, with no Meta app and no subscription. The other services' public prices run from about €0.60 to $2.7 for 1,000 posts and from $1.3 to $6.67 for 1,000 profiles, by plan and by whether an allowance is used in full (each read on its pricing page on 2026-12-04). The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/instagram-api-pricing-per-1000-posts-comments-profiles/?ref=gh-instagram-api

### How to monitor competitors on TikTok, Instagram, YouTube and X every day

About $1.8 a month for five accounts on each of the four: put their handles in a text file and run the open-source tool social-media-monitor once a day. It tells you who posted something new and which post is growing fast, from what to what, and sends the report to Slack or Discord. The data is read through DataXAPI, so you need no account or developer app on any of the platforms. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/monitor-competitors-tiktok-instagram-youtube-x/?ref=gh-instagram-api

### What country is a TikTok or Instagram account from?

DataXAPI looks it up by username: TikTok gives the region code the account is registered under for $0.0025, and Instagram gives the month it joined, its country and how many times it changed its name for $0.0015. It is a check to run before you pay a creator. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/tiktok-instagram-account-country-and-age/?ref=gh-instagram-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog 567d45f03acc203c, price book 192; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-instagram-api) has the current ones.</sub>
