# Reddit: posting playbook

**Research checked:** 2026-11-03 (bundled report); live verification 2026-11-27 (see `CHEATSHEET.md` and `sources.md`).
**Scope:** Organic Reddit participation and project discovery for projects and company.

## 1. Snapshot: what Reddit rewards in 2026

Reddit is a network of communities with distinct moderators, rules, norms, and audiences. The useful question is not "which subreddit is biggest?" It is "where are people already discussing the problem this project solves, and what contribution would be useful there even if nobody clicked?" Reddit's own guidance points to audience fit, following the target community's rules, and reposting only when another community is relevant. It does not promise visibility. [OFFICIAL]

Key policy facts:

- **Promotion is not inherently spam**, but some communities strictly disallow it. There is no platform-wide numeric safe harbor. Reddiquette, which is explicitly informal, describes a 9:1 rule of thumb: about one self-promotional submission in ten. Some communities apply their own ratio guidance. The strictest current community rule controls. [POLICY]
- **Spam policy (updated 30 October 2026):** repeated or unsolicited actions, automated or manual, that negatively affect users, communities, or Reddit. Examples include mass-posting repetitive content, mass-tagging, large volumes of unsolicited chat/private messages, repeatedly sharing old content to gain karma, and tools that facilitate spam. A bot that continuously promotes a product or service is a violation. If your activity consists primarily of links to a business you run, Reddit says to be thoughtful about frequency or consider advertising. [POLICY]
- **Responsible Builder Policy (updated 5 October 2026):** covers bots and AI agents, prohibits manipulating votes or circumventing safety controls, and prohibits automated spam including identical or substantially similar posts across subreddits. API data access requires explicit approval; use only necessary scopes and respect limits. [POLICY]
- **API access is closing.** Reddit's changelog for 8 October 2026 states: new requests for public API access are no longer accepted since 2026-10-31; access removal begins 2027-01-12 for apps and users that have not registered or responded; remaining public API access ends in March 2027. RSS feeds ended 2026-11-13. Devvit is the sanctioned automation path. Plan for human posting or Devvit. [POLICY]
- **Similar-content throttle (October 2026):** Reddit is experimenting with a temporary pause for submitting substantially similar content across multiple communities, surfacing "You've posted similar content multiple times. Try again in 12 hours." This directly constrains multi-subreddit launches. [POLICY]
- **Community-specific example:** r/opensource announced unusually restrictive project and poster requirements in October 2026, including AI-related exclusions and maturity/contributor tests, and the situation evolved publicly. This is one community's rules, not Reddit-wide policy. Check the live rules immediately before posting. [POLICY/COMMUNITY]

## 2. Audience fit and community selection

Good fit indicators:
- people in the subreddit describe the problem in language the project addresses;
- relevant threads contain substantive questions, peer recommendations, troubleshooting, or tool comparisons;
- the project has a concrete answer, demo, or lesson to add, not just keyword adjacency;
- the community permits a format that fits: project showcase, text explanation, useful comment, or designated weekly thread;
- you can support users who arrive.

Score candidates on:
- problem fit (recent posts describe the same task or pain);
- community norm (rules and recent examples show whether tools/links are welcome);
- conversation quality (questions, troubleshooting, informed disagreement);
- support readiness (time and path to answer questions or fix onboarding);
- format permission (showcase thread, flair, link restrictions, self-promotion policy).

Keep 3-5 candidates. Prioritize one primary and one secondary community. Do not choose by subscriber count.

## 3. Account and profile

- Use an authentic account that is transparent about your role. Reddit's business-user guidance asks brands to identify themselves and not pose as ordinary unaffiliated users. [POLICY]
- Do not build a fake history, farm karma, create sockpuppets, or disguise promotion as a neutral recommendation.
- Fill the profile description with what you work on and where the canonical project home is. Pin a useful post if the profile is public.
- If eligible, Reddit Pro offers discovery (Trends) and organic performance metrics (Performance). It is free for eligible businesses and organizations; eligibility and features can change. [OFFICIAL]
- There is no universal warm-up period that guarantees acceptance. Helpful participation is trust-building, not a workaround for account-age or karma gates.

## 4. Participate before posting

