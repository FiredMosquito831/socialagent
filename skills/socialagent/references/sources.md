# Sources and research log

**Compiled:** 2026-11-27
**Method:** bundled channel research checked 2026-11-03; live verification of official pages on 2026-11-27; GitHub metadata observed 2026-11-27; local tool READMEs read 2026-11-27. Platform policies and prices change; recheck before a real post or spend.

## Evidence labels

- **[POLICY]** Official platform rule or policy. Binding.
- **[OFFICIAL]** Platform-authored advice or feature documentation.
- **[RESEARCH]** Empirical or observational study, bounded to its sample and period.
- **[HYPOTHESIS]** Local operating guess to test.
- **UNVERIFIED** No official value found; treat as approximate.

## 1. Bundled research library

**Location:** `the bundled oss-community-growth skill reference library`
**Mirror:** `the original research library`
**Snapshot:** 2026-11-03. Full source registers are preserved inside each report.

| File | Channel |
|---|---|
| `playbook-master.md` | Cross-channel strategy, positioning, measurement, 30/90-day plan |
| `x.md` | X |
| `reddit.html` | Reddit (full report) |
| `linkedin.md` | LinkedIn (full report) |
| `github.md` | GitHub |
| `dev.md` | DEV Community |
| `hacker-news.md` | Hacker News |
| `producthunt.md` | Product Hunt |
| `youtube.md` | YouTube |
| `tiktok.html` | TikTok |
| `bluesky-mastodon.md` | Bluesky and Mastodon |
| `discord-slack.md` | Discord and Slack |
| `seo-blog.md` | Owned blog and Google Search |
| `events-podcasts.md` | Talks, meetups, podcasts |
| `directories-registries.md` | Registries, directories, newsletters |
| `paid-promotion.md` | Paid promotion |
| `oss-organic-spread.html` | Cross-channel visual guide |

## 2. Live verification, 2026-11-27

### X (Twitter)

- X Rules: `https://help.x.com/en/rules-and-policies/x-rules` (confirmed)
- Authenticity policy; the old platform-manipulation URL now redirects here: `https://help.x.com/en/rules-and-policies/authenticity`
- Automation Rules, updated April 2026: `https://help.x.com/en/rules-and-policies/twitter-automation`
- Developer Policy: `https://docs.x.com/developer-terms/policy`; Developer Guidelines: `https://docs.x.com/developer-guidelines`
- API pricing (pay-per-use): `https://docs.x.com/x-api/getting-started/pricing`
- Post creation: `https://docs.x.com/x-api/posts/create-post`; media upload: `https://docs.x.com/x-api/media/upload-media`
- How to post: `https://help.x.com/en/using-x/how-to-post`; X Premium: `https://help.x.com/en/using-x/x-premium`
- Recommender systems hub: `https://help.x.com/en/resources/recommender-systems`; open-sourced algorithm: `https://github.com/xai-org/x-algorithm`
- API metrics: `https://docs.x.com/x-api/fundamentals/metrics`; changelog: `https://docs.x.com/changelog`

Confirmed values: 280 characters standard; 25,000 on web and 4,000 in-app for Premium; up to 4 media items; images JPG/PNG/GIF/WEBP up to 5 MB; Premium video about 3 hours, 8 GB, 1080p on web and iOS. Official API still posts, replies, and threads; pricing lists $0.015 per post, $0.200 with a URL, $0.010 summoned. Unconfirmed: exact summons rule, standard video limit, API alt-text field, exact ranking weights.

### Reddit

- Spam policy, updated 2026-10-30: `https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam`
- Reddiquette, updated 2026-10-05 (informal 9:1 guidance): `https://support.reddithelp.com/hc/en-us/articles/205926439-Reddiquette`
- Reddit Rules: `https://redditinc.com/policies/reddit-rules`
- Disrupting Communities: Reddit Help, updated 2026-10-30
- Responsible Builder Policy, updated 2026-10-05: `https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy`
- Changelog, 2026-10-08 (API access, RSS, similar-content throttle): `https://support.reddithelp.com/hc/en-us/articles/54353370049684-Changelog-October-8-2026`
- Reddit Pro, updated 2026-03-30: `https://support.reddithelp.com/hc/en-us/articles/24368510335892-What-is-Reddit-Pro`; Trends and Performance feature pages
- Video in comments: `https://support.reddithelp.com/hc/en-us/articles/48109333836692`
- r/opensource live rules; The Verge (2026-10-25) and The Register (2026-10-26) coverage of the October 2026 rules and reaction.

Confirmed: no platform-wide 10% rule; only informal Reddiquette 9:1; subreddit rules control. New public API requests stopped 2026-10-31; access removal begins 2027-01-12; remaining access ends March 2027; RSS ended 2026-11-13; Devvit is the sanctioned path; 12-hour similar-content throttle. Unconfirmed: title 300, body 40,000/80,000 Premium, image and gallery limits, post video 15/30 minutes, user-level scheduling, alt-text field.

