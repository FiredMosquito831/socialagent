# X (Twitter): posting playbook

**Research checked:** 2026-11-03 (bundled report); live verification 2026-11-27 (see `CHEATSHEET.md` and `sources.md`).
**Scope:** Organic X presence for projects and company: account setup, content by subject, release conversation, engagement, analytics, and policy boundaries.

## 1. Snapshot: what X rewards in 2026

X is a real-time public conversation. Its recommendation systems are described by the platform, but no universal formula or guaranteed cadence is published. The durable strategy is to share original, useful updates and demos, answer substantive replies, and link to a real destination with context in the post. [OFFICIAL]

An ICSE 2022 empirical study of 44,544 tweets linking to 2,370 GitHub repositories found statistically significant effects on stars and a small average effect on new contributors. Impact varied with post content, author, project popularity, and the project's social community. The study supports "X can help," not "X will produce a known result." [RESEARCH]

Two 2026 operational facts matter:

- X uses pay-per-use API pricing. The official pricing page checked 2026-11-27 lists $0.015 per post created, $0.200 for a post containing a URL, and $0.010 for a summoned post, plus read charges. The official API still posts: v2 `POST /2/tweets` creates posts, replies, and threads, and media upload is documented. Link placement is a budget decision as well as an editorial one. [OFFICIAL]
- Official API account control narrowed to publishing and reads. Posting, threads, media upload, search, metrics, DMs, lists, and Articles remain available. Quote posts, likes, and follows are not self-serve, and replies are constrained to a summons model according to the pricing page and the local tool's research; treat the exact rule as likely but not officially confirmed, and do not plan automated reply campaigns. Avoid unofficial routes for anything that changes the account. [OFFICIAL/LOCAL]

## 2. Audience and role for us

Use X when the people we need already discuss our language, tool category, domain, or engineering problem there. It is good for making work visible to adjacent professionals, keeping current users informed, and responding to questions. It is weaker when the value needs a long setup or the audience is not present.

What X is for:
- short, useful updates and demos;
- release and milestone conversation;
- quick technical lessons and trade-offs;
- public replies and relationship building;
- pointing to a canonical destination.

