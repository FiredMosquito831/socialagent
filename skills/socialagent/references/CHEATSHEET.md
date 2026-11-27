# Cheatsheet

**Verified 2026-11-27 against official sources where possible.** Recheck the live help pages before posting. "Unconfirmed" means no official value was found; treat it as approximate, not a rule.

## Core platform limits

| Platform | Text | Title | Media | Alt text | Links | Hashtags | Scheduling | Automation |
|---|---|---|---|---|---|---|---|---|
| **X** | 280 standard; Premium 25,000 on web, 4,000 in-app | n/a | Up to 4 items; images JPG/PNG/GIF/WEBP 5 MB; standard video limit unconfirmed (commonly 2:20); Premium video about 3 h, 8 GB, 1080p on web/iOS | Supported in app; API field and limit unconfirmed | Allowed; keep context in the post; API charges $0.200 per URL post vs $0.015 text | 0-2 in the sentence; no ranking boost; no unrelated trends | Native composer "Unsent posts"; no API scheduled-publish field; local `xctl` queue | Official API posts/threads/media; replies effectively summoned (likely, not officially confirmed); no non-API automation; AI reply bots need written approval |
| **Reddit** | Body about 40,000 (Premium about 80,000), unconfirmed | 300, required, not editable, unconfirmed | Images JPG/PNG/GIF about 20 MB, galleries about 20, unconfirmed; post video 15 min (30 Premium), partial; comment video 2 s-3 min, under 1 GB, confirmed | Auto-generated; manual field unconfirmed | One canonical link inside a self-contained post; no platform-wide ratio; Reddiquette 9:1 is informal | None; use factual title + post flair; `flair:` is searchable | Mod/community tools; user-level availability unconfirmed; prefer manual | New public API requests closed 2026-10-31; Devvit is the sanctioned path; RSS ended 2026-11-13; 12-hour similar-content throttle |
| **LinkedIn** | 3,000 | n/a (Articles for longer) | Up to 20 images, 36 MP, JPG/PNG/GIF/WEBP; video 75 KB-5 GB, 3 s-15 min desktop, 1:2.4-2.4:1, 10-60 fps; documents 100 MB/300 pages | Supported in composer; exact limit unconfirmed | No official universal penalty; use a specific destination; test | 1-3 precise; official Page guidance 3-5; no proven boost | Native 10 min-3 months; third-party only via authorized API | Personal posting self-serve (`w_member_social`); Company Page gated (`w_organization_social`); no organic carousel via API; pods and automated comments actively demoted |
| **Facebook** | No official hard cap; assume about 125-150 visible characters | n/a | Feed 1080x1350 4:5; Reels 1080x1920 9:16, 3-90 s; event cover 1920x1005; images under 8-10 MB | Supported in composer; limit unconfirmed | Link posts about 1.9% of US Feed views; put the link in the first comment, pinned, where appropriate | 1-3 practical; Meta says 5 or fewer; minimal capitalization | Business Suite 20 min-29 days; Graph API 10 min-30 days; Reels within 29 days | Page token with `CREATE_CONTENT`; Reels cap 30 API posts/24 h; Page Publishing Authorization and Page 2FA must be complete |
| **Instagram** | Caption about 2,200 | n/a | Feed 1080x1350 4:5; Reels/Stories 1080x1920 9:16 | Supported | Link in bio unless the account has other link options | Hard cap 5; place in caption, not comments only | Meta tools/API | Professional account required; Graph API publish is two-step: create container, poll, publish |
| **TikTok** | Caption limit changes; verify in the app | n/a | 9:16, 1080x1920 | Captions/auto | Link eligibility varies by account | No official count; 2-5 precise; #fyp gives almost no lift | Official Content Posting API | No scripted engagement; browser automation is unofficial and risky |

## Tag and discovery defaults

Full evidence and sources are in `hashtags-tags.md`.

