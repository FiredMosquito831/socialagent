# Hashtags, tags, and discovery metadata

**Version:** 1.0
**Researched:** 2026-11-27
**Scope:** How tags and other metadata help people find a post on X, Reddit, LinkedIn, Facebook, Instagram, TikTok, Bluesky, Mastodon, YouTube, DEV, Product Hunt, and Hacker News.
**Evidence labels:** [POLICY] official rule; [OFFICIAL] platform advice; [RESEARCH] observational study with stated method; [HYPOTHESIS] local operating guess.

## 1. The core finding

Tags are classification and search labels, not reach levers. Platform documentation describes topic grouping and search. No platform promises reach from a particular tag count. Observational studies disagree because they use different samples, denominators, and time windows.

The stronger and more stable signals are:
- plain topic language in the first line, title, and caption;
- a post that is useful without a click;
- real replies and watch time;
- correct use of the platform's own structure, such as Reddit flair or YouTube titles.

So we choose tags for **correct classification, searchability, accessibility, and policy compliance**. We do not choose them to game a ranking system.

## 2. Tag rules by platform

| Platform | Count | Placement and format | What the tag is for | What to avoid | Evidence |
|---|---|---|---|---|---|
| **X** | 0-2 | Inside the sentence, not a row at the end | Topic search and recurring series or events | Unrelated trending tags, repeated near-identical posts around a tag, tag-only link posts | Official best practice is no more than two; Authenticity policy prohibits excessive unrelated hashtags and trend manipulation. A study of about 9,556 posts found a modest lift for everyday posts with a relevant tag, but not for viral posts. [POLICY/RESEARCH] |
| **LinkedIn** | 1-3 precise; official Page guidance says 3-5 | End of post or inline where natural | Topic labeling and search | Generic tags, stuffing, assuming a reach boost | Official guidance suggests 3-5 relevant tags. A matched study of 1,506 creators found no engagement gain from tags; 3-5 had about 8% fewer reactions and 1-2 was neutral. Other large datasets report small gains at 2-3. The evidence conflicts, so favor precision and low clutter. [OFFICIAL/RESEARCH] |
| **Facebook** | 1-3 practical; Meta says 5 or fewer | In the caption, minimal capitalization, multi-word tags capitalized for readability | Topic grouping, campaign or series labels | Hashtag stuffing, link-heavy captions, long tag rows | Meta creator guidance says up to five, relevant, minimal capitalization. Observational data shows engagement falling as tag count rises, though it is confounded by post type. [OFFICIAL/RESEARCH] |
| **Instagram** | Hard cap of 5 | In the caption, with keywords also in the caption | Search classification, topic and community labels | Generic tags like #reels or #fyp, private-account assumptions, tags only in comments | Official Help states up to five tags per post; extra tags prevent the comment from posting. Private accounts do not appear on hashtag pages. Observed engagement effects range from a small positive lift at 4-5 tags to lower engagement for tagged posts; treat as inconclusive. [POLICY/RESEARCH] |
| **TikTok** | No official count; 2-5 precise is the working range | In the caption, with searchable words in the caption text | Content classification for search and topic feeds | #fyp and similar generic tags, overstuffing | TikTok publishes no numeric limit or recommended count. Official guidance says relevant tags and context. Observational data puts #fyp near 1.01-1.02 times engagement, while specific tags do better. [OFFICIAL/RESEARCH] |
| **Reddit** | None | No hashtag field. Use subreddit fit, a factual title, post flair, and natural keywords in the body | Community and search discovery | Hashtags pasted into titles or bodies, vague titles, wrong flair | Hashtags have no native discovery role. Reddit search supports `flair:`, `title:`, `selftext:`, `subreddit:`, and Boolean operators. Flair is searchable and can be used as navigation; up to 350 templates per community. [POLICY] |
| **Bluesky** | 1-3 | On the first post of a thread; tags are case-insensitive but CamelCase aids readability | Matching custom feeds and topic search | Walls of tags, tagging only the last post of a thread, unrelated tags | Tags help topic feeds and search but do not boost the Following feed. [OFFICIAL/RESEARCH] |
| **Mastodon** | 2-4 | CamelCase, primary tag visible in a content warning summary | Hashtag search and follows across servers | Broad tags, hidden tags behind a content warning, numbers-only tags | Tags are a primary discovery mechanism because there is no global algorithmic feed. Server indexing and local norms vary. [OFFICIAL/RESEARCH] |
| **YouTube** | 1-3 in the description | Up to three hashtags appear above the title; YouTube chooses which. Put them at the end of the description | Topic links and misspelling coverage | More than 60, misleading metadata, assuming tags beat title and thumbnail | Official Help says more than 60 hashtags causes all to be ignored. Title, thumbnail, and description are the primary discovery signals. [POLICY] |
| **DEV** | Maximum 4 | Front matter `tags`, comma separated; set `canonical_url` for reposts | Topic and format discovery | Unrelated popular tags, missing canonical URL on cross-posts | Official editor guide sets the four-tag maximum. [POLICY] |
| **Product Hunt** | n/a | Accurate topics and categories on the listing | Category browsing | Unrelated topics used for exposure | Platform listing fields, not hashtags. |
| **Hacker News** | n/a | Factual title; no tags | Editorial and search relevance | Clickbait titles, generated submission text | No tag system. The human authors the final text. |
| **Threads** | Minimal | Topic tags where relevant | Topic labels | Repeating an X tag block unchanged | Topic tagging exists, but keep it minimal and adapt the post. |

## 3. How to choose tags