What X is not for:
- long-form documentation;
- community-specific promotion (that is Reddit's job);
- engagement farming or follower-count games.

## 3. Account setup

- Use a recognizable personal maintainer identity or a project/company identity. Say what the work does, who it helps, and where the canonical home is.
- Link to the best next step: docs, demo, quick start, or repository. Do not send every link through an opaque redirect.
- Pin a compact introduction: current status, a working demo or quick start, license/hosting scope, known limitations, and a support or contribution link.
- Keep the profile, pinned post, repository README, and release links aligned.
- Disclose affiliation when posting as a maintainer, team member, or sponsor.

## 4. Subject-by-subject playbook

| Subject | Structure | Hook examples | Media | CTA | Pitfall |
|---|---|---|---|---|---|
| Announcement / release | What changed -> who benefits -> one proof -> limitation/migration -> link | "[Project] [version] is out: [change] for [who]." / "After [N] months of [work], [thing] now [outcome]." | Demo clip, screenshot, or before/after | "Quick start: [link]. Feedback on [question]?" | Burying the change; a bare link with no context |
| Educational / technical lesson | Symptom -> evidence -> change -> result -> trade-off | "We hit [symptom]. The cause was not [guess]." / "One change cut [metric] from A to B." | Trace, code snippet, diagram, or short demo | "Repro: [link]. What would you test next?" | Unreproducible claims; no version or conditions |
| Demo | Result first -> one sentence on how -> try it | "[Task] in [time]. No [pain]." / "This used to take [time]. Now [result]." | 10-30s screen recording with captions | "Try it: [link]" | Slow start; no captions; demo depends on private data |
| Build in public | Decision or failure -> reasoning -> evidence -> what changed | "We chose not to add [approach]. Here is why." / "This did not work, and the reason is interesting." | Diagram or diff screenshot | "Decision note: [link]" | Manufactured vulnerability; hindsight without evidence |
| Case study / result | Context -> action -> measured result -> caveats -> lesson | "[Context] went from A to B in [time]. The lever was [unexpected]." / "We tried [approach] on [N] projects. One worked." | Before/after image or chart with method | "Full method: [link]" | Missing baseline, timeframe, or permission |
| Opinion / POV | Claim -> reasoning -> evidence -> conditions -> invite counterpoint | "Unpopular: [common practice] costs more than it saves." / "The [industry] is optimizing the wrong metric." | Text-first; optional chart | "Where does this break?" | Contrarianism without receipts; dogpiling |
| Question / feedback | Specific decision -> options/trade-offs -> what you will do with answers | "We are deciding A vs B. Which fits [workflow]?" / "What would make you trust [workflow]?" | Optional screenshot | The question itself | Vague "thoughts?" posts; polls used only for reach |
| Personal story | Moment -> friction -> lesson -> relevance to the work | "The part nobody posts about: [friction]." / "Three years ago [before]. Today [after]." | Photo or short video | "Ask me anything about [topic]" | Oversharing; a lesson that does not connect to the work |
| Contributor / community invite | Bounded task -> acceptance criteria -> start link | "We need help testing [behavior] on [platform]." / "One scoped issue is ready for a first contribution." | Issue screenshot or diagram | "Start here: [link]" | Unbounded "help wanted"; no response plan |

**Threads and media.** Use a thread only when each post adds necessary context. Make the opening post useful alone and summarize the point. Link to the full documentation or source; do not hide the explanation across teaser posts. Use short, readable code or diagrams; add alt text for images and captions for video; state version and environment for demos and benchmarks. Avoid claims that cannot be reproduced. [OFFICIAL]

## 5. Mechanics and current limits

Exact character limits and media specs are maintained in `CHEATSHEET.md`; recheck the live help pages before posting. Verified values: standard posts 280 characters; Premium 25,000 on web and 4,000 in the in-app composer; up to 4 media items; images JPG/PNG/GIF/WEBP up to 5 MB; Premium video up to about 3 hours and 8 GB on web and iOS. The standard video limit and the API alt-text field were not officially confirmed.

- Standard accounts post within the 280-character limit; accounts with Premium have higher limits. Confirm your account status before drafting a long post.
- Links are allowed and useful. Keep the context in the post; do not hide the destination behind a shortener or unrelated redirect. The API charges more when a post contains a URL, so decide link placement deliberately.
- Hashtags: 0-2 relevant tags, placed inside the sentence. X does not document a ranking boost from tags; the Authenticity policy prohibits excessive unrelated hashtags and using trends to manipulate conversations. Skip tags when the plain text already names the topic.
- Polls: use only when the answer informs a real decision; share what you learned afterward.
- Mentions: mention people only when they are directly involved or the reference is genuinely useful. No mass tagging.
- Threads: the first post should stand alone; each subsequent post should add information. Do not stretch one idea across ten posts.
- Scheduling: native scheduler or an approved tool with a human approval step. The local `xctl` queue schedules locally; official operations only.
- Replies: the official API only supports replies when the author has summoned the account. Do not use unofficial routes for automated replies, likes, follows, or profile changes.

## 6. Cadence and timing

- No credible universal X posting frequency for project adoption was found. Start with 3-5 distinct, useful updates per week plus daily substantive replies; treat this as a workload hypothesis, not an algorithm rule. [HYPOTHESIS]
- Never manufacture updates to meet a quota. A real release note, a careful technical investigation, or a useful question is better than daily filler.
- Timing: vendor "best time" charts disagree and are observational. Test two or three windows across comparable posts; your own analytics matter more than a generic chart.
- Be present for 60-90 minutes after posting. Early replies are when most conversation happens. [HYPOTHESIS]

## 7. Engagement routine

- Answer substantive questions with a direct explanation, reproduction, or useful next step.
- Participate in relevant technical conversations when you can contribute, not by inserting a link into unrelated threads.
- Thank contributors and credit work with permission; correct errors promptly.
- Distinguish a real bug, a misunderstanding, and an out-of-scope request. Do not argue defensively about criticism.
- Do not use generic comments, automated replies, mass mentions, or off-topic promotional quote-posts.
- Do not coordinate amplification or ask anyone to like, repost, or reply.

## 8. Policy and red lines

The current authority is the live X Rules, the Authenticity policy (the old platform-manipulation URL now redirects here), Automation Rules, Developer Policy, and Developer Guidelines. [POLICY]

Confirmed rules:
- Engagement pods and coordinated engagement are explicitly banned, including exchanging likes, poll votes, replies, reposts, list membership, views, or follows.
- Up to ten accounts are allowed only for different, non-duplicative purposes; identical cross-account posting is prohibited.
- Non-API automation, such as scripting the website, is prohibited and risks permanent suspension.
- Automated replies must be opt-in, one per user interaction, with an easy opt-out; keyword-triggered replies are not permitted on keyword alone. AI reply bots require prior written approval from X.
- Like and hide-reply automation is prohibited; bulk or aggressive reposting and bulk follow/unfollow are prohibited.

- No buying followers, likes, views, reposts, or replies; no engagement pods; no trading amplification.
- No multiple accounts to repeatedly boost the same post or misrepresent independent support.
- No mass-follow, follow/unfollow, unsolicited promotional DMs, mass mentions, or automated generic replies.
- No repeatedly posting identical or substantially similar promotional content; no unrelated hashtags.
- No API automation without reviewing current policy, scope, transparency, and consent requirements.
- Do not claim a benchmark is general when the sample is narrow; state limitations and licensing/hosting boundaries.
- Do not treat low reach as evidence of policy action, and do not repost around a restriction.

## 9. Metrics

- **Discovery:** impressions, reposts/quotes, profile visits.
- **Relevance:** substantive replies, bookmarks where available, follows from likely users.
- **Action:** link clicks and UTM-tagged site referrals.
- **Outcome:** first use, demo completion, repeat use, qualified issues, outside contributions, returning contributors.

Use consistent UTMs such as `utm_source=x&utm_medium=organic_social&utm_campaign=release-1-4`. No personal data. Impressions are exposures, not unique prospective users; likes and follower counts are not adoption. X's API documentation distinguishes public metrics from private metrics that require account access. [OFFICIAL]

## 10. Pre-post checklist

1. One idea, stated in one sentence.
2. Hook works in the first line; specific, not clever.
3. The post is useful without the link.
4. Link is canonical, works, and has the right UTM.
5. Media is original or licensed, with alt text or captions.
6. Character count is within the account's current limit.
7. No engagement bait, mass mentions, tag stuffing, or unrelated trends. Any tags are 0-2 and sit inside the sentence.
8. Affiliation or commercial interest is clear.
9. You can be present for 60-90 minutes after posting.
10. The exact post and account are approved; nothing auto-publishes.

## Sources

- X Rules: `https://help.x.com/en/rules-and-policies/x-rules`
- Authenticity policy (old platform-manipulation URL redirects here): `https://help.x.com/en/rules-and-policies/authenticity`
- Automation Rules (updated April 2026): `https://help.x.com/en/rules-and-policies/twitter-automation`
- Developer Policy and Guidelines: `https://docs.x.com/developer-terms/policy`, `https://docs.x.com/developer-guidelines`
- API pricing: `https://docs.x.com/x-api/getting-started/pricing`
- Post creation: `https://docs.x.com/x-api/posts/create-post`; media upload: `https://docs.x.com/x-api/media/upload-media`
- For You recommendations hub: `https://help.x.com/en/resources/recommender-systems`; open-sourced algorithm: `https://github.com/xai-org/x-algorithm`
- How to post (character limits): `https://help.x.com/en/using-x/how-to-post`; X Premium: `https://help.x.com/en/using-x/x-premium`
- X API metrics: `https://docs.x.com/x-api/fundamentals/metrics`
- Fang, Lamba, Herbsleb, Vasilescu, "This is damn slick!", ICSE 2022: `https://dl.acm.org/doi/10.1145/3510003.3510121`
- Fang, Vasilescu, Herbsleb, "Understanding information diffusion about open-source projects on Twitter, HackerNews, and Reddit," 2023.
- Local tool research: `the xctl project` README and `docs/research/`.
- Hashtag rules, evidence, and tag-testing protocol: `hashtags-tags.md`.