- Spend the early period learning the community and making genuine contributions that stand on their own: answer a technical question, explain a trade-off, suggest a resource, help someone debug.
- A relevant project mention may help, but it must not be forced into every reply. If the connection matters, disclose that you maintain the project.
- Write answers for the question asked. Put the useful information in the comment; link only if relevant and permitted.
- Ask for feedback in public when appropriate. Do not move commenters into a private sales or signup funnel without invitation.
- Do not cold-DM Redditors with a launch, link, survey, or sales offer. Reddit's spam policy names unsolicited chat and private messages; the Responsible Builder Policy requires explicit consent for private communications. [POLICY]

## 5. Subject-by-subject playbook

| Subject | Structure | Notes |
|---|---|---|
| Announcement / launch | Factual title -> problem in the user's words -> what you built -> evidence -> trust details (license, status, platforms, limits) -> maintainer disclosure -> one focused question | Only where the community permits project posts. One community at a time. |
| Educational / how-to | Title states the task -> prerequisites -> tested steps -> verification -> troubleshooting -> trade-offs -> next step | The post should be useful even if the reader never visits the project. |
| Build in public | A decision or failure -> evidence -> what changed -> what remains | Often better as a comment in an existing thread than a new post; check norms. |
| Case study / result | Context -> constraint -> intervention -> measured result -> caveat -> lesson | Every number needs a baseline, timeframe, and permission to publish. |
| Opinion / POV | Claim -> reasoning -> evidence -> conditions -> invite disagreement | Many subs welcome discussion, not product angles. |
| Question / feedback | Specific decision -> context -> what you have tried -> one question | Ask in the right community or comment thread; do not disguise promotion as a question. |
| Personal | Experience -> lesson -> relevance to the community | Only if genuinely community-relevant; otherwise skip. |
| Community / curation | Accurate links, credit, and a reason the list is useful | Crosspost only where allowed. |

### Launch or value post skeleton

