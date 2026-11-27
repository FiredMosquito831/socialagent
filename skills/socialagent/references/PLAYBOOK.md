# Community Presence Playbook

**Version:** 1.0
**Created:** 2026-11-27
**Scope:** Organic community posting and online presence for the user's projects and company on X (Twitter), Reddit, LinkedIn, Facebook, and secondary channels.

**Research base:**
- Bundled channel research checked 2026-11-03: `the bundled oss-community-growth skill reference library` (mirror: `the original research library`).
- Live platform verification and GitHub tooling research, 2026-11-27: see `sources.md` and `tooling-github.md`.
- Local tooling inventory: `the xctl project`, `the Reddit API MCP project`, `the LinkedIn API MCP project`, `the Instagram API service`, `the TikTok CLI project`.

**Evidence labels.** Every substantive claim should trace to one of:
- **[POLICY]** Official platform rule or policy. Binding. Recheck the live page before posting.
- **[OFFICIAL]** Platform-authored advice or feature documentation. Useful, not a reach guarantee.
- **[RESEARCH]** Empirical or observational study. Bounded to its sample and period.
- **[HYPOTHESIS]** Local operating guess. Test it; do not present it as platform fact.

---

## 0. How this playbook is used

This chat is the standing working session for community posting. The playbook is the baseline; the per-platform files hold the detail.

For every posting request:

1. Identify the platform(s), the subject archetype (section 3.1), and the goal.
2. Read the matching `platforms/<channel>.md` file before drafting.
3. Follow the generation protocol in `post-templates.md`.
4. Run the QA checklist (facts, links, rules, media, disclosure).
5. Get explicit approval for the exact post, account, and timing.
6. Publish natively or through an approved tool (see `tooling-github.md`).
7. Log the result in the learning log (section 4.4).

Nothing is published, scheduled, or sent without approval for that specific action.

## 1. Operating model

### 1.1 What we optimize for

The sequence we care about:

> **Relevant discovery -> understanding -> first success -> repeat use -> voluntary recommendation or contribution.**

Adapted from the bundled cross-channel research. The same logic applies to a company or product presence, not only to open source.

- A small, niche conversation that produces real users beats a large, empty reach spike.
- Virality is not a controllable outcome. Usefulness, proof, and being present are.
- We do not buy, trade, automate, or fake engagement. Beyond being an integrity issue, it violates platform rules and creates account risk.

### 1.2 Channel roles

| Channel | Primary role | Best for | Weak for |
|---|---|---|---|
| X | Real-time professional and technical presence | Short updates, threads, demos, releases, quick replies | Long-form nuance; community-specific rules are minimal |
| Reddit | Trust and feedback inside communities | Value posts, launches where allowed, troubleshooting, feedback | Broadcasting; promotional volume; any post ignoring local rules |
| LinkedIn | Professional credibility and B2B discovery | Lessons, case studies, releases, hiring, partnerships | Casual banter; hard-sell promo; engagement bait |
| Facebook | Community and consumer/local presence | Groups, Reels, updates, events, community questions | Default developer-tool discovery |
| Secondary | Targeted extension of the core four | See `secondary-platforms.md` | Spreading thin; unmaintained profiles |

### 1.3 Portfolio rule

Maintain accurate profiles on all requested channels. Each 30-day cycle, choose **one primary and one supporting channel** for active publishing. Keep the others in maintenance mode: profile current, replies answered, major news shared. [HYPOTHESIS, based on the capacity logic in the bundled research]

The reason is capacity. Answering people matters more than posting everywhere. Increase active channels only when the current set produces useful conversation and we can still respond.

## 2. Universal principles

1. **Value before promotion.** Every post should help the reader even if they never click. [OFFICIAL/RESEARCH]
2. **Platform-native, never copy-paste.** Rewrite for each platform. Identical or near-identical promotional text across communities is a spam signal on Reddit and weakens trust everywhere. [POLICY]
3. **Proof over adjectives.** Use a demo, reproducible number with method, screenshot, or a plainly stated limitation. No unverifiable superlatives. [RESEARCH]
4. **One idea, one call to action.** A post that asks for three things gets none.
5. **Participation is half the channel.** Comments and replies are where trust and reach compounds. Posting without follow-up wastes the post. [OFFICIAL/HYPOTHESIS]
6. **Sustainable cadence over quotas.** Publish because there is something real to say. Never manufacture updates to fill a calendar. [HYPOTHESIS]
7. **Policy-safe automation, human approval.** Use official APIs or clearly approved tools. Every write requires human confirmation for that specific action. [POLICY]
8. **Measure downstream action, not vanity.** Views, likes, stars, and follower counts are intermediate. Track qualified visits, first use, replies, and relationships. [RESEARCH]
9. **Disclose affiliation and commercial interest.** Say who you are when you talk about your own work. [POLICY]
10. **Date your evidence.** Platform rules and features change. Every research note in this folder carries a date; recheck official sources before a real post. [POLICY]