| Channel | Tags | Primary discovery structure |
|---|---|---|
| X | 0-2 in the sentence | First line, replies, profile |
| Reddit | None | Subreddit, factual title, post flair |
| LinkedIn | 1-3 precise | Opening lines, search appearances |
| Facebook | 1-3, Meta max 5 | Original Reel, caption, Groups |
| Instagram | Up to 5 in the caption | Caption keywords, Reels |
| TikTok | 2-5 precise | Caption keywords, watch time |
| Bluesky | 1-3, on the first post of a thread | Custom feeds, topic search |
| Mastodon | 2-4 CamelCase | Hashtag search and follows |
| YouTube | 1-3 in description, 60 or more ignored | Title, thumbnail, description |
| DEV | 4 maximum | Tags plus canonical URL |

## Current red alerts (2026-11-27)

1. **X:** replies through the API are constrained to a summons model according to the pricing page and the local tool's research. The official API still posts, threads, and uploads media. Do not plan automated reply campaigns; AI reply bots require X's prior written approval.
2. **Reddit:** new public API access is closed (requests stopped 2026-10-31; access removal begins 2027-01-12; remaining access ends March 2027). Devvit is the sanctioned automation path. Reddit is also trialing a 12-hour pause for substantially similar content posted across multiple communities. Multi-subreddit launches must be staggered or avoided.
3. **LinkedIn:** 2026 enforcement targets automated commenting, engagement pods, and AI slop. Reach reduction can apply to the account, not just the post. Personal API posting is self-serve; Company Page posting needs API review. Third-party session automation is prohibited.

## Cadence starting points

| Channel | Start | Note |
|---|---|---|
| X | 3-5 useful posts/week + daily substantive replies | No universal frequency; hypothesis |
| Reddit | 1 value post per community every 1-2 weeks + daily comments | Local rules control; watch the 12-hour throttle |
| LinkedIn | 2-3 posts/week, up to 2-5 per official guidance | Platform advice, not a guarantee |
| Facebook | 3-5 Page posts/week + 2-3 Reels | Reels drive non-follower discovery |
| Secondary | Only when the core rhythm is stable | See `secondary-platforms.md` |

## Universal pre-post checklist

1. One idea, one CTA.
2. First line earns the second; specific, not clever.
3. Every claim verified; no invented numbers, users, or quotes.
4. Link works, canonical, UTM tagged, mobile-friendly.
5. Platform and community rules checked for this exact post.
6. Tags are platform-specific and relevant; no stuffing, unrelated trends, or copied tag blocks.
6. Media original or licensed; alt text or captions; correct aspect ratio.
7. Affiliation and commercial interest disclosed.
8. No engagement bait, pods, vote/star/Like asks, or automated engagement.
9. No secrets, customer data, personal data, or unreleased vulnerabilities.
10. Exact post, account, and time approved; nothing auto-publishes.

## Hook formulas

- Outcome: "X now does Y in Z."
- Specific number: "We cut [metric] from A to B."
- Mistake: "I wasted N hours on X so you don't have to."
- Contradiction: "Everyone says X. We tried it; here is what happened."
- Before/after: "Before: [pain]. After: [result]."
- Question: "How do you handle [specific situation]?"
- Limit-first: "This does not do X yet. Here is what it does."

## UTM template

`https://example.com/page?utm_source=<platform>&utm_medium=organic_social&utm_campaign=<short-slug>&utm_content=<post-id>`

- No personal data, emails, usernames, or customer identifiers in URLs.
- One canonical URL per post.
- Use `paid_social` for paid tests, `organic_social` otherwise.

## Where the detail lives

- Master strategy and workflow: `PLAYBOOK.md`
- Hashtags, tags, and discovery metadata: `hashtags-tags.md`
- Templates and generation protocol: `post-templates.md`
- X: `platforms/x-twitter.md`
- Reddit: `platforms/reddit.md`
- LinkedIn: `platforms/linkedin.md`
- Facebook: `platforms/facebook.md`
- Tools and publishing stack: `tooling-github.md`
- Other channels: `secondary-platforms.md`
- Sources: `sources.md`