1. **Describe the post in one sentence.** The nouns in that sentence are your tag candidates.
2. **Search each candidate on the platform.** Read recent posts to see whether a real community uses it and whether it matches your topic.
3. **Prefer specific over broad.** One precise tag beats five generic ones. Where a mix helps, use one broad and one or two narrow tags.
4. **Format for accessibility.** Use CamelCase on Mastodon and Bluesky, such as `#OpenSource`, so screen readers parse the words separately. On Facebook, capitalize multi-word tags for readability while keeping capitalization minimal elsewhere.
5. **Keep a small stable set per channel.** Three to five core tags per channel is enough to build recognition. Review monthly and drop tags that never produce qualified traffic.
6. **Rewrite tag sets for each platform.** Never paste the same tag block across channels. Each platform has a different tag role.
7. **Put the topic in plain language too.** A tag is not a substitute for a clear opening line, title, or caption.

## 4. Discovery metadata that matters more than tags

- **First line and title.** X, LinkedIn, Reddit, YouTube, and DEV rank or display the opening text prominently. Say the topic there.
- **Mentions.** Tag a person or product only when they are involved and the reference is useful. Observational work on X and LinkedIn suggests a relevant mention can matter more than a hashtag. Get consent where needed and never mass-mention.
- **Alt text and captions.** Describe the image or video accurately. This helps accessibility and gives the platform more topic context.
- **Reddit flair.** Apply the subreddit's required flair. Flair is searchable, can appear in navigation, and is a stronger structural signal than any hashtag.
- **Canonical URLs.** On DEV and any cross-posted article, set `canonical_url` to the original. This is about attribution and duplication, not reach.
- **Events and categories.** Use accurate event, product, and directory categories. They are point-of-intent discovery surfaces.
- **UTMs.** Use them for measurement, never as a discovery tactic. Keep personal data out of URLs.

## 5. Testing protocol

- Test one variable at a time: tag count, a specific tag, or placement.
- Compare each post with your own account median for the same archetype, not with another account.
- Run for four weeks or at least six comparable posts before deciding.
- Use platform-native data where available: LinkedIn search appearances, Instagram impressions from hashtags, Reddit Pro Performance, X impressions, YouTube analytics.
- Record confounders: releases, press, holidays, format changes, and other channels.
- If qualified reach is low, fix audience selection and topic clarity before tuning tags.
- If reach is good but clicks are low, fix the promise and proof, not the tags.
- Do not claim causation from a single strong post.

## 6. Red lines

- No unrelated or trending tags used to hijack a conversation. [POLICY]
- No tag stuffing, long tag walls, or tag-only promotional posts with no commentary. [POLICY]
- No identical tag blocks across platforms or accounts. [POLICY]
- No misleading YouTube metadata or inaccurate Product Hunt topics. [POLICY]
- No tagging people who are not involved, and no mass mentions.
- No hidden sponsorship or affiliation in a tagged campaign.
- No evasion of a removal by changing tags or account.

## 7. Sources

Platform policy and Help:
- X Authenticity policy: `https://help.x.com/en/rules-and-policies/authenticity`
- X Automation Rules: `https://help.x.com/en/rules-and-policies/twitter-automation`
- LinkedIn Pages best practices and CREATE guidance; LinkedIn Help on trending employee-content hashtags: `https://www.linkedin.com/help/linkedin/answer/a551407`
- Meta creator guidance on original content and hashtags, reported 2025-07-14/16; Meta AI hashtag guidance: `https://meta.ai/learn/ai-for-business/create-hashtags-with-ai/`
- Instagram Help, Use hashtags on Instagram: `https://help.instagram.com/351460621611097`
- Instagram Help, hashtag search results: `https://help.instagram.com/777754038986618`
- TikTok Newsroom, creator tips: `https://newsroom.tiktok.com/5-tips-for-tiktok-creators?lang=en`
- Reddit Help, Available search features: `https://support.reddithelp.com/hc/en-us/articles/19696541895316-Available-search-features`
- Reddit Help, Post Flair: `https://support.reddithelp.com/hc/en-us/articles/15484545678996-Post-Flair`
- YouTube Help, hashtags: `https://support.google.com/youtube/answer/6390658?hl=en`
- DEV Editor Guide: `https://dev.to/p/editor_guide`; DEV topic guidance: `https://dev.to/devteam/best-practices-for-writing-on-dev-topics-1d0j`

Observational research, with limits:
- X hashtag analysis of about 9,556 posts: `https://climbx.so/blog/why-x-hashtags-dont-work-alternative-strategy`
- LinkedIn matched study of 1,506 creators: `https://www.flypost.io/learn/do-linkedin-hashtags-work`
- LinkedIn hashtag guidance and limits: `https://omnisocials.com/linkedin-hashtag-limits`
- Facebook hashtag outcomes: `https://postsyncer.com/blog/do-hashtags-work-on-facebook`; Sprout Social: `https://sproutsocial.com/insights/hashtags-on-facebook/`
- Instagram 1,631-post audit: `https://instapect.com/blog/do-hashtags-work-on-instagram`; 2.5M-post analysis: `https://virev.ai/blog/do-hashtags-still-work`
- TikTok 3.7M-video analysis: `https://virev.ai/blog/do-hashtags-still-work`; Sprout Social: `https://sproutsocial.com/insights/tiktok-hashtags/`
- Bluesky and Mastodon tag practice: `https://reunified.com/studio/blog/social-media-hashtags/`; `https://updrift.social/guides/bluesky-hashtags`

All observational figures are bounded by their sample, period, and method. Recheck official pages before a real post.