## 3. Content system

### 3.1 Content archetypes

The subjects we post about, with the proof each one needs. Pick one archetype per post.

| Archetype | Reader value | Required proof | Best channels |
|---|---|---|---|
| Announcement / release | What changed and who benefits | Working demo or release note, migration/limitations | X, LinkedIn, Facebook, Reddit where allowed |
| Educational / how-to | Reader completes a task | Tested steps, expected output, troubleshooting | All, especially Reddit, LinkedIn, DEV |
| Build in public | Insight into real work and decisions | A decision, trade-off, failure, or result | X, LinkedIn, Facebook; Reddit only where topical |
| Case study / result | Evidence that something works | Situation, action, measured result, caveats | X thread, LinkedIn, Reddit where allowed |
| Opinion / POV | A reasoned position | Claim, reasoning, evidence, conditions | X, LinkedIn, Facebook Groups |
| Question / feedback | An answer the poster actually needs | A specific decision and what will change | X poll/post, Reddit comments, LinkedIn, Facebook Groups |
| Personal story | A human lesson tied to the work | First-hand experience, concrete detail | X, LinkedIn, Facebook profile/Group |
| Community / curation | Useful collection or credit | Accurate links and consent to feature | X, LinkedIn, Facebook; Reddit sparingly |
| Hiring / event | A real opportunity to act | Role/event details, audience, time, next step | LinkedIn first; X, Facebook; Reddit only in designated threads |

No invented anecdotes, customers, benchmarks, awards, or quotes. If a fact is missing, use an explicit placeholder and list it as an open question.

### 3.2 Source material

Capture ideas from real work:
- releases, changelogs, bug investigations, postmortems;
- user questions and objections;
- demos, screenshots, benchmarks with method;
- decisions and trade-offs;
- lessons from support or operations.

Keep an ideas log in this folder (for example `ideas.md`). The best content is usually already happening; we are documenting it, not inventing it.

### 3.3 Repurposing rules

- Start from one canonical artifact: release note, blog post, demo, decision record, or case study.
- Write each platform version from scratch. Do not trim a master post.
- Never publish identical or substantially similar text on multiple platforms. Reddit's Responsible Builder Policy explicitly prohibits automated spam including identical or substantially similar posts across subreddits. [POLICY]
- Adapt: hook, length, formatting, media, link placement, CTA, and tone.
- Stagger posts; do not cross-blast every channel in the same hour.
- One canonical URL per post with a UTM tag (section 6.2).
- On Reddit, tailor the framing to that community's language and never paste the same post into several subreddits.

### 3.4 Tags and discovery metadata

Tags classify a post; they do not buy reach. Full rules, evidence, and sources are in `hashtags-tags.md`.

- X: 0-2 relevant tags inside the sentence.
- LinkedIn: 1-3 precise tags. Official Page guidance says 3-5, but outcome data shows no reach boost.
- Facebook: 1-3 practical, with 5 the maximum in Meta guidance.
- Instagram: hard cap of 5, placed in the caption.
- TikTok: no official count; 2-5 precise tags.
- Reddit: no hashtags. Use subreddit fit, a factual title, and post flair.
- Bluesky: 1-3. Mastodon: 2-4 in CamelCase. YouTube: 1-3 in the description, with 60 or more ignored. DEV: 4 maximum, with a canonical URL.
- Say the topic in plain language in the first line, title, or caption. Tags are secondary.

### 3.5 Adaptation matrix

Starting formats. The channel-specific rules in `platforms/` control.