### LinkedIn

- Feed changes, 2026-03-12: `https://news.linkedin.com/2026/ImprovingTheFeed`
- Authentic content and conversations, 2026-03-13: `https://news.linkedin.com/2026/authentic-content-and-conversations`
- Keeping conversations real, 2026-05-20, updated 2026-06-04: `https://news.linkedin.com/2026/keeping-conversations-real-on-linkedin`
- AI slop, 2026-09-15: `https://news.linkedin.com/2026/how-linkedin-is-tackling-ai-slop`
- AI content guidance: `https://www.linkedin.com/help/linkedin/answer/a1481496`
- Prohibited software and extensions: `https://www.linkedin.com/help/linkedin/answer/a1341387`
- Post character limit: `https://www.linkedin.com/help/linkedin/answer/a528176`; image specs: `https://www.linkedin.com/help/linkedin/answer/a564109`; video specs: `https://www.linkedin.com/help/linkedin/answer/a7486279`; scheduling: `https://www.linkedin.com/help/linkedin/answer/a1347212`; Page analytics: `https://www.linkedin.com/help/linkedin/answer/a547077`
- Share on LinkedIn: `https://learn.microsoft.com/en-us/linkedin/consumer/integrations/self-serve/share-on-linkedin`; API access: `https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access`; Posts API: `https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api`
- Professional Community Policies.

Confirmed: 3,000-character posts; 20 images, 36 MP; video 75 KB-5 GB, 3 s-15 min desktop, 1:2.4-2.4:1; documents 100 MB/300 pages; native scheduling 10 min-3 months; personal posting self-serve, Company Page gated; no organic carousel via API; no official universal external-link penalty. Unconfirmed: alt-text character limit, image file-size cap, exact link-reach percentages.

### Facebook

- Feed ranking: `https://transparency.meta.com/en-us/features/ranking-and-content`
- Spam: `https://transparency.meta.com/en-us/policies/community-standards/spam/`
- Inauthentic behavior: `https://transparency.meta.com/policies/community-standards/inauthentic-behavior/`
- Reels Publishing API: `https://developers.facebook.com/docs/video-api/guides/reels-publishing/`
- Pages API posts: `https://developers.facebook.com/documentation/pages-api/posts`
- Rate limits: `https://developers.facebook.com/docs/graph-api/overview/rate-limiting/`
- AI labeling: `https://transparency.meta.com/governance/tracking-impact/labeling-ai-content/`
- Oversight Board AI video case, 2026-03-10: `https://transparency.meta.com/oversight/oversight-board-cases/ai-generated-video-in-iran-israel-conflict`
- Links in comments: Social Media Today, 2025-06-15: `https://www.socialmediatoday.com/news/facebook-advice-suggests-adding-links-in-comments-not-post-caption/750754/`
- Link-share limits: MediaPost, 2025-12-18: `https://www.mediapost.com/publications/article/411459/`
- Best times: Sprout Social, 2026-03-31: `https://sproutsocial.com/insights/best-times-to-post-on-facebook/`
- Benchmarks: Buffer, 2025-10-27: `https://buffer.com/resources/facebook-benchmarks/`; SocialInsider, 2026-03-23: `https://www.socialinsider.io/social-media-benchmarks/facebook`
- Reply-to-comments study: Buffer, 2026-04-08: `https://buffer.com/resources/replying-to-your-comments-on-facebook-boosts-engagement/`
- Your Algorithm: TechCrunch, 2026-10-13: `https://techcrunch.com/2026/10/13/facebook-is-giving-users-more-control-over-their-algorithm/`
- Groups: Metricool, 2026-08-06: `https://metricool.com/do-facebook-groups-still-work-for-business/`
- Image sizes: Hootsuite, 2026-11-02: `https://blog.hootsuite.com/social-media-image-sizes-guide/`

Unconfirmed: Meta-published average organic reach, current hard character cap, Group reach benchmark, scheduling window (Pages API 30 days vs third-party 75 days).

## 3. GitHub tooling sources

Metadata observed 2026-11-27 from the GitHub API and repository pages:

- `https://github.com/gitroomhq/postiz-app` (42,526 stars, AGPL-3.0, last commit 2026-11-27)
- `https://github.com/gitroomhq/postiz-agent` (594 stars, custom license, 2026-11-18)
- `https://github.com/gitroomhq/postiz-content-skills` (78 stars, MIT, 2026-11-24)
- `https://github.com/trypostit/trypost` (1,566 stars, AGPL-3.0, 2026-11-26)
- `https://github.com/brightbeanxyz/brightbean-studio` (2,680 stars, AGPL-3.0, 2026-11-17)
- `https://github.com/inovector/mixpost` (3,969 stars, MIT, last commit 2026-03-16)
- `https://github.com/anthropics/skills` (201,313 stars, no declared SPDX license, 2026-11-16)
- `https://github.com/davila7/claude-code-templates` (34,239 stars, MIT, 2026-11-27)
- `https://github.com/stevenflanagan1/social-ai-team` (288 stars, no license, 2026-11-09)
- `https://github.com/ScrapeCreators/social-media-research-skills` (8,126 stars, MIT, 2026-08-26)
- `https://github.com/Infatoshi/x-mcp` (64 stars, official X API, 2026-11-26)
- `https://github.com/jordanburke/reddit-mcp-server` (351 stars, MIT, 2026-11-27)
- `https://github.com/felipfr/linkedin-mcpserver` (104 stars, official LinkedIn OAuth, 2026-11-27)
- `https://github.com/nirholas/XActions` (670 stars, cookie auth, 2026-11-27) - avoid for writes
- `https://github.com/stickerdaniel/linkedin-mcp-server` (4,322 stars, scraping) - avoid for writes
- `https://github.com/publora/skills` (72 stars, hosted/paid, no mandatory approval step)
- `https://github.com/postmill-ai/postmill-app` (354 stars, unverified license and features)

API sources are listed in `tooling-github.md` section 10 and section 7.

## 4. Local tools

- `the xctl project` (`xctl`): README, CHANGELOG, `docs/research/`; observed 2026-11-27. 49 official operations, 11 unofficial; local scheduling queue; spend cap; official API route mature.
- `the Reddit API MCP project`: README and docs; observed 2026-11-27. 32 MCP tools; guarded writes; offline-tested only; Reddit API policy changing.
- `the LinkedIn API MCP project`: README, HANDOFF files, QUEUE; observed 2026-11-27. v0.2.0; prepare/approve/execute; browser adapters unverified.
- `the Instagram API service`: README; observed 2026-11-27. Owner-only Graph service; offline-tested only; publishing requires professional account and public HTTPS media host.
- `the TikTok CLI project`: README; observed 2026-11-27. 87 tools; official Content Posting plus ads plus unofficial browser actions; nothing live-verified.

## 5. Open items and unverified values

- X: exact summons rule for replies, standard video limit, API alt-text support, exact ranking weights.
- Reddit: title and body limits, image and gallery limits, post video limits, user-level scheduling, alt-text field.
- LinkedIn: alt-text character limit, image file-size cap, exact link-reach percentages.
- Facebook: hard character cap, average organic reach, Group reach, scheduling-window conflict.
- GitHub tooling: Postmill license and approval features; some star counts will drift.

## 6. Hashtag and tag research, 2026-11-27

Official platform pages: X Authenticity and Automation Rules; LinkedIn Pages best practices and Help article a551407; Instagram Help on hashtags (`https://help.instagram.com/351460621611097`) and hashtag search results (`https://help.instagram.com/777754038986618`); TikTok Newsroom creator tips (`https://newsroom.tiktok.com/5-tips-for-tiktok-creators?lang=en`); Reddit Help on search features and Post Flair; YouTube Help on hashtags (`https://support.google.com/youtube/answer/6390658?hl=en`); DEV Editor Guide (`https://dev.to/p/editor_guide`) and DEV topic guidance; Meta creator guidance on original content and hashtags.

Observational sources, with method limits: X post analysis at `https://climbx.so/blog/why-x-hashtags-dont-work-alternative-strategy`; LinkedIn matched study at `https://www.flypost.io/learn/do-linkedin-hashtags-work`; LinkedIn guidance at `https://omnisocials.com/linkedin-hashtag-limits`; Facebook outcome data at `https://postsyncer.com/blog/do-hashtags-work-on-facebook` and Sprout Social; Instagram 1,631-post audit at `https://instapect.com/blog/do-hashtags-work-on-instagram` and 2.5M-post analysis at `https://virev.ai/blog/do-hashtags-still-work`; TikTok 3.7M-video analysis at `https://virev.ai/blog/do-hashtags-still-work`; Bluesky and Mastodon practice at `https://reunified.com/studio/blog/social-media-hashtags/` and `https://updrift.social/guides/bluesky-hashtags`.

Key corrections made from this research: Instagram has a hard cap of 5 tags and caption placement matters; X recommends 0-2 tags with no documented ranking boost; Reddit has no hashtag discovery and uses flair; LinkedIn's 3-5 guidance conflicts with outcome data, so the playbook uses 1-3 precise tags.

## 7. Update rule

Append new findings with a date. Do not overwrite the detailed source notes. Recheck the live official page before any real post, especially for policy and API terms.