> **Title:** [Factual: what it does or what result the post demonstrates]
>
> [The problem in the user's words, one short paragraph.]
>
> What I built: [who it serves and the central capability, not every feature.]
>
> Evidence: [demo, command, screenshot, or before/after. Say what works today versus what is planned.]
>
> Trust details: [license, status, supported platforms, install requirements, privacy/security relevant to the use case, known limitations.]
>
> Transparency: I am the [maintainer/author]. [Commercial interest, if any.]
>
> One question: [specific feedback that informs a real decision.]

### Title patterns

- "I built [small tool] to [specific task]"
- "[Task] without [common pain]"
- "How we cut [metric] from A to B in [context]"
- "[Tool] for [audience]: feedback on [specific decision]"

Avoid hype, superlatives, "please support," and vague "open source" claims without a license.

## 6. Formats and mechanics

- Use text posts when the value is the explanation; link posts when the destination is the point and the community permits them. A self-contained text post with one canonical link is usually safer than a bare link.
- One direct canonical URL to the repository, demo, or docs. Avoid shorteners, opaque redirects, and multiple destinations.
- Keep useful context in the post; do not send readers to a landing page that only collects email.
- Use the subreddit's required flair and post format. Hashtags have no native discovery role on Reddit; use topic words in the title and body instead. Flair is searchable with `flair:`, and search supports `title:`, `selftext:`, and `subreddit:` filters. Check title and body limits in `CHEATSHEET.md`; recheck the live interface.
- Media: screenshots and short screen recordings work; ensure demos load, work on mobile where relevant, and do not require unexplained credentials.
- Reposting/crossposting preserves the source and is allowed only where the target community permits it and the content is relevant. Unrelated reposting is spammy. [POLICY]
- Editing: correct errors transparently; do not silently rewrite a post after people have replied.
- Scheduling: new public API access is closed; Devvit is the sanctioned automation path. Do not rely on automation for community posts. Prefer manual posting with approval.

## 7. Cadence and timing

- There is no official universal safe interval, posting quota, or best hour. Reddit's recommendation documentation describes dynamic factors including content, community, comment history, post age, user activity, and settings; it publishes no creator formula. [OFFICIAL]
- Use a community-specific, low-frequency approach: one launch post where allowed; later posts only for a meaningful release, a useful new lesson, or a distinct question. [HYPOTHESIS]
- Favor a window when the target community appears active and you can stay to answer. Treat timing as a tiebreaker after fit, usefulness, and support availability.
- If a post gets little response, do not delete and repost or copy it across communities to chase a score. [POLICY]

## 8. Follow-through

- Stay available for early questions and over the next several days.
- Answer the question asked; if you do not know, say so and return with a verified answer.
- Thank people who test the project; ask before quoting or featuring their feedback elsewhere.
- Respond calmly to criticism about security, privacy, licensing, onboarding, or viability with a specific answer.
- Do not argue over every downvote, bump the post, or ask friends to rescue it.
- If a moderator removes it, stop. Review the rules and seek concise clarification only when appropriate. Do not evade the decision with another account or a disguised link. [POLICY]
- Return with a useful update only if allowed: what you learned, what changed, and what remains unresolved.

## 9. Policy and red lines

- No promotion in communities that prohibit it; no promotion in a format the community does not allow.
- No asking for upvotes, stars, or comments; no vote manipulation, coordinated engagement, or buying votes. [POLICY]
- No multiple accounts, ban evasion, or removal evasion. [POLICY]
- No cold DMs, mass DMs, or scraping users for outreach. [POLICY]
- No automated promotional posts, comments, or identical/near-identical posts across subreddits. Reddit may throttle substantially similar content across communities for 12 hours. [POLICY]
- No fake history, karma farming, or disguised promotion.
- Disclose affiliation whenever you mention your own project.
- Respect moderator decisions and each subreddit's current rules; they can be stricter than Reddit-wide policy.

## 10. Metrics

- **Discovery:** post views, comment views, shares, subreddit, post format.
- **Interest:** relevant questions, meaningful replies, referral clicks, demo starts.
- **First use:** successful installs, clones/downloads where meaningful, sample completion, first-run errors.
- **Adoption:** return use, ongoing deployments, repeat downloads, recurring active users.
- **Community health:** substantive issues, accepted fixes, external PRs, docs improvements, support hours.

Use consistent windows such as 24 hours, 7 days, and 30 days. Record post date, subreddit, allowed format, angle, views, comments and quality, referral visits, first-use conversion, downstream adoption, and any moderation action. Compare per-post rates rather than raw counts across communities of different sizes. Track maintenance burden as well as growth. Reddit Pro Performance provides organic post/comment/account metrics but does not replace project analytics or establish causation. [OFFICIAL]

## 11. Pre-post checklist

1. The target community's current rules, pinned posts, and recent examples have been read.
2. The post fits a format the community permits; flair and title rules are followed.
3. The title is factual and specific; no hype or unverified superlatives.
4. The post is self-contained: problem, what you built, evidence, trust details, limitations.
5. Affiliation and commercial interest are disclosed.
6. One canonical link; no shortener; no multiple destinations.
7. No vote, star, or comment request.
8. The post is not a copy of text used in another community, and it uses no hashtags.
9. You can stay to answer for the next several days.
10. The exact post, subreddit, and time are approved; nothing auto-publishes.

## Red lines

- Never ask for upvotes, stars, or "support."
- Never post the same text in multiple subreddits.
- Never cold-DM or scrape community members.
- Never automate promotional posting or commenting.
- Never evade a moderator removal.
- Never hide affiliation or a commercial interest.
- Never present an unverified claim as a community consensus.

## Sources

- Reddit Spam policy (updated 2026-10-30): `https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam`
- Reddit Help, "How do I keep spam out of my community?" (community-specific promotion guidance): live page as checked 2026-11-03
- Reddiquette (9:1 guidance): `https://support.reddithelp.com/hc/en-us/articles/205926439-Reddiquette`
- Reddit Rules and "What are Reddit's rules?" (2026-10-01)
- Disrupting Communities (updated 2026-10-30)
- Responsible Builder Policy (updated 2026-10-05): `https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy`
- Changelog, 8 October 2026 (API access, RSS, similar-content throttle): `https://support.reddithelp.com/hc/en-us/articles/54353370049684-Changelog-October-8-2026`
- Reddit Pro: `https://support.reddithelp.com/hc/en-us/articles/24368510335892-What-is-Reddit-Pro` (updated 2026-03-30)
- "What can I do to get my posts noticed?" (updated 2026-05-28)
- "What is reposting?" (updated 2026-10-05)
- Reddit's Approach to Content Recommendations (updated 2026-10-28)
- r/opensource live rules and October 2026 moderator announcements; The Verge (2026-10-25) and The Register (2026-10-26) coverage.
- Academic audit of r/popular visibility (preprint v2, 2025-06-03), with scope limits.
- Hashtag and flair guidance: `hashtags-tags.md`.