| Archetype | X | Reddit | LinkedIn | Facebook |
|---|---|---|---|---|
| Announcement | Short post + demo image/video; optional thread | Text or link post only where rules allow; disclose affiliation | Text + screenshot or document; specific link | Page or Group post; Reel for visual proof; details in first comment |
| Educational | Single tip or thread | Step-by-step text post or comment answer | Text + document/carousel | Reel or Group explainer; 3-5 steps, one gotcha |
| Build in public | Short post with a specific lesson | Usually comment-level unless the sub welcomes process posts | Lesson-focused post | Story/Reel or Group update |
| Case study | Thread with numbers and source | Detailed text post if allowed | Text + document | Before/after image or Reel with the number on screen; caveat required |
| Opinion | Post or quote-post | Comment in relevant threads | Post with reasoning | Group discussion, not Page broadcast |
| Question | Poll or short post | Question in the right sub, after reading rules | Question post | Group question with your own answer first |
| Personal | Short story post | Only if genuinely community-relevant | Story + professional lesson | Personal profile or Group |
| Community | Repost/mention with credit | Crosspost only where allowed | Credit post | Group spotlight |
| Hiring/event | Short post | Designated job/event thread only | Primary channel | Event or Group post |

### 3.6 Cadence starting points

These are hypotheses and official-advice ranges, not algorithm rules. Test locally.

| Channel | Starting cadence | Note |
|---|---|---|
| X | 3-5 useful posts/week + daily substantive replies | No credible universal frequency was found. [HYPOTHESIS] |
| Reddit | 1 value post per community every 1-2 weeks, only where allowed; helpful comments daily | Local subreddit rules control. [POLICY/HYPOTHESIS] |
| LinkedIn | 2-5 posts/week per LinkedIn creator guidance; start at 2-3 | Platform advice, not a performance guarantee. [OFFICIAL] |
| Facebook | 3-5 Page posts/week plus 2-3 Reels/week; participate in Groups separately | Reels drive non-follower discovery; Page reach is limited. [HYPOTHESIS/PRACTITIONER] |
| Secondary | Only after the core rhythm is stable | See `secondary-platforms.md`. |

If a week has no real news, post less. Silence is better than filler.

## 4. Workflow

### 4.1 Weekly loop

| Step | Activity | Output |
|---|---|---|
| Monday | Review ideas, calendar, and last week's numbers; choose 1-2 core ideas | Goals, archetype, target channels |
| Tuesday-Wednesday | Draft all platform variants; verify facts; run QA | Approved-ready drafts |
| Thursday-Friday | Publish, stay present for replies, follow up | Conversation and fixes |
| Daily | Capture questions, objections, and content ideas | Ideas log |
| Friday | 20-minute scorecard update | Weekly numbers and notes |
| Month end | Experiment review and playbook update | Decisions for next month |

### 4.2 Drafting and approval gates

Every draft must pass:

1. Facts verified; every placeholder filled; no invented claims, numbers, quotes, or users.
2. Link works, UTM is correct, destination works on mobile.
3. Exact platform and community rules checked (subreddit/Group rules for the specific community).
4. No confidential data, secrets, customer information, or unreleased vulnerabilities.
5. Affiliation and commercial interest disclosed where relevant.
6. Human approval for the exact post, account, and time.

### 4.3 Publishing and engagement window

- Publish when you can be present for 60-90 minutes. Early replies are when most conversation happens. [HYPOTHESIS, supported by platform advice]
- Reply to every substantive comment in the first hours; check again within 24 hours.
- Budget 30-60 minutes a day for engagement, separate from drafting.
- If criticism is legitimate, fix the issue and say what changed. If it is a misunderstanding, correct it once, calmly. Do not argue with every reply.
- If a moderator removes a post, stop. Do not repost, use another account, or disguise the link. [POLICY]

### 4.4 Learning log

Keep a simple table in this folder (for example `learning-log.md`):

| Date | Channel | Archetype | Hook | Goal | Result | Lesson |
|---|---|---|---|---|---|---|
| | | | | | | |

Review monthly. Update this playbook only when a repeated pattern is visible, not after one post.

## 5. Platform quick reference

| Channel | Role | Formats that fit | Links | Cadence start | Primary metric | Top red line | Detail |
|---|---|---|---|---|---|---|---|
| X | Real-time presence | Text, threads, images, short video | Keep context in the post; a direct link is fine; do not hide the destination | 3-5/week + replies | Qualified replies, profile visits, link actions | No engagement manipulation, pods, or unauthorized automation | `platforms/x-twitter.md` |
| Reddit | Community trust | Text, link, image, video per sub rules | One canonical link, inside a self-contained post; disclose | 1 post/1-2 weeks + daily comments | Referral sessions and substantive replies | No promotion where banned; no vote solicitation; no cross-subreddit duplicates | `platforms/reddit.md` |
| LinkedIn | Professional trust | Text, document/carousel, native video | Specific destination; no official universal link penalty | 2-3/week to start | Qualified visits and comments from target roles | No pods, automated comments, engagement bait, or AI slop | `platforms/linkedin.md` |
| Facebook | Community/consumer | Page/Group posts, Reels, video, live | Link posts are structurally downranked; put the substance in the post and the link in the first comment, pinned, where appropriate | 3-5 Page posts/week + 2-3 Reels | Reach, qualified referrals, Group replies | Engagement-bait demotion, spam, unauthorized automation | `platforms/facebook.md` |
| Secondary | Targeted extension | Per channel | Per channel | Only when stable | Downstream action | See each report | `secondary-platforms.md` |

### Tag defaults at a glance

| Channel | Default tags | Primary discovery structure |
|---|---|---|
| X | 0-2 in the sentence | First line, replies, profile |
| Reddit | None | Subreddit, factual title, post flair |
| LinkedIn | 1-3 precise | Opening lines, search appearances |
| Facebook | 1-3, 5 maximum | Original Reel, caption, Groups |
| Instagram | Up to 5 in the caption | Caption keywords, Reels |
| TikTok | 2-5 precise | Caption keywords, watch time |

### Access and cost reality (2026-11-27; verify before building or budgeting)

- **X** uses pay-per-use API pricing. The official pricing page checked 2026-11-27 lists $0.015 per post created, $0.200 for a post containing a URL, and $0.010 for a summoned post, plus read charges. The official API still posts, threads, and uploads media, but replies are constrained to a summons model (likely, not officially confirmed) and automated reply bots need prior written approval. Link policy is a budget decision as well as an editorial one.
- **Reddit** API access is closing. Reddit's changelog for 8 October 2026 says new public API requests stopped 2026-10-31, access removal begins 2027-01-12 for unregistered apps, and remaining public API access ends in March 2027; RSS ended 2026-11-13. Devvit is the sanctioned automation path. Reddit is also trialing a 12-hour pause for substantially similar content posted across multiple communities. Plan for human posting or Devvit.
- **LinkedIn** personal-profile posting via Share on LinkedIn is self-serve, free, and OAuth-based. Company Page posting needs the Community Management API and review. Third-party automation of likes, comments, messages, or posting is prohibited; 2026 enforcement targets automated comments and engagement pods, and reach reduction can apply to the account.
- **Meta** publishing uses the Graph API. Standard Access covers assets you own; Advanced Access needs App Review and Business Verification. Instagram requires a professional account. Page Publishing Authorization and Page 2FA must be complete or publishes fail.

## 6. Measurement

### 6.1 Funnel

| Stage | Example signals | What it does not prove |
|---|---|---|
| Discovery | Relevant impressions, referrals, profile/post views | That the right person saw or understood |
| Interest | Substantive replies, saves, clicks to a specific page | That they tried anything |
| First success | Quick-start completion, demo completion, first meaningful action | That they will return |
| Repeat use | Return visits, repeat workflow, user reports | That they will recommend |
| Recommendation | Qualified referral, external mention, invitation | That every referral is a fit |
| Business outcome | Signup, install, contact, hire, partnership | Causation without a controlled comparison |

### 6.2 UTM convention

Use this consistently:

`https://example.com/page?utm_source=<platform>&utm_medium=organic_social&utm_campaign=<short-slug>&utm_content=<post-id>`

- `utm_source`: x, reddit, linkedin, facebook, bluesky, mastodon, youtube, tiktok.
- `utm_medium`: `organic_social` (or `paid_social` for paid tests).
- `utm_campaign`: short, stable slug such as `release-1-4`.
- `utm_content`: short variant id such as `hook-a` or `maintainer-post`.
- Never put personal data, emails, usernames, or customer identifiers in URLs.

### 6.3 Weekly scorecard

| Channel | Posts | Reach/impressions | Substantive replies | Profile visits | Link clicks | Downstream actions | Support time | Notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

Record numbers with their source and window. Compare like with like; do not compare a Page post to a personal profile post without saying so.

### 6.4 Experiments

- Test one variable at a time: hook, format, time window, CTA, or destination.
- Run for 2-4 weeks or several comparable posts before drawing a conclusion.
- Note confounders: releases, press, holidays, other channels.
- A single strong or weak post is not a trend.
- For tags, test one variable at a time against your own account median over four weeks. See `hashtags-tags.md`.

### 6.5 Attention versus adoption

Report stars, likes, views, and followers only alongside a downstream signal. The monthly review should answer: did the right people act, and could we support them?

**Denominator warning.** Engagement-rate benchmarks differ by up to roughly 60x depending on whether the denominator is followers, reach, or impressions. Pick one formula, write it down in the tracker, and never compare across methods. [RESEARCH]

## 7. Governance and red lines

- No buying or trading likes, votes, stars, reviews, followers, or comments.
- No fake accounts, sockpuppets, engagement pods, or coordinated voting.
- No mass or unsolicited DMs.
- No duplicate or near-duplicate promotional text across communities. Reddit may throttle substantially similar content across subreddits for 12 hours. [POLICY]
- No tag stuffing, unrelated trending tags, or identical tag blocks across platforms. [POLICY]
- No automated comments or engagement pods on LinkedIn; enforcement can reduce the account's reach. [POLICY]
- No engagement bait: no 'comment X', 'like if you agree', unrelated tagging, or reaction-vote polls. On Facebook and LinkedIn this is explicitly demoted. [POLICY]
- No unauthorized automation. Use official APIs or approved tools; require human approval for every write.
- No hidden sponsorship, affiliate relationship, or affiliation.
- No AI-generated or AI-edited Hacker News submissions or comments. Provide a factual outline only; the human writes the final text. [POLICY]
- No confidential information, credentials, customer data, or unreleased security details.
- No undisclosed photorealistic AI video or audio on Meta surfaces. Self-disclosure is required where a reasonable viewer could mistake it for real. [POLICY]
- No evasion of moderation decisions, bans, or rate limits.
- Correct errors publicly and promptly.

## 8. Capacity and response

- Daily engagement budget: 30-60 minutes, plus first-hour windows after posting. [HYPOTHESIS]
- One person answers product and technical questions; security reports go to a private route; conduct reports follow the community's stated process.
- If attention exceeds response capacity, pause promotion and improve docs, onboarding, or support before posting more.
- Track support hours per channel; a channel that creates more work than value should be reduced or stopped.

## 9. Files and maintenance

| File | Purpose |
|---|---|
| `PLAYBOOK.md` | This master document |
| `CHEATSHEET.md` | One-page quick reference while drafting |
| `post-templates.md` | Generation protocol, hook bank, per-platform templates, QA checklist |
| `platforms/x-twitter.md` | X rules, formats, examples, checklist |
| `platforms/reddit.md` | Reddit rules, community selection, post structures, checklist |
| `platforms/linkedin.md` | LinkedIn rules, formats, examples, checklist |
| `platforms/facebook.md` | Facebook Pages/Groups/Reels rules and examples |
| `tooling-github.md` | Tooling research and recommended stack |
| `secondary-platforms.md` | Orientation for other channels |
| `hashtags-tags.md` | Tag counts, discovery metadata, selection method, and tag testing |
| `ideas.md` | Running backlog of real-work content ideas |
| `learning-log.md` | Monthly result and lesson log |
| `sources.md` | Source register with dates |

Maintenance rules:
- Recheck official platform and community rules immediately before a real post.
- Append new research with a date; never overwrite the detailed source notes.
- Quarterly review: next on 2027-02-27.
- Version log below.

## Appendix A. Tailoring checklist

Fill this in once and keep it current. It drives every draft.

- One-sentence promise: [Project/company] helps [specific audience] do [recurring job] by [distinct approach], so they can [outcome].
- Primary audiences: [who, where, what they already use].
- Proof we can show: [demo, benchmark method, case study, testimonial with consent].
- Known limitations and non-fit: [what it does not do yet].
- Tone and voice: [formal/casual, first person/we, words to avoid].
- Accounts and access: [who owns each account, who approves].
- Primary business outcome for the next 90 days: [qualified visits, signups, feedback, hiring, partnerships].
- Support capacity: [hours per week, response window].

## Version log

- 2026-11-27: v1.0 created from bundled channel research (2026-11-03), live verification, tooling research, and local tooling inventory.
- 2026-11-27: added hashtag and discovery-metadata guidance; corrected tag rules across X, Reddit, LinkedIn, Facebook, Instagram, TikTok, Bluesky, Mastodon, YouTube, and DEV.
